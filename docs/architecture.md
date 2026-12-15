# Arquitectura

Wallet y liquidación es un solo sistema. Guarda el dinero, acepta la apuesta y liquida el mercado. No registra usuarios, no calcula cuotas, no llama al proveedor de pagos y no implementa bonos, riesgo, analytics ni reportes.

## Contexto

```mermaid
flowchart LR
  user[Usuario]
  pay[Proveedor de pagos]
  odds[Servicio de cuotas]
  results[Proveedor de resultados]
  sys[Wallet y liquidacion]
  teams[Otros equipos]
  file[Archivo de 5 anos]

  user -->|apuesta, saldo, retiro| sys
  pay -->|deposito y resultado del retiro| sys
  odds -->|precios y estado del mercado| sys
  results -->|foto del resultado| sys
  sys -->|eventos| teams
  teams -->|pide el retiro al proveedor| pay
  sys -->|ledger y liquidaciones| file
```

La integración de pagos es de otro equipo. Nosotros emitimos `WithdrawalRequested` y recibimos el webhook de éxito o fallo.

## Contenedores

Una imagen de Go. El recuadro punteado es ese servicio. Adentro, la API y el worker son procesos distintos y escalan aparte. La regla del saldo es la misma.

```mermaid
flowchart TB
  edge[Usuario y webhooks]
  alb[WAF y ALB]
  redis[(Redis)]
  writer[(Aurora writer)]
  reader[(Aurora reader)]
  sns[SNS]
  s3[S3 Object Lock]
  queues[SQS de cada equipo]

  subgraph svc [Un servicio]
    api[API]
    cache[Cache de cuotas en memoria]
    worker[Worker de liquidacion]
    outbox[Publicador de outbox]
    adapter[Adaptador de cuotas]
  end

  edge --> alb --> api
  api --> cache
  adapter --> redis --> cache
  api -->|lock y comandos| writer
  api -->|consulta de saldo| reader
  worker --> writer
  writer --> outbox --> sns --> queues
  reader --> s3

  style svc stroke-dasharray: 6 4
```

Redis no está en el camino de la apuesta. El adaptador es la única conexión al servicio de cuotas. Cada task de la API arma su caché desde Redis y lee memoria. Si esa caché tiene más de un segundo, la task sale del balanceador.

El webhook de un resultado solo inserta la foto y el job, y responde 200. El worker liquida después. El archivado y la conciliación son comandos de la misma imagen: el primero copia a S3 desde el reader, el segundo chequea en el reader y solo escribe en el writer si hay que corregir la fila.

## Colocar una apuesta

La consulta de saldo no entra en este flujo. Va al reader, sin lock.

```mermaid
sequenceDiagram
  participant U as Usuario
  participant API as API
  participant C as Cache en memoria
  participant DB as Aurora writer

  U->>API: PlaceBet con Idempotency-Key
  API->>C: mercado y cuota
  alt cache mayor a 1s, mercado cerrado o cuota distinta
    API-->>U: rechazo, sin transaccion
  else puede cotizar
    API->>DB: SELECT de la cuenta FOR UPDATE
    Note over API,DB: si no toma la fila en 200 ms, error para reintentar, sin guardar clave
    API->>DB: buscar la clave
    alt misma clave y mismo cuerpo
      API-->>U: la misma decision, sin otro debito
    else hay deuda o no alcanza el disponible
      API->>DB: guardar el rechazo y COMMIT
      API-->>U: rechazo
    else entra
      API->>DB: baja posted, apuesta, idempotencia, outbox
      API->>DB: COMMIT
      API-->>U: aceptada
    end
  end
```

Dos apuestas del mismo usuario hacen cola sobre esa fila. La primera que la toma se queda con el saldo. La otra ve lo que quedó. Usuarios distintos no se esperan.

Si el cliente reintenta con la misma clave porque se le perdió la respuesta, la segunda llamada encuentra la clave ya guardada y no vuelve a debitar.

## Liquidar

```mermaid
sequenceDiagram
  participant P as Proveedor de resultados
  participant API as API
  participant DB as Aurora writer
  participant W as Worker

  P->>API: market_id, revision, foto
  API->>DB: insertar la foto
  alt revision repetida o mas vieja
    API-->>P: 200, sin job nuevo
  else revision nueva
    API->>DB: crear el job
    API-->>P: 200
    loop paginas de 500
      W->>DB: leer apuestas abiertas, sin lock
      W->>W: separar delta cero del resto
      W->>DB: COMMIT del lote de perdidas, sin tocar accounts
      loop cada usuario con plata
        W->>DB: FOR UPDATE de esa cuenta, asientos, COMMIT
      end
      W->>DB: avanzar el cursor
    end
  end
```

El lote de 500 es la lectura, no la transacción de dinero. Las pérdidas solo cambian el estado de la apuesta: el stake ya se debitó al aceptar. Ganar, anular o corregir es una transacción por usuario, y la fila queda libre al commit de ese usuario.

Si el worker muere antes de mover el cursor, el siguiente retoma la misma página. La pérdida ya cerrada no matchea el `UPDATE`. La que ya tiene `(bet_id, revision)` no se vuelve a acreditar.

El 95% de 500.000 en 60 segundos pide unas 7.900 liquidaciones por segundo. Las pérdidas no marcan ese reloj. Lo marcan las que mueven plata. Cuántas transacciones en paralelo caben sale de `techo(7.900 × demora medida)`. El 5 ms y las 40 en paralelo son un supuesto hasta el stress test.

## Corrección después de haber pagado

El débito de una corrección, en una sola transacción, toma saldo libre, después suelta retiros que siguen en `pending`, y lo que falta queda como deuda. Un `held` negativo solo devuelve disponible. No cobra. Un retiro `submitted` no se toca.

```mermaid
sequenceDiagram
  participant W as Worker
  participant DB as Aurora writer

  Note over W,DB: posted 200, held 200, correccion de 250
  W->>DB: FOR UPDATE de la cuenta
  W->>DB: held -200, el retiro pending queda suelto
  W->>DB: posted -200
  W->>DB: receivable +50
  W->>DB: apuesta, settlements, outbox, COMMIT
```

Al commit el contabilizado está en 0 y la deuda en 50. Un depósito posterior paga esa deuda antes de sumar disponible. Las apuestas que ya estaban abiertas se liquidan igual.

## Código

```text
cmd/        api, settlement, outbox, odds, archive, reconcile
internal/
  account/  unico escritor de accounts y del ledger
  bet/  settlement/  deposit/  withdrawal/  result/  odds/  outbox/  postgres/
```

Colocar, depositar, retirar y liquidar arman un movimiento y se lo pasan a `account`. El handler no escribe SQL contra la cuenta. Las reglas sin base —cuota, pérdida, cómo se parte un débito— son funciones puras. El lock se testea contra Postgres.

Se usó monolito modular, lock pesimista, diario con fila materializada, outbox y receptor idempotente. Quedaron afuera los microservicios, el event sourcing de todo el sistema, un CQRS con otro store, las sagas, el lock optimista y las capas de Clean Architecture. El agregado es la cuenta. El mapa de carpetas `domain/application/infrastructure` esconde la transacción donde está el bug de dinero.
