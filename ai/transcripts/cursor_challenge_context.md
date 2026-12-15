# Challenge context
_Exported on 12/14/2026 at 21:22:07 GMT-3 from Grok Build (3.34.23)_

---

**User**

necesito comenzar este challenge, tomalo como contexto

---

**Grok Build**

Voy a leer el challenge y revisar el repositorio para usarlo como contexto de trabajo.

El brief ya está cargado como contexto. El repositorio está vacío, así que esto es el punto de partida: el mapa del problema, los huecos reales del enunciado y las decisiones que hay que cerrar antes de escribir la entrega.

El enunciado avisa que un diseño generado de un tirón y aceptado sin cuestionar es la respuesta base contra la que van a comparar. Por eso no voy a escribir todavía `docs/architecture.md` ni el resto de la estructura. Primero quedan fijadas las contradicciones y las asunciones. Cada línea de la entrega la tenés que poder defender en la sesión en vivo.

## Qué pide la entrega

| Ruta | Límite |
|---|---|
| `README.md` | 1 página |
| `docs/assumptions.md` | 1 página |
| `docs/architecture.md` | 6 páginas |
| `docs/data-and-events.md` | 5 páginas |
| `docs/operations.md` | 3 páginas |
| `docs/decisions/` | 5 a 8 registros, 1 página cada uno |
| `specs/` | sin límite |
| `ai/transcripts/` | esta conversación, completa y sin editar |
| `ai/notes.md` | 1 página |

El código es opcional. Si lo escribimos, tiene que ser la feta que pruebe el riesgo más caro: el débito de saldo bajo concurrencia, con un test que intente romperlo.

## Contradicciones del brief

Estas son las que cambian el diseño. No se resuelven “cumpliendo todo”.

1. **Liquidar rápido, resultados mentiroso, y el dinero no se paga dos veces.** El 95% de las apuestas de un mercado tiene que liquidarse en 60 segundos, y todas en 5 minutos. El mismo proveedor manda at-least-once, desordenado, y a veces corrige un resultado ya pagado. Pagar al primer mensaje cumple el reloj y puede pagar al ganador equivocado. Esperar a que el resultado se estabilice protege el dinero y puede romper el plazo.

2. **99,95% y p99 de 400 ms contra una fuente de verdad externa.** Las cuotas cambian muchas veces por segundo y el servicio de cuotas es la fuente de verdad. Si cada colocación lo consulta en el camino crítico, la latencia y la disponibilidad quedan atadas a un sistema que este equipo no opera. El 99,95% durante eventos en vivo son unos 22 minutos de caída por mes.

3. **Un saldo, saldo disponible, cierre y reintegro.** “Cada usuario tiene un saldo”, pero el stake sale del saldo disponible. Al liquidar, al ganador se le acredita, al perdedor se le cierra y al void se le reintegra. Eso mezcla dos modelos distintos:
   - **Captura al aceptar:** el stake sale del saldo en el momento. El perdedor no mueve más dinero. El void devuelve el stake. El ganador cobra el pago.
   - **Hold:** el stake solo deja de estar disponible. En la liquidación se captura, se paga o se libera.

4. **Veinte lecturas de saldo por apuesta, y dos apuestas simultáneas no pueden sobregirar.** En la ráfaga son 12.000 apuestas por segundo y unas 240.000 lecturas por segundo. Si esas lecturas son tan consistentes como el débito, compiten con la escritura y se caen la latencia y la disponibilidad. Si son eventuales, el usuario puede ver saldo que ya no existe.

5. **Auditoría inmutable por 5 años, y eventos que otros equipos van a evolucionar.** El ledger regulatorio y el bus de notificaciones, bonos, riesgo, analytics y reportes no pueden ser el mismo tubo. Uno no se reescribe. El otro cambia de schema.

6. **La apuesta tiene que ser atómica con el saldo del usuario, y la liquidación recorre 500.000 apuestas de un mercado.** Particionar por usuario favorece la colocación. Particionar por mercado favorece la liquidación. Una sola clave no sirve a las dos.

7. **Riesgo es downstream, pero aceptar apuestas es el momento en que sale el dinero.** El brief dice que riesgo reacciona a lo que pasa acá y que no diseñamos ese sistema. Entonces la aceptación no espera un ok de riesgo. La exposición queda abierta hasta que ellos alcanzan a actuar.

## Huecos que el brief no cierra

- No hay clave de idempotencia para colocar, retirar o depositar. En depósitos solo dice que la confirmación puede repetirse.
- No dice quién suspende un mercado, ni qué pasa con una apuesta que llega cuando el resultado ya existe y todavía no se liquidó.
- No dice si la cuota ofrecida se honra, se revalida, o se rechaza si se movió.
- “Acreditar” al ganador no dice si el crédito es `stake * cuota` o solo la ganancia.
- No dice qué pasa si una corrección tiene que recuperar dinero que el usuario ya retiró.
- No hay volumen promedio diario, solo piso, pico sostenido y ráfaga. Sin eso, el costo mensual es una asunción, no una cuenta.
- La segunda moneda es dentro de 12 meses. No dice si una persona puede tener dos monedas ni si hay cambio de divisa.
- “Una selección” está en singular. Parlays, cashout y apuestas gratis no aparecen.
- El equipo es de 6 personas, con guardia. Eso descarta un grafo grande de microservicios como diseño de partida.

## Baseline con el que seguiría

Si no lo corregís, la próxima pieza (`docs/assumptions.md`) sale de acá.

- **Fuente de verdad:** ledger append-only por usuario. El saldo es una proyección. Cada movimiento se explica con un asiento nuevo. Nunca se edita historia.
- **Captura al aceptar,** en la misma transacción que la apuesta: débito del stake, alta de la apuesta y outbox. Saldo disponible = saldo contabilizado − retiros pendientes. La elegí porque el perdedor se “cierra” sin otro movimiento de dinero, el void “reintegra” y la liquidación de 500.000 apuestas no tiene que tocar la wallet de quien perdió.
- **Crédito al ganador = stake × cuota.** El stake ya se debitó.
- **Concurrencia:** dos apuestas distintas del mismo usuario se serializan en su partición. La primera entra. La segunda, si no alcanza, se rechaza. No hay espera ni aceptación parcial.
- **Reintento por timeout:** hace falta `Idempotency-Key` del cliente. La misma clave devuelve la misma apuesta y no vuelve a debitar. Dos claves distintas son dos apuestas, aunque el monto y la selección coincidan.
- **Cuotas:** caché local alimentada por el stream del servicio de cuotas, con staleness máximo corto. La colocación no hace RPC sincrónico a ese servicio. Si la cuota está vieja o el mercado no está abierto, se rechaza. Ese rechazo cuenta como disponible. Un timeout o una cuota demasiado vieja cuenta contra el 99,95%.
- **Resultados:** el proveedor tiene que traer `market_id` y una revisión monótona. La misma revisión es un no-op. Una revisión vieja se ignora. Una revisión nueva es corrección y genera asientos compensatorios. Si el usuario ya no tiene saldo, el saldo puede quedar negativo y se bloquean los retiros. Esto es lo que más te preguntaría antes de cerrarlo.
- **Liquidación:** workers idempotentes por `bet_id + revision`, en lotes, con checkpoint. Si el proceso muere, retoma. No es una transacción de 500.000 filas.
- **Datos:** la apuesta y el saldo viven en la partición del usuario, para que el débito sea local. Un índice por mercado, alimentado por outbox, es el que recorre la liquidación. Un sweep compara apuestas aceptadas contra indexadas antes de dar el mercado por cerrado.
- **Escala de partida:** Postgres particionado por `user_id`. 12.000 apuestas por segundo en un solo primario, con transacción de saldo + apuesta + outbox, queda en el límite. Repartidas en varias particiones, cada una ve un ritmo cómodo. A 10× se agregan particiones. Redis no es fuente de verdad del dinero.
- **Lecturas:** las ~20 lecturas por apuesta salen de una proyección eventualmente consistente. Solo el débito lee y escribe el saldo autoritativo.
- **Eventos:** outbox en la misma transacción. Entrega at-least-once, orden por usuario. Schema versionado. El archivo regulatorio de 5 años es el ledger, no el bus.
- **Moneda:** una cuenta por `(usuario, moneda)`. Hoy MXN. Sin tipo de cambio.
- **No construir:** KYC, integración del proveedor de pagos, cálculo de cuotas, frontend, parlays, cashout, bonus engine y un motor de riesgo en el camino de aceptación. Sí entra la máquina de estados del retiro: el hold baja el disponible al pedir el retiro. El llamado al proveedor queda fuera.

La cuenta que más pesa: en la ráfaga, 12.000 débitos por segundo y 240.000 lecturas por segundo. Un mercado popular son ~8.000 liquidaciones por segundo si el 95% de 500.000 apuestas sale en 60 segundos. Con captura al aceptar, ese número baja a las ganadoras y las anuladas. Las perdedoras solo cambian de estado.

## Cómo seguimos

El siguiente paso útil es `docs/assumptions.md`, en una página, con estos huecos, la asunción y la pregunta que le harías a Draftea.

Antes de escribirlo, corregí lo que no firmarías. Las tres que más cambian el diseño son: captura al aceptar contra un hold, saldo negativo permitido ante una corrección, y Postgres particionado por usuario contra otra base. Si esas tres te cierran, arranco por las asunciones.

---

**User**

bien, antes de seguir, mostrame como sería el flujo de esta app de apuestas como para tener mas contexto.

---

**Grok Build**

Voy a armar el flujo de la app con el modelo que ya cerramos, para que se vea el recorrido del dinero y dónde entra cada sistema externo.

El recorrido del dinero, con el modelo que veníamos cerrando, tiene cuatro momentos: entra con un depósito, sale del disponible al aceptar la apuesta, vuelve solo si la apuesta gana o se anula, y se va del sistema con un retiro. La liquidación llega después, cuando el proveedor publica el resultado del mercado.

Quien está afuera del sistema manda hechos. Quien está adentro mueve el saldo y deja el rastro.

```mermaid
flowchart LR
  usuario[Usuario]
  pagos[Proveedor de pagos]
  cuotas[Servicio de cuotas]
  resultados[Proveedor de resultados]
  sistema[Wallet y liquidación]
  otros[Notificaciones, bonos, riesgo, analytics, reportes]

  usuario -->|deposita y retira| pagos
  pagos -->|confirmación, a veces repetida| sistema
  sistema -->|pedido de retiro| pagos
  cuotas -->|stream de precios| sistema
  usuario -->|consulta saldo y apuesta| sistema
  resultados -->|resultado, repetido o corregido| sistema
  sistema -->|eventos de lo ya ocurrido| otros
```

Un ejemplo cierra las cuentas. El usuario tiene **1.000 MXN**. Apuesta **100** a cuota **2,50**.

| Momento | Saldo contabilizado | Disponible | Qué pasó |
|---|---:|---:|---|
| Después del depósito | 1.000 | 1.000 | Crédito por la confirmación del pago |
| Apuesta aceptada | 900 | 900 | El stake ya salió |
| Gana | 1.150 | 1.150 | Crédito de 100 × 2,50 |
| Pierde | 900 | 900 | La apuesta se cierra y no hay otro movimiento |
| Anulada | 1.000 | 1.000 | Se reintegran los 100 |
| Pide retirar 200, con la apuesta abierta | 900 | 700 | El retiro queda pendiente y reserva 200 |
| El proveedor confirma el retiro | 700 | 700 | Ahí sí se debita |

La consulta de saldo que el usuario hace todo el tiempo lee una proyección. Puede ir unos instantes atrás. El débito de la apuesta lee el saldo autoritativo, en la misma transacción que graba la apuesta.

## Colocar la apuesta

La cuota que ve el usuario viene de una caché local, alimentada por el stream del servicio de cuotas. Aceptar la apuesta no llama a ese servicio en el momento.

```mermaid
sequenceDiagram
  participant U as Usuario
  participant API as API
  participant Cache as Caché de cuotas
  participant DB as Partición del usuario

  U->>API: stake, selección, cuota, Idempotency-Key
  API->>DB: buscar la clave
  alt la clave ya existe
    DB-->>API: la apuesta original
    API-->>U: la misma respuesta, sin otro débito
  else clave nueva
    API->>Cache: mercado abierto y cuota vigente
    alt mercado cerrado o cuota vencida
      API-->>U: rechazo
    else se puede aceptar
      API->>DB: transacción serializada de ese usuario
      alt el disponible no alcanza
        DB-->>API: fondos insuficientes
        API-->>U: rechazo
      else alcanza
        DB-->>API: débito, apuesta aceptada y outbox
        API-->>U: apuesta aceptada
      end
    end
  end
```

Con 900 disponibles, dos apuestas de 500 al mismo tiempo se enfilan sobre ese usuario. La primera queda aceptada y el disponible pasa a 400. La segunda se rechaza. Si el cliente hace timeout y reintenta con la misma clave, recibe la apuesta original: el saldo baja una sola vez.

Cada aceptación deja tres cosas en la misma transacción: el débito en el ledger, la apuesta y un evento para el resto de los equipos. Si el proceso muere en el medio, no queda un débito sin apuesta ni una apuesta sin débito.

## Liquidar el mercado

El proveedor publica el desenlace con un número de revisión. La misma revisión no hace nada. Una revisión anterior a la ya aplicada se ignora. Una revisión mayor corrige.

```mermaid
sequenceDiagram
  participant P as Proveedor de resultados
  participant C as Coordinador
  participant Idx as Índice por mercado
  participant DB as Partición del usuario

  P->>C: market_id y revisión N
  alt revisión ya aplicada
    C-->>C: no-op
  else revisión vieja
    C-->>C: se ignora
  else revisión nueva
    C->>Idx: apuestas abiertas del mercado
    loop lotes, con checkpoint
      C->>DB: liquidar apuesta con revisión N
      alt gana
        DB-->>DB: crédito stake x cuota
      else pierde
        DB-->>DB: cierre, sin movimiento
      else anulada
        DB-->>DB: reintegro del stake
      end
    end
  end
```

Si el worker muere a la mitad de 500.000 apuestas, el checkpoint retoma el lote pendiente. Cada apuesta se liquida una vez por revisión: repetir el mensaje no vuelve a acreditar.

Una corrección no reescribe el pasado. Agrega asientos nuevos. Si el usuario había ganado y el resultado pasa a derrota, se debitan los 250 acreditados y el saldo vuelve a 900. Si ya retiró ese dinero y no alcanza, el saldo queda negativo y los retiros se bloquean hasta cubrirlo.

La apuesta, desde que entra hasta que se cierra, pasa por estos estados:

```mermaid
stateDiagram-v2
  [*] --> Aceptada: débito del stake
  Aceptada --> Ganada: crédito stake x cuota
  Aceptada --> Perdida: cierre
  Aceptada --> Anulada: reintegro del stake
  Ganada --> Corregida: asiento compensatorio
  Perdida --> Corregida: asiento compensatorio
  Anulada --> Corregida: asiento compensatorio
```

Bonos, riesgo, analytics y reportes se enteran después, por los eventos del outbox. No autorizan la apuesta ni la liquidación. Cuando el flujo te cierre, el siguiente paso es bajar estos huecos a `docs/assumptions.md`.

---

**User**

bien, repasemos los puntos que el brief no resuelve, contradice o quedan abiertos vs lo solución que propones, vayamos punto por punto y agrupados por flujo. Tambien generame un diagrama de las tablas de la base y como estarían relacionados

---

**Grok Build**

El esquema de abajo es el que sale de estas propuestas. Hay dos particiones físicas: el dinero vive con el usuario, y el recorrido de la liquidación vive con el mercado. Entre las dos no hay foreign key. La caché de cuotas no es una tabla de este modelo.

```mermaid
flowchart TB
  subgraph userShard [Particion por user_id]
    accounts
    ledger_entries
    bets
    bet_settlements
    withdrawals
    deposit_receipts
    idempotency_records
    outbox_events
  end
  subgraph marketShard [Particion por market_id]
    market_results
    settlement_jobs
    market_bet_index
  end
  bets -.->|bet_id y account_id, sin FK| market_bet_index
```

```mermaid
erDiagram
  ACCOUNT ||--o{ LEDGER_ENTRY : contabiliza
  ACCOUNT ||--o{ BET : coloca
  ACCOUNT ||--o{ WITHDRAWAL : retiene
  ACCOUNT ||--o{ DEPOSIT_RECEIPT : recibe
  ACCOUNT ||--o{ IDEMPOTENCY_RECORD : protege
  ACCOUNT ||--o{ OUTBOX_EVENT : emite
  BET ||--o{ BET_SETTLEMENT : aplica
  BET ||--o| MARKET_BET_INDEX : proyecta
  MARKET_RESULT ||--o| SETTLEMENT_JOB : dispara

  ACCOUNT {
    uuid id PK
    uuid user_id UK
    text currency UK
    bigint posted_balance_minor
    bigint pending_withdrawal_minor
    bigint ledger_seq
    bool withdrawals_blocked
  }
  LEDGER_ENTRY {
    uuid id PK
    uuid account_id FK
    bigint seq UK
    bigint amount_minor
    text entry_type
    text reference_type
    text reference_id
    int revision
    text idempotency_key UK
    timestamptz created_at
  }
  BET {
    uuid id PK
    uuid account_id FK
    text market_id
    text selection_id
    bigint stake_minor
    int odds_millis
    text status
    int applied_revision
    text idempotency_key UK
    timestamptz accepted_at
  }
  BET_SETTLEMENT {
    uuid id PK
    uuid bet_id FK
    int revision UK
    text outcome
    bigint net_amount_minor
    timestamptz created_at
  }
  WITHDRAWAL {
    uuid id PK
    uuid account_id FK
    bigint amount_minor
    text status
    uuid ledger_entry_id
    text idempotency_key UK
  }
  DEPOSIT_RECEIPT {
    uuid id PK
    uuid account_id FK
    text provider UK
    text provider_payment_id UK
    bigint amount_minor
    text currency
    uuid ledger_entry_id FK
  }
  IDEMPOTENCY_RECORD {
    uuid id PK
    uuid account_id FK
    text scope UK
    text idempotency_key UK
    text request_hash
    text outcome
    uuid bet_id
    uuid withdrawal_id
  }
  OUTBOX_EVENT {
    uuid id PK
    uuid account_id FK
    text event_type
    int schema_version
    timestamptz published_at
  }
  MARKET_RESULT {
    text market_id PK
    int revision PK
    text outcome
    text winning_selection_id
    text provider_event_id
    timestamptz received_at
  }
  SETTLEMENT_JOB {
    text market_id PK
    int revision PK
    text status
    text cursor
    int bets_applied
  }
  MARKET_BET_INDEX {
    text market_id PK
    uuid bet_id PK
    uuid account_id
    text selection_id
    bigint stake_minor
    int odds_millis
    timestamptz accepted_at
  }
```

`disponible = posted_balance_minor − pending_withdrawal_minor`. El ledger manda: el saldo de `accounts` se actualiza en la misma transacción que el asiento, y se reconstruye sumando `ledger_entries`. Los ids de mercado, selección y pago son los del proveedor (`text`). Los nuestros son `uuid`. La cuota va en milésimas: 2,50 se guarda como `2500`. El outbox de la liquidación tiene la misma forma y vive en la partición del mercado.

Las uniques que evitan el doble pago: `(provider, provider_payment_id)`, `(account_id, seq)`, `(account_id, idempotency_key)` en el ledger, `(bet_id, revision)` y `(account_id, scope, idempotency_key)`.

## Depósito

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| D1 | La confirmación puede llegar más de una vez | No define la clave | Único `(proveedor, id de pago)`. La repetición no crea otro crédito |
| D2 | La integración del proveedor está fuera de alcance | Igual hay que aceptar un mensaje | El contrato de entrada trae `user_id`, moneda, monto e id de pago. El cliente del proveedor no se construye |
| D3 | El depósito entra como confirmación | No dice cuándo ya se puede apostar | Al commitear el crédito ya está en el disponible. Acá no existe un depósito a medio llegar |
| D4 | El alta de usuarios está fuera | Un `user_id` desconocido o una moneda que no operamos | El `user_id` se toma como válido. La primera confirmación abre la cuenta `(usuario, moneda)`. Moneda no soportada o monto menor o igual a cero: no se acredita |

## Consulta de saldo

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| Q1 | Unas 20 lecturas por cada apuesta, y el saldo no se puede pasar | Esas lecturas, en la ráfaga, son unas 240.000 por segundo. Si pasan por el mismo camino que el débito, se comen la latencia | La pantalla lee una proyección y puede ir atrasada. Solo el débito lee `accounts` con lock |
| Q2 | "Cada usuario tiene un saldo" y el stake sale del disponible | Son dos números distintos, escritos como si fueran uno | La API devuelve contabilizado, retenido por retiros y disponible |
| Q3 | El dinero no se inventa | Una corrección puede dejar el contabilizado debajo de cero | La lectura muestra el negativo. Con saldo negativo no entran apuestas ni retiros |

## Colocar la apuesta

El modelo que hace encajar las tres frases del brief ("sale del disponible", "se cierra", "se reintegra") es capturar el stake al aceptar. En la cuota ajusté lo que había dicho antes: se acepta solo si coincide con la caché. Honrar una mejora implica guardar una cuota distinta de la que el usuario mandó, y es más difícil de explicar.

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| A1 | Dos apuestas del mismo usuario, en el mismo instante, superan el saldo | No dice cuál entra ni si una espera | Lock de la fila `accounts`. La primera que lo toma se acepta. La otra recibe fondos insuficientes. No se encolan |
| A2 | El cliente hace timeout y reintenta | No hay clave de idempotencia | `Idempotency-Key` obligatoria. La misma clave y el mismo cuerpo devuelven la misma decisión, aunque haya sido un rechazo. Sin clave, el pedido se rechaza. No armo una clave a partir del monto y la selección, porque dos apuestas iguales y deliberadas se borrarían |
| A3 | | La misma clave llega con otro cuerpo | Conflicto. No se crea otra apuesta y no se pisa la decisión guardada en `idempotency_records` |
| A4 | La cuota es fuente de verdad, cambia muchas veces por segundo, el p99 es 400 ms y la disponibilidad es 99,95% | Esas cuatro juntas no se cumplen si cada apuesta llama al servicio de cuotas | Caché local tomada del stream, con tope de 1 segundo. Un rechazo de negocio cuenta como disponible. Caché vencida o stream caído cuenta contra el 99,95% |
| A5 | El usuario pide una cuota determinada | No dice qué pasa si ya se movió | Se acepta solo si la caché tiene exactamente esa cuota, el mercado está abierto y la caché tiene menos de 1 segundo. Cualquier diferencia rechaza. En el ticket quedan la cuota que mandó el usuario y la que teníamos |
| A6 | El servicio de cuotas manda los precios | No dice quién cierra el mercado | El mismo stream trae abierto, suspendido o cerrado. El primer resultado que persistimos también lo cierra |
| A7 | El stake sale al aceptar, y el resultado puede estar en camino | La apuesta y el cierre se cruzan | Si al tomar el lock el mercado ya está cerrado o ya hay un resultado, se rechaza. Si la apuesta ya se había aceptado, se liquida. Queda una ventana en la que el cierre todavía no llegó y la apuesta entra: la doy por válida. Es lo que le preguntaría a Draftea, porque depende de si el feed siempre suspende antes de publicar el resultado |
| A8 | "Una selección", en singular | Parlays, cashout, combinadas | Solo selección simple. El resto no entra en el modelo |
| A9 | Al ganador se le acredita | No dice si el crédito es `stake × cuota` o solo la ganancia, ni cómo se redondea | El crédito es `stake × cuota`, porque el stake ya se debitó. Montos en centavos, cuota en milésimas, redondeo half up al centavo |
| A10 | Riesgo, bonos y el resto reaccionan a lo que pasa acá | No hay una aprobación antes de sacar el dinero | Se acepta sin esperar a riesgo. Ellos consumen `BetAccepted`. Un tope de exposición en el camino de la apuesta no se construye |
| A11 | p99 menor a 400 ms y 99,95% para colocar | No definen cuándo el sistema "estuvo disponible" | Disponible es una respuesta definitiva dentro de 400 ms: aceptada o rechazada por una regla de negocio. Un timeout nuestro cuenta en contra |

La transacción de A1 escribe juntos el asiento de débito, la fila de `bets`, el `idempotency_record` y el outbox.

## Liquidación

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| L1 | 95% en 60 segundos del resultado y todas en 5 minutos. El resultado puede venir desordenado y después corregirse | Pagar enseguida y esperar a ver si llega una corrección se contradicen | Cada revisión es una foto completa del desenlace, no un delta. El reloj de 60 segundos y 5 minutos arranca cuando persistimos una revisión nueva, y vuelve a correr para cada corrección |
| L2 | El mismo resultado llega dos veces | La entrega es at-least-once | La misma `(market_id, revision)` no hace nada |
| L3 | Llegan dos resultados en el orden incorrecto | Sin un número de orden no se puede saber cuál manda | El proveedor tiene que mandar una revisión monótona. Una revisión menor a la ya aplicada se guarda y se ignora. Si la primera que vemos es la 5, se aplica la 5 como foto completa |
| L4 | Qué pasa si el proceso muere a la mitad de 500.000 | No entra en una transacción | Un `settlement_job` por `(mercado, revisión)`, en lotes, con cursor. Cada apuesta queda cerrada por el único `(bet_id, revision)`. El worker de una revisión vieja, si ya se aplicó una mayor, no pisa el estado: lee `applied_revision` con lock y solo avanza si la suya es mayor |
| L5 | Hasta 500.000 apuestas abiertas | La fila tiene que estar junto al saldo, y el recorrido es por mercado | `bets` queda en la partición del usuario. `market_bet_index` se arma desde el outbox y es el que se recorre. Antes de marcar el job completo, un sweep compara las apuestas aceptadas contra el índice |
| L6 | El número está dado para un mercado popular | No dice cuántos mercados liquidan a la vez | El tamaño de referencia es un mercado de 500.000. Si liquidan varios juntos, comparten workers. No armo una cola dedicada por mercado en esta etapa |
| L7 | Se acredita al ganador, se cierra al perdedor, se reintegra el void | No dice quién declara el void | Lo trae la foto del resultado. Nosotros no anulamos por nuestra cuenta. Perdedor: solo cambia el estado. Ganador: crédito. Void: crédito del stake |
| L8 | Todas dentro de 5 minutos | El índice puede ir atrás de una apuesta recién aceptada | El sweep de L5 corre dentro de esa ventana. Si la apuesta se aceptó antes del cierre y todavía no está en el índice, se busca en las particiones de usuario y se liquida igual |

## Corrección

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| K1 | Una corrección puede llegar después de haber pagado. El dinero no se paga dos veces ni se inventa | Revertir un pago que el usuario ya retiró deja un agujero | Asientos nuevos: se revierte el `net_amount_minor` de la revisión aplicada y se aplica la foto nueva. Lo ya escrito en el ledger no se edita. El saldo puede quedar negativo, y en ese estado se bloquean apuestas y retiros |
| K2 | Cada cambio de saldo se explica en orden, y el registro es inmutable | Una corrección parece reescribir lo que pasó | El orden que ve el regulador es `ledger_seq` por cuenta: el orden en que aplicamos asientos, no el orden en que llegaron los mensajes |
| K3 | Las correcciones pasan "de vez en cuando" | Una corrección puede corregir a otra | Manda la revisión mayor. Se revierte el neto de la que estaba aplicada y se aplica la nueva |

Con el ejemplo de antes: 1.000, apuesta de 100 a cuota 2,50, gana y queda en 1.150. Si la corrección es derrota, entra un débito de 250 y el saldo vuelve a 900. Si es void, entra un débito de 250 y un crédito de 100, y el saldo vuelve a 1.000.

## Retiro

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| R1 | Los usuarios piden retiros | No dice cuándo deja de estar disponible ese monto | En el pedido, en la misma transacción, sube `pending_withdrawal_minor`. El ledger se debita recién con la confirmación del proveedor. Si el proveedor falla, baja el pendiente y no hay asiento |
| R2 | La repetición está dicha para depósitos | El retiro también se reintenta | Misma regla de `Idempotency-Key` que en la apuesta |
| R3 | La integración del proveedor está fuera | Hay que saber si el dinero salió | Publicamos el pedido y consumimos éxito o fallo. Un éxito repetido debita una sola vez |
| R4 | El dinero no se pierde ni se paga dos veces | Si liberamos el hold porque el proveedor no contesta, el usuario puede volver a apostar plata que quizás ya salió | El hold no vence por tiempo. Queda pendiente y se alerta. Lo suelta la respuesta del proveedor, o una persona |
| R5 | | El proveedor confirma y después dice que falló | No lo resuelvo solo. Sería un asiento compensatorio operativo. Lo preguntaría antes de automatizarlo |

## Eventos y auditoría

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| E1 | Auditoría inmutable por 5 años, y eventos para equipos cuyo schema va a cambiar | Un solo log no puede cumplir las dos cosas | El ledger es el archivo. El outbox es el bus. Se escriben en la misma transacción. El outbox lleva `schema_version` |
| E2 | Hay que decir qué reciben y qué pueden asumir | No pide entrega exactamente una vez | At-least-once. El consumidor deduce por `event_id`. El orden que puede asumir es por cuenta, no un orden global |
| E3 | Se conserva 5 años | No dice si esos 5 años tienen que vivir en la base caliente, y no hay volumen medio | En Postgres queda la ventana para operar. El ledger completo va a archivo inmutable por 5 años. El costo queda abierto hasta asumir una tasa media: el brief da el piso, el pico sostenido y la ráfaga, no el día típico |
| E4 | "En qué orden" | Varias particiones no tienen un orden total barato | Orden total por cuenta, con `ledger_seq`. No prometo orden entre usuarios |

## Transversal

| | Brief | Qué queda abierto | Propuesta |
|---|---|---|---|
| T1 | MXN hoy, otro país y otra moneda en 12 meses | No hay tipo de cambio ni dice si una persona tiene una sola wallet | Una cuenta por `(usuario, moneda)` desde el primer día. Sin conversión |
| T2 | Lo operan 6 ingenieros, con guardia | Un mapa grande de servicios se lo come la guardia | Un servicio de escritura y workers de liquidación, sobre el Postgres partido en esas dos particiones |
| T3 | Qué se rompe a 10 veces el pico | 12.000 apuestas por segundo durante 60 segundos ya es el número alto | A 10× se agregan particiones de usuario. El otro techo es el índice de liquidación y el stream de cuotas. La cuenta va en operations, cuando fijemos la tasa media de E3 |

Los tres que más cambian tablas si no los firmás son A5 (cuota exacta o aceptar una mejora), K1 (saldo negativo permitido) y L1 (cada revisión es una foto completa, y el reloj de 60 segundos también corre para la corrección).

---

**User**

antes de seguir con los puntos, te pregunto por que propones partir la base? en esta oración "Hay dos particiones físicas: el dinero vive con el usuario, y el recorrido de la liquidación vive con el mercado. Entre las dos no hay foreign key", por qué no usar una sola?

---

**Grok Build**

Una sola base es la decisión correcta. La segunda partición resolvía un recorrido que la misma tabla de apuestas ya puede hacer, y el costo era quedarnos sin foreign key.

La coloqué porque la colocación y la liquidación agrupan las filas de formas distintas. Aceptar una apuesta tiene que debitar el saldo, insertar la apuesta y dejar el outbox en una sola transacción, así que esas filas tienen que estar juntas por usuario. Liquidar es recorrer todas las apuestas de un mercado. De ahí salió la frase: una copia física por usuario y otra por mercado. En cuanto las copias están en servidores distintos, Postgres no puede garantizar la foreign key, y el índice del mercado puede quedarse atrás de la apuesta real. Esa copia pide el sweep de reconciliación.

En un solo Postgres no hay que elegir una sola clave para toda la base. `accounts`, `ledger_entries` y `bets` viven juntos. La foreign key de `bets.account_id` a `accounts.id` se mantiene. El recorrido del mercado es un índice sobre la misma tabla de apuestas, `(market_id, status, id)`, leído por páginas. Encontrar 500.000 filas por ese índice es una lectura chica. El tiempo de la liquidación se lo llevan los débitos y créditos, no la búsqueda.

```mermaid
flowchart LR
  subgraph una [Una base]
    accounts
    ledger[ledger_entries]
    bets
  end
  colocar[Aceptar apuesta] -->|una transacción| accounts
  colocar --> bets
  liquidar[Liquidar mercado] -->|índice por market_id| bets
  liquidar -->|crédito en la misma base| accounts
```

`market_bet_index`, `market_results` y `settlement_jobs` se quedan. El resultado y el cursor del job son tablas chicas de coordinación. La lista de apuestas del mercado no se copia a otro lado.

Partir en varios servidores entra solo cuando un primario no sostenga las escrituras. El juicio, y es un juicio hasta medirlo, es que una transacción de este tipo en un Postgres grande está en el orden de unos pocos miles por segundo. El pico sostenido de 4.000 apuestas por segundo puede entrar. La ráfaga de 12.000 durante 60 segundos, y liquidar un mercado de 500.000 al mismo tiempo que se sigue apostando, quedan encima de ese techo. Ahí se parte por `user_id`: la misma forma de tablas en cada nodo, con foreign keys adentro del nodo. Cada nodo liquida las apuestas de ese mercado que ya tiene, usando su índice local. El coordinador solo les manda "aplicá la revisión N del mercado M". No hace falta una base ordenada por mercado.

Esa copia por mercado volvería a tener sentido si las apuestas dejaran de vivir junto al saldo, o si un reporte por mercado no pudiera tocar los primarios de la wallet. Para este volumen y este equipo, no la usaría.

---

**User**

entoces actualiza la tablas ya que por ej la del index no sería necesario

---

**Grok Build**

La lista de apuestas de un mercado pasa a ser un índice de `bets`. Sale `market_bet_index`, y con ella la segunda partición. Todo queda en una base, con foreign keys.

```mermaid
flowchart TB
  subgraph db [Una base]
    accounts
    ledger_entries
    bets
    bet_settlements
    withdrawals
    deposit_receipts
    idempotency_records
    outbox_events
    market_results
    settlement_jobs
  end
  settlement_jobs -->|cursor por bet id| bets
```

```mermaid
erDiagram
  ACCOUNT ||--o{ LEDGER_ENTRY : contabiliza
  ACCOUNT ||--o{ BET : coloca
  ACCOUNT ||--o{ WITHDRAWAL : retiene
  ACCOUNT ||--o{ DEPOSIT_RECEIPT : recibe
  ACCOUNT ||--o{ IDEMPOTENCY_RECORD : protege
  ACCOUNT ||--o{ OUTBOX_EVENT : emite
  BET ||--o{ BET_SETTLEMENT : aplica
  MARKET_RESULT ||--o| SETTLEMENT_JOB : dispara

  ACCOUNT {
    uuid id PK
    uuid user_id UK
    text currency UK
    bigint posted_balance_minor
    bigint pending_withdrawal_minor
    bigint ledger_seq
    bool withdrawals_blocked
  }
  LEDGER_ENTRY {
    uuid id PK
    uuid account_id FK
    bigint seq UK
    bigint amount_minor
    text entry_type
    text reference_type
    text reference_id
    int revision
    text idempotency_key UK
    timestamptz created_at
  }
  BET {
    uuid id PK
    uuid account_id FK
    text market_id
    text selection_id
    bigint stake_minor
    int odds_millis
    text status
    int applied_revision
    text idempotency_key UK
    timestamptz accepted_at
  }
  BET_SETTLEMENT {
    uuid id PK
    uuid bet_id FK
    int revision UK
    text outcome
    bigint net_amount_minor
    timestamptz created_at
  }
  WITHDRAWAL {
    uuid id PK
    uuid account_id FK
    bigint amount_minor
    text status
    uuid ledger_entry_id FK
    text idempotency_key UK
  }
  DEPOSIT_RECEIPT {
    uuid id PK
    uuid account_id FK
    text provider UK
    text provider_payment_id UK
    bigint amount_minor
    text currency
    uuid ledger_entry_id FK
  }
  IDEMPOTENCY_RECORD {
    uuid id PK
    uuid account_id FK
    text scope UK
    text idempotency_key UK
    text request_hash
    text outcome
    uuid bet_id FK
    uuid withdrawal_id FK
  }
  OUTBOX_EVENT {
    uuid id PK
    uuid account_id FK
    text event_type
    int schema_version
    timestamptz published_at
  }
  MARKET_RESULT {
    text market_id PK
    int revision PK
    text outcome
    text winning_selection_id
    text provider_event_id
    timestamptz received_at
  }
  SETTLEMENT_JOB {
    text market_id PK
    int revision PK
    text status
    uuid cursor
    bigint bets_applied
  }
```

`disponible = posted_balance_minor − pending_withdrawal_minor`. El saldo de `accounts` se actualiza en la misma transacción que el asiento y se reconstruye sumando `ledger_entries`. El asiento de una apuesta apunta con `reference_type`, `reference_id` y `revision`. No hay tabla puente.

La liquidación usa este índice parcial sobre la tabla de apuestas:

```sql
CREATE INDEX bets_open_by_market
  ON bets (market_id, id)
  WHERE status = 'accepted';
```

El worker lee de a páginas con `market_id = M AND id > cursor`, liquida ese lote y recién ahí mueve el cursor. Si el lote falla, se reintenta desde el mismo cursor. Una apuesta aceptada antes del cierre ya está en `bets`, así que no hay una copia que pueda ir atrasada ni un sweep para reconciliar.

Las uniques que evitan el doble pago quedan igual: `(provider, provider_payment_id)`, `(account_id, seq)`, `(account_id, idempotency_key)` en el ledger, `(account_id, idempotency_key)` en `bets`, `(bet_id, revision)` y `(account_id, scope, idempotency_key)`.

---

**User**

como es la propuesta que das para el lock de la fila con el saldo del usuario?

---

**Grok Build**

El lock es la fila de `accounts` de ese usuario. Cualquier movimiento de su saldo la toma con `SELECT … FOR UPDATE` y la suelta en el `COMMIT`. Dos apuestas del mismo usuario se enfilan sobre esa fila. Usuarios distintos no se esperan.

La transacción corre en `READ COMMITTED`. El saldo que vale es el de la fila, no un `SUM` del ledger. La fila se actualiza en la misma transacción que el asiento, así que con el lock alcanza. No hace falta `SERIALIZABLE`.

La cuota se consulta antes, afuera. Adentro no hay llamadas de red. El outbox se publica después del `COMMIT`.

```sql
BEGIN;

SELECT posted_balance_minor, pending_withdrawal_minor, ledger_seq, withdrawals_blocked
FROM accounts
WHERE id = $account_id
FOR UPDATE;

SELECT outcome, request_hash, bet_id
FROM idempotency_records
WHERE account_id = $account_id
  AND scope = 'place_bet'
  AND idempotency_key = $key;

-- misma clave y mismo cuerpo: devolver lo ya guardado
-- misma clave y otro cuerpo: conflicto, sin escribir
-- sin fila: seguir

-- disponible = posted_balance_minor - pending_withdrawal_minor
-- si está bloqueado o disponible < stake: guardar el rechazo y COMMIT

INSERT INTO ledger_entries (account_id, seq, amount_minor, entry_type, reference_type, reference_id, idempotency_key)
VALUES ($account_id, $ledger_seq + 1, -$stake, 'stake_debit', 'bet', $bet_id, $ledger_key);

UPDATE accounts
SET posted_balance_minor = posted_balance_minor - $stake,
    ledger_seq = ledger_seq + 1
WHERE id = $account_id;

INSERT INTO bets (id, account_id, market_id, selection_id, stake_minor, odds_millis, status, idempotency_key)
VALUES ($bet_id, $account_id, $market_id, $selection_id, $stake, $odds_millis, 'accepted', $key);

INSERT INTO idempotency_records (account_id, scope, idempotency_key, request_hash, outcome, bet_id)
VALUES ($account_id, 'place_bet', $key, $hash, 'accepted', $bet_id);

INSERT INTO outbox_events (account_id, event_type, schema_version)
VALUES ($account_id, 'BetAccepted', 1);

COMMIT;
```

`FOR UPDATE` y no un lock más débil, porque el `INSERT` de `bets` toma un lock de foreign key sobre `accounts`. Mientras esta transacción tiene la fila, la otra apuesta no puede ni leer el saldo para decidir ni insertar su fila.

Con 900 disponibles y dos apuestas de 500:

```mermaid
sequenceDiagram
  participant A as Apuesta A de 500
  participant B as Apuesta B de 500
  participant F as Fila accounts

  A->>F: SELECT FOR UPDATE
  F-->>A: lock, disponible 900
  B->>F: SELECT FOR UPDATE
  Note over B,F: B queda esperando
  A->>F: posted pasa a 400, apuesta, asiento, outbox
  A->>F: COMMIT y suelta el lock
  F-->>B: lock, disponible 400
  B->>F: 400 es menor que 500, guarda el rechazo
  B->>F: COMMIT
```

B espera. No se rechaza por llegar segunda en el tiempo, y no se aceptan las dos. Cuando despierta, ve el saldo que dejó A.

El reintento con la misma clave entra a la misma fila. Si la primera transacción sigue abierta, espera. Cuando toma el lock, la clave ya está en `idempotency_records` y devuelve esa decisión. Si la primera ya había commiteado, ni debita de nuevo. El rechazo también se guarda: la misma clave, con el mismo cuerpo, vuelve a decir fondos insuficientes aunque después haya entrado un depósito. Para apostar de nuevo hace falta otra clave.

Depósito, retiro y liquidación usan este mismo paso, y siempre la fila de `accounts` primero. Así un retiro no puede reservar plata que una apuesta está debitando al mismo tiempo, y no hay deadlock: ninguna transacción toma una apuesta y después la cuenta.

Si el proceso muere a mitad de camino, Postgres aborta la transacción y suelta la fila. El débito no queda visible. El `lock_timeout` va en 200 ms. Si no consigue la fila a tiempo, responde un error para reintentar y no guarda idempotencia: todavía no hubo decisión. Ese caso no se convierte en un rechazo permanente.

---

**User**

sabes si es normal en estoy flujos de wallet o apuestas dejar un saldo en negativo?

---

**Grok Build**

En el flujo normal, no. Una apuesta o un retiro que dejarían el saldo debajo de cero se rechazan con el lock de la fila. El saldo negativo aparece en producción, pero como excepción: una corrección ya pagada, un chargeback del depósito, o recuperar un bono. Pasa en wallets de apuestas y en pagos. No es un estado que el usuario pueda producir apostando.

Cuando pasa, el efecto que se ve siempre es el mismo. La cuenta queda bloqueada, no se apuesta y no se retira, y el próximo depósito cubre la deuda antes de volver a ser saldo.

Guardarlo como un número negativo en la wallet es una implementación habitual y simple. Para este sistema es peor de explicar. El saldo contabilizado es plata de clientes que el operador debe. Un negativo mezcla esa deuda con "el cliente nos debe", y se parece a darle crédito. El brief pide poder explicarle cada peso a un regulador.

La propuesta queda así. `posted_balance_minor` no baja de cero. Lo que no se puede recuperar en el momento se anota en `amount_due_minor`, en la misma transacción y bajo el mismo lock.

Con el ejemplo de antes: ganó, quedó en 1.150 y retiró todo. El contabilizado está en 0. La corrección le pide 250 de vuelta.

| | Contabilizado | Debe | Qué puede hacer |
|---|---:|---:|---|
| Después del retiro | 0 | 0 | Apostar y retirar lo que deposite |
| Corrección aplicada | 0 | 250 | Nada, hasta cubrir |
| Deposita 100 | 0 | 150 | Nada todavía |
| Deposita 150 | 0 | 0 | El siguiente depósito ya es saldo |

Si al corregir todavía tenía 80, esos 80 vuelven al ledger como recupero y los 170 restantes quedan en `amount_due_minor`. El asiento viejo no se toca. Si en algún momento condonan esa deuda, es otro asiento, una pérdida explícita, no un saldo que se borra.

---

**User**

ok, revisemos entonces si estoy no implica alguna modificación en otra parte del flujo

---

**Grok Build**

La regla nueva entra en un solo lugar: toda plata que entra o sale de la cuenta pasa por la fila de `accounts` bajo el mismo lock, y al hacer `COMMIT` se cumple esto:

`posted_balance_minor >= pending_withdrawal_minor >= 0`, `amount_due_minor >= 0`, y si hay deuda no queda saldo libre. El disponible para apostar o retirar es 0 mientras `amount_due_minor > 0`. Si no hay deuda, sigue siendo contabilizado menos retiros pendientes.

Un crédito (depósito, ganancia, reintegro o una corrección a favor) primero baja la deuda y solo el resto suma al contabilizado. Un débito de corrección toma saldo libre, después achica retiros que todavía no se mandaron al proveedor, y solo lo que falta queda como deuda. El contabilizado no baja de cero.

Apuestas abiertas no se cancelan por la deuda. Se liquidan, y si ganan, ese crédito también paga la deuda primero.

## Qué no se mueve

El lock, la clave de idempotencia, la cuota afuera de la transacción, una sola base con el índice en `bets`, la captura del stake al aceptar, la foto por revisión y el reloj de liquidación quedan igual. La deuda se anota en la misma transacción del asiento. No agrega llamadas de red ni cambia las 60 segundos.

## Depósito

D3 cambia. Confirmar el pago ya no significa que ese monto esté disponible. Con deuda 250, un depósito de 100 deja la deuda en 150 y el contabilizado en 0. Un depósito de 300 deja la deuda en 0 y el contabilizado en 50. La confirmación repetida sigue siendo un no-op: el reparto entre deuda y saldo queda guardado en la primera transacción.

La deuda es de esa cuenta, en esa moneda. Un depósito en la otra moneda no la cubre.

## Consulta

La lectura deja de mostrar un negativo. Devuelve contabilizado, retenido, deuda y disponible. La proyección de las ~20 lecturas tiene que traer la deuda. Si va atrasada y no la trae, el usuario ve un depósito que no aparece en el saldo y no tiene cómo saber por qué.

## Apuesta y lock

El `SELECT … FOR UPDATE` también lee `amount_due_minor`. Si es mayor a cero, la apuesta se rechaza y ese rechazo se guarda con la clave, igual que fondos insuficientes. El chequeo sigue siendo dentro de la fila, así que un depósito que está pagando la deuda y una apuesta concurrente se ordenan: la apuesta ve el estado de después del depósito.

## Liquidación

Perder no mueve dinero. Ganar o anular acredita por la función de crédito, no directo al contabilizado. Si el usuario debía 250 y la apuesta paga 400, la deuda queda en 0 y el contabilizado en 150.

## Corrección

Se calcula un solo delta contra el neto ya aplicado. Pérdida neta 0, ganancia `stake × cuota`, anulación `stake`. Ese delta entra una vez a la función de débito o de crédito.

Con el caso que veníamos usando: arrancó en 1.000, apostó 100 a cuota 2,50, ganó y retiró los 1.150. El contabilizado está en 0.

| Corrección | Delta | Contabilizado | Deuda |
|---|---:|---:|---:|
| Pasa a pérdida | −250 | 0 | 250 |
| Después pasa a anulada | +100 | 0 | 150 |
| Después vuelve a ganada | +150 | 0 | 0 |

La última fila cierra porque los 1.150 ya están afuera, en el retiro. No se le vuelven a acreditar. Si condonan la deuda, es otro asiento, una pérdida explícita.

## Retiro

Hace falta un estado más. `pending` es la reserva local, todavía no enviada. `submitted` es la orden ya mandada al proveedor. `completed` y `failed` siguen igual.

La corrección puede bajar o cancelar un retiro `pending`, del más nuevo al más viejo, y avisar con un evento. No toca uno `submitted`: el proveedor puede estar pagando ese monto. Ahí la falta queda como deuda y, hasta que el proveedor conteste, el contabilizado sigue reservado para ese retiro.

Si el proveedor falla, la reserva se suelta y, en esa misma transacción, el saldo libre que aparece paga la deuda. Si confirma, el débito del retiro es por el monto que él pagó y la deuda queda.

Pedir un retiro nuevo con deuda se rechaza en el lock.

## Eventos, ledger y cuenta

El ledger gana un `bucket`: `posted` o `receivable`. El saldo y la deuda se reconstruyen sumando cada uno. Una corrección que recupera 80 y deja 170 pendientes son dos asientos, con claves distintas, el mismo `bet_id` y la misma revisión.

En `accounts` entra `amount_due_minor`. Sale la idea de usar `withdrawals_blocked` para esto. El bloqueo de apuestas y retiros se deduce de la deuda.

El evento de corrección, en la versión 1, lleva el delta, cuánto bajó el contabilizado, cuánto quedó de deuda y el saldo después. Reportes y riesgo leen la deuda como plata a cobrar, no como un saldo de cliente en negativo.

---

**User**

necesito que actualicemos con los cambios que metimos los diagramas de arquitectura pero con todos los componentes, incluí los de aws. También los diagrama de secuencia

---

**Grok Build**

La deuda y el índice sobre `bets` no agregan servicios. Viven en Aurora, dentro de las transacciones que ya teníamos. El dibujo de abajo es el sistema completo con eso metido.

## Contexto

```mermaid
flowchart LR
  user[Usuario]
  pay[Proveedor de pagos]
  odds[Servicio de cuotas]
  results[Proveedor de resultados]
  sys[Wallet y liquidacion]
  live[Bonos, riesgo, analytics, notificaciones]
  reg[Auditoria regulatoria]

  user -->|apuesta, saldo, retiro| sys
  pay -->|deposito y resultado del retiro| sys
  sys -->|pedido de retiro| pay
  odds -->|precios y estado del mercado| sys
  results -->|foto del resultado| sys
  sys -->|eventos ordenados por cuenta| live
  sys -->|ledger por 5 anos| reg
```

La integración con el proveedor de pagos no es nuestra. Nosotros recibimos confirmaciones y publicamos el pedido de retiro.

## Contenedores en AWS

```mermaid
flowchart TB
  user[Usuario]
  oddsExt[Servicio de cuotas]
  payExt[Proveedor de pagos]
  resExt[Proveedor de resultados]
  payInt[Integracion de pagos]
  consumers[Bonos, riesgo, analytics, notificaciones]
  audit[Auditoria regulatoria]

  subgraph aws [AWS]
    r53[Route 53]
    waf[WAF]
    alb[ALB]
    subgraph vpc [VPC en dos AZ]
      subgraph ecs [ECS Fargate]
        api[API]
        mem[Cache de cuotas en memoria]
        adapter[Adaptador de cuotas]
        settle[Workers de liquidacion]
        publisher[Publicador de outbox]
        archiver[Archivador del ledger]
      end
      redis[(ElastiCache Redis)]
      writer[(Aurora writer)]
      reader[(Aurora reader)]
      kEvents[Kinesis domain-events]
      s3[S3 Object Lock]
    end
    cw[CloudWatch]
    kms[KMS]
    secrets[Secrets Manager]
  end

  user --> r53 --> waf --> alb --> api
  payExt -->|webhooks| alb
  resExt -->|webhooks| alb
  oddsExt --> adapter --> redis --> mem
  api --> mem
  api -->|comandos y lock| writer
  api -->|consulta de saldo| reader
  settle --> writer
  writer --> publisher --> kEvents
  kEvents --> consumers
  kEvents --> payInt
  payInt --> payExt
  reader --> archiver --> s3 --> audit
  secrets --> ecs
  kms --> writer
  kms --> redis
  kms --> kEvents
  kms --> s3
  ecs --> cw
```

Un solo repositorio. La API escala aparte de la liquidación. Aurora es una sola base, writer Multi-AZ, con foreign keys. El reader aguanta las lecturas de saldo y puede ir atrasado. El writer es el único que toma el `FOR UPDATE`.

| Pieza | AWS | Para qué |
|---|---|---|
| Entrada pública | Route 53, WAF, ALB | Usuarios y webhooks. La task con la caché de cuotas más vieja que 1 segundo queda fuera del balanceador |
| Colocación, depósitos, retiros, webhook de resultados | ECS Fargate, servicio API | El webhook de un resultado solo inserta `market_results` y el job. No liquida ahí |
| Cuotas | Adaptador en Fargate, Redis, memoria de cada task | Una sola conexión al servicio externo. La apuesta lee memoria, no llama al proveedor ni a Redis |
| Dinero y apuestas | Aurora PostgreSQL | Lock de fila, ledger con `bucket` `posted` o `receivable`, deuda, jobs y outbox |
| Liquidación | ECS Fargate, workers | Lotes por el índice de `bets`, cursor, correcciones |
| Eventos | Outbox en Aurora y Kinesis con clave `account_id` | Se publica después del commit. At-least-once, orden por cuenta |
| Archivo | S3 Object Lock, leído desde el reader | Los 5 años del ledger. No es el bus |
| Operación | CloudWatch, Secrets Manager, KMS | p99 de colocación, edad de la caché, lag del job. Cifrado de la base, Redis, Kinesis y S3 |

Si Redis deja de entregar precios, al segundo las tasks se marcan enfermas. Eso cuenta contra el 99,95%. Partir el writer por `user_id` no está en este dibujo. Entra cuando ese nodo no sostenga la ráfaga.

## Colocar una apuesta

La consulta de saldo no entra acá: va al reader, sin lock.

```mermaid
sequenceDiagram
  participant U as Usuario
  participant API as API
  participant C as Cache en memoria
  participant DB as Aurora writer

  U->>API: PlaceBet con Idempotency-Key
  API->>C: estado del mercado y cuota
  alt cache mayor a 1s, mercado cerrado o cuota distinta
    API-->>U: rechazo
    Note over API,DB: no abre transaccion y no guarda la clave
  else puede cotizar
    API->>DB: SELECT de la cuenta FOR UPDATE
    Note over API,DB: si no toma la fila en 200 ms, error para reintentar, sin guardar clave
    API->>DB: leer idempotency_records
    alt la clave ya tiene el mismo cuerpo
      API->>DB: cierra la transaccion
      API-->>U: la misma decision, sin otro debito
    else la clave existe con otro cuerpo
      API->>DB: cierra la transaccion
      API-->>U: conflicto
    else hay deuda o el disponible no alcanza
      API->>DB: guarda el rechazo y COMMIT
      API-->>U: rechazo
    else entra
      API->>DB: baja posted, inserta bet, idempotencia y outbox
      API->>DB: COMMIT
      API-->>U: aceptada
    end
  end
```

El disponible es contabilizado menos retiros pendientes, y es cero si `amount_due_minor` es mayor a cero. Dos apuestas del mismo usuario se enfilan en esa fila. Usuarios distintos no se esperan.

## Liquidar un mercado

```mermaid
sequenceDiagram
  participant P as Proveedor de resultados
  participant API as API
  participant DB as Aurora writer
  participant W as Worker

  P->>API: market_id, revision y foto del resultado
  API->>DB: insertar market_results
  alt revision repetida o mas vieja
    API-->>P: 200, sin job nuevo
  else revision nueva
    API->>DB: crear settlement_job
    API-->>P: 200
    loop lotes de apuestas aceptadas
      W->>DB: indice por market_id, id mayor al cursor
      loop cada apuesta del lote
        W->>DB: FOR UPDATE de su cuenta
        alt gana o anulada
          W->>DB: credito, primero a la deuda y el resto a posted
        else pierde
          W->>DB: cierra la apuesta, sin movimiento de dinero
        end
        W->>DB: bet_settlements y outbox
      end
      W->>DB: mueve el cursor y COMMIT del lote
    end
  end
```

Si el worker muere antes de mover el cursor, el siguiente retoma el mismo lote. El único `(bet_id, revision)` hace que la apuesta ya liquidada no se acredite de nuevo. El reloj de 60 segundos y 5 minutos arranca cuando se persiste la revisión nueva, y vuelve a correr para cada corrección.

## Reintento por timeout

```mermaid
sequenceDiagram
  participant U as Usuario
  participant API as API
  participant DB as Aurora writer

  U->>API: PlaceBet, clave K
  API->>DB: FOR UPDATE, debito, bet, idempotencia, outbox
  API->>DB: COMMIT
  API--xU: se pierde la respuesta
  U->>API: PlaceBet, la misma clave K y el mismo cuerpo
  API->>DB: FOR UPDATE
  API->>DB: la clave K ya esta aceptada
  API->>DB: cierra la transaccion
  API-->>U: la apuesta original, el saldo no vuelve a bajar
```

## Corrección cuando el dinero ya se fue

El débito de una corrección, bajo el mismo lock, toma en este orden: saldo libre, retiros que siguen en `pending` y todavía no se mandaron, y el resto como deuda. No baja el contabilizado de cero y no toca un retiro `submitted`. Este caso es el de alguien que ya retiró todo: posted en 0, delta de −250.

```mermaid
sequenceDiagram
  participant W as Worker
  participant DB as Aurora writer
  participant Pay as Proveedor de pagos
  participant API as API

  W->>DB: FOR UPDATE, delta -250
  W->>DB: saldo libre 0
  W->>DB: no hay retiro pending para achicar
  W->>DB: asiento receivable +250, amount_due 250, posted queda 0
  W->>DB: estado lost, bet_settlements, outbox y COMMIT
  Note over Pay,DB: mas tarde llega un deposito de 100
  Pay->>API: confirmacion del deposito
  API->>DB: FOR UPDATE
  API->>DB: receivable -100, amount_due 150, posted sigue 0
  API->>DB: deposit_receipt, outbox y COMMIT
  API-->>Pay: 200
```

Ese depósito no queda disponible para apostar. La deuda sigue en 150, así que el lock rechaza apuestas y retiros nuevos. Las apuestas que ya estaban abiertas se liquidan igual, y si acreditan, ese crédito también paga la deuda primero.

---

**User**

en lugar de usar Kinesis no será mas simple y barato un SNS con filtros y que los servicios quieran alguna novedad se suscriban con el filtro que necesiten?

---

**Grok Build**

Sí. SNS estándar, con una cola por equipo y un filtro por suscripción, encaja mejor que Kinesis. El outbox no cambia: después del commit se publica, y puede repetirse.

Kinesis estaba comprando dos cosas que este sistema ya tiene en otro lado. El orden por cuenta es `ledger_seq` dentro del evento, y el que lo necesita lo usa para reordenar. La historia de cinco años es el ledger en S3, no el bus. SNS no guarda ese orden ni deja rebobinar el topic. Una suscripción nueva solo ve lo que se publique después. Si un equipo tiene que reconstruir el pasado, lo hace desde el archivo.

Cada evento sale con `event_id`, `event_type`, `schema_version`, `account_id` y `ledger_seq`. El equipo que lo recibe deduce por `event_id`. Puede ver `BetSettled` antes que `BetAccepted` y lo ordena por `ledger_seq`. No prometemos orden en el transporte.

El topic es nuestro. Las colas son de cada equipo, con su propia dead-letter queue. Si un consumidor se traba, no frena al publicador ni a los demás. El publicador solo necesita que SNS acepte el envío. Se pagina cuando el outbox envejece, no cuando riesgo deja de leer.

| Suscriptor | Filtro |
|---|---|
| Riesgo | `BetAccepted` |
| Bonos | `BetSettled`, `BetCorrected`, `DepositConfirmed` |
| Notificaciones | apuesta aceptada, liquidada, corregida y retiro terminado |
| Analytics | el que pidan, o todos |
| Integración de pagos | `WithdrawalRequested` |
| Reportes regulatorios | el archivo en S3. Si quieren tiempo real, se suscriben igual que el resto |

Los atributos del mensaje son `event_type`, `schema_version` y `currency`. El cuerpo no se usa para filtrar. Un campo nuevo sube `schema_version`. El filtro viejo sigue entregando.

SNS estándar se cobra por mensaje publicado, no por dejar capacidad quieta para la ráfaga de 12.000 por segundo. Esa ráfaga dura un minuto y entra en un topic estándar. Kinesis provisionado se paga todo el mes al tamaño del pico, y cada consumidor lee el stream completo. Con varios equipos, o se agrandan los shards o se paga enhanced fan-out. El filtro de SNS evita eso: bonos no recibe las consultas ni las apuestas que no liquida. A este volumen los dos quedan en cientos de dólares por mes, no en otra clase de costo. La cuenta fina va en operations, cuando fijemos la tasa media. SNS FIFO no lo usaría. Vuelve a meter un cupo justo en la ráfaga para dar un orden que el evento ya trae.

```mermaid
flowchart LR
  publisher[Publicador de outbox]
  sns[SNS domain-events]
  risk[SQS riesgo]
  bonus[SQS bonos]
  notif[SQS notificaciones]
  analytics[SQS analytics]
  pay[SQS pedido de retiro]
  s3[S3 Object Lock]

  publisher --> sns
  sns -->|BetAccepted| risk
  sns -->|liquidacion y deposito| bonus
  sns -->|apuesta y retiro| notif
  sns -->|segun el filtro que pidan| analytics
  sns -->|WithdrawalRequested| pay
  s3 -->|ledger de 5 anos| reg[Reportes regulatorios]
```

En el dibujo de AWS, Kinesis `domain-events` sale y entra este topic. El publicador, el cifrado con KMS y el resto de los flujos quedan igual. Las secuencias de colocación, liquidación, reintento y corrección no cambian: ninguna publicaba directo al bus.

---

**User**

otra cosa, estaba revisando el worker que va a procesar las 500.000 liquidaciones, la haríamos por batch no? en ese caso tal vez convenga hacer transacciones por usuario, porque piensoq que si agarramos un batch de 500 liquidaciones con distintos usuarios el usurio 1 tiene que esperar al commit para ver resuelta la liquidación y eso capaz nos perjudica con el p99 de 400 ms, que pensas? 

---

**Grok Build**

La página de 500 conviene. La transacción, no. El commit es de un usuario.

El p99 de 400 ms es de colocar una apuesta, no de ver la liquidación. La liquidación tiene otro reloj: 95% en 60 segundos y todas en 5 minutos. Que el usuario 1 vea su crédito unos milisegundos antes o después no mueve ese reloj.

Lo que sí lo rompe es el lock. Liquidar toma la misma fila de `accounts` que la apuesta. Si una sola transacción liquida 500 usuarios y hace commit al final, la fila del usuario 1 queda tomada hasta que terminan los otros 499. Su colocación espera ese lock, o cae en el `lock_timeout` de 200 ms y ni siquiera se acepta. Ahí sí se perjudica el p99.

El lote de 500 es solo la lectura. Se recorre el índice por `market_id` con `id > cursor` y `LIMIT 500`, sin `FOR UPDATE`. En memoria se agrupa por `account_id`. Cada cuenta se liquida en su propia transacción: lock, todas las apuestas de esa cuenta que vinieron en la página, asientos, outbox, commit, y la fila queda libre. Recién cuando las 500 quedaron commiteadas se mueve el cursor. Si el worker muere a la mitad, la página se repite. El único `(bet_id, revision)` convierte en no-op la que ya se había liquidado.

```mermaid
sequenceDiagram
  participant W as Worker
  participant DB as Aurora writer

  W->>DB: leer 500 apuestas, sin lock
  W->>W: agrupar por account_id
  loop cada usuario de la pagina
    W->>DB: BEGIN y FOR UPDATE de esa cuenta
    W->>DB: liquidar solo sus apuestas de esta pagina
    W->>DB: COMMIT
    Note over DB: la fila queda libre para colocar
  end
  W->>DB: avanzar el cursor al final de la pagina
```

Una colocación que choque con ese usuario espera la transacción de él solo, unos milisegundos, no la de los otros 499. El `lock_timeout` de 200 ms queda para una transacción trabada, no para el caso normal.

Para llegar a unas 8.000 liquidaciones por segundo hacen falta varias de estas transacciones en vuelo, de usuarios distintos, sobre el writer. Eso es paralelismo entre cuentas. No es un commit más grande.

---

**User**

lo casos de usuarios que perdieron la apuesta no actualizarían el saldo en la tabla de cuentas, si lo ves correcto propone algo para quitarlo de la transacción

---

**Grok Build**

Es correcto. En una pérdida el stake ya salió al aceptar, así que el saldo no cambia y esa fila no se toca. El delta de dinero es cero: no hay asiento, no hay `FOR UPDATE` de `accounts` y la colocación de ese usuario no espera la liquidación.

El worker parte la página de 500 antes de escribir. Compara la selección de cada apuesta con la foto del resultado. Delta cero va a un lote. Delta distinto de cero sigue en la transacción por usuario.

```mermaid
sequenceDiagram
  participant W as Worker
  participant DB as Aurora writer

  W->>DB: leer 500 apuestas, sin lock
  W->>W: delta 0 por un lado, el resto por account_id
  W->>DB: BEGIN del lote de perdidas
  Note over W,DB: no lee ni actualiza accounts
  W->>DB: UPDATE bets a lost si siguen accepted y la revision es mayor
  W->>DB: bet_settlements y outbox solo de las filas que volvieron
  W->>DB: COMMIT
  loop cada usuario con credito o debito
    W->>DB: FOR UPDATE de esa cuenta, asientos, COMMIT
  end
  W->>DB: avanzar el cursor
```

El `UPDATE` de las pérdidas es el que decide. Solo pasan las que siguen `accepted` y con `applied_revision` menor a esta revisión. `bet_settlements` y el outbox se insertan únicamente con esos ids. Una repetición del lote no vuelve a emitir el evento ni pisa una revisión más nueva.

```sql
BEGIN;

UPDATE bets
SET status = 'lost',
    applied_revision = $revision
WHERE id = ANY($loss_ids)
  AND status = 'accepted'
  AND (applied_revision IS NULL OR applied_revision < $revision)
RETURNING id;

-- bet_settlements y outbox solo con los id devueltos

COMMIT;
```

Ese lote puede commitearse junto, porque no retiene filas de saldo. Quinientas pérdidas son una transacción de estado, no quinientos locks. El cursor se mueve cuando también terminaron los usuarios con dinero. Si el proceso muere antes, la página se repite y el `UPDATE` no encuentra las que ya cerró.

Una corrección no entra en este lote si el delta no es cero. Si había ganado y ahora pierde, hay que devolver plata o anotar deuda, y eso sigue siendo una transacción de esa cuenta. Si la revisión nueva sigue siendo pérdida y el neto anterior ya era cero, vuelve a este camino y `accounts` no se toca.

---

**User**

repasemos que nos falta, estas son las preguntas que el sistema tiene que responder:
Preguntas q
ue tu diseño tiene q
ue responder
1. Llegan dos ap
uestas del mismo usuario al mismo instante y juntas su
peran el saldo.
¿Qu
é pasa?
2. Un pedido de colocación hace timeout en el cliente y se reintenta. ¿Qu
é pasa?
3. Se resuelve un mercado con 500.000 ap
uestas abiertas. ¿Cómo se liq
uida, cu
ánto
tarda y q
u
é pasa si el proceso se m
uere a la mitad?
4. El mismo resultado llega dos veces. Llegan dos resultados de un mercado en el
orden incorrecto. Llega una corrección desp
u
és de haber pagado a los ganadores.
¿Qu
é pasa en cada caso?
5. ¿Cu
ál es la fuente de verdad del saldo y cómo lo reconstruirías o demostrarías?
6. ¿Qu
é reciben los eq
uipos de downstream, con q
u
é orden y garantías de entrega, y
cómo evolu
cionan los schemas de eventos en el tiempo?
7. ¿Qu
é se rompe primero a 10 veces el pico de carga y q
u
é harías?
8. ¿Cómo está organizado el código y por q
u
é esa estru
ctura para este problema?
Nombrá patrones si los usás, y cu
áles consideraste y dejaste afuera.
9. ¿Qu
é decidiste no construir o no resolver, y por q
u
é?
estas son los datos productivos:
Dimensión Valor
Usuarios registrados 3 millones
Usuarios concurrentes en pico 400.000
Ap
uestas colocadas, día de
semana tranq
uilo
200 por segundo
Ap
uestas colocadas, pico
sostenido
4.000 por segundo
Ap
uestas colocadas, ráfaga
desp
u
és de un gol
12.000 por segundo durante unos 60 segundos
Lecturas de saldo unas 20 por cada ap
uesta colocada
Ap
uestas abiertas en un mercado
pop
ular
hasta 500.000
Latencia al colocar ap
uesta p99 menor a 400 ms, lado servidor

y estos los criterios y porcentajes de evaluación:
Decisiones y tradeoffs: opciones pesadas, costos nombrados, elecciones q
ue
calzan con el problema
25%
Correctitud ante fallos: dinero, concurrencia, du
plicados, orden, recu
peración 20%
Encuadre del problema: huecos encontrados, asunciones declaradas, alcance
controlado
15%
Escala y medición: números detrás de las afirmaciones, SLOs, costo 15%
Colaboración con IA:
cómo dirigiste, desafiaste y verificaste 15%
Com
unicación: alguien podría construir a partir de esto 10% 

---

**Grok Build**

El diseño ya responde las preguntas 1, 2 y 4. Las 3, 5 y 6 están a medias. La 7 y la 8 no están respondidas. El repo sigue vacío, así que la rúbrica todavía no puede ver nada de esto.

| # | Estado | Lo que ya está cerrado | Lo que falta para poder responderla |
|---|---|---|---|
| 1 | Cerrada | Lock de la fila, entra la primera, la otra recibe fondos insuficientes | Pasarla en limpio. El test que intenta romper el saldo es el refuerzo, y es opcional |
| 2 | Cerrada | Misma clave y mismo cuerpo devuelven la misma decisión. Un timeout de lock no guarda clave | Nada de diseño |
| 3 | A medias | Página de 500, pérdidas sin tocar `accounts`, dinero por usuario, cursor, reintento idempotente | **Cuánto tarda.** No hay un número. Para sacarlo hay que asumir qué fracción de las 500.000 mueve plata, porque el brief no lo dice |
| 4 | Cerrada | Misma revisión no hace nada. Revisión vieja se ignora. Corrección es otra foto, con deuda si el dinero ya se fue | Nada de diseño. Hay que escribir los tres casos juntos |
| 5 | A medias | El ledger manda. `accounts` es el materializado. `bucket` `posted` o `receivable` | El procedimiento para demostrarlo: la query de reconstrucción y qué pasa si no cierra |
| 6 | A medias | SNS, filtro por equipo, at-least-once, sin orden en el bus, `ledger_seq` y `schema_version` | El catálogo: nombre del evento, campos y quién lo recibe. Sin eso otro equipo no puede construir |
| 7 | Abierta | El writer es el techo, y a 10× se parte por `user_id` | Corrimos ninguno de los números de arriba a 10× |
| 8 | Abierta | Un repo, API y workers separados | Carpetas, módulos y los patrones que dejamos afuera |
| 9 | A medias | Parlays, cashout, FX, riesgo en línea, cliente del proveedor de pagos, Kinesis, saldo negativo, segunda base | Una sola lista, cada ítem con el porqué |

Los números que pegaste y todavía no usamos: 3 millones de usuarios, 400.000 concurrentes, 200 / 4.000 / 12.000 apuestas por segundo, 20 lecturas por apuesta y el p99 de 400 ms contra un costo mensual. Con la ráfaga, las lecturas son 240.000 por segundo. A 10× son 120.000 apuestas por segundo y 2,4 millones de lecturas. Esa cuenta es la pregunta 7 y es el 15% de escala. Hoy es una opinión.

Contra la rúbrica, el peso está así:

| Criterio | Peso | Situación |
|---|---|---|
| Decisiones y tradeoffs | 25% | Las elecciones fuertes ya están: una base, captura al aceptar, deuda, SNS, pérdidas fuera del lock. Faltan los registros con la opción descartada, el costo y qué te haría cambiar de opinión |
| Correctitud ante fallos | 20% | Es la parte más cubierta. Falta escribirla y, si entra código, el test del saldo |
| Encuadre | 15% | Los huecos los encontramos en la conversación. `docs/assumptions.md` no existe y tiene límite de una página |
| Escala y medición | 15% | Es el agujero grande: duración de las 500.000, SLOs y cómo se miden, qué se rompe a 10×, costo, plan de rollout |
| Colaboración con IA | 15% | El ida y vuelta está. Falta exportar estos chats sin editar a `ai/transcripts/` y una página de `ai/notes.md` |
| Comunicación | 10% | Los diagramas están en el chat. El repo no tiene archivos, y alguien tiene que poder construir desde ahí |

El tope de páginas obliga a dejar de abrir ramas. El orden que más puntúa es cerrar la cuenta de escala, después los registros de las decisiones que ya tomamos, y ahí sí redactar los docs. La 8 entra en `docs/architecture.md`, no como un diseño nuevo.

---

**User**

que sería la rúbrica?

---

**Grok Build**

La rúbrica es la tabla con la que Draftea va a puntuar la entrega. Está en el brief, bajo "Cómo evaluamos". Suma 100%. No mide cuántas páginas escribiste. Mide si las decisiones se bancan.

| Qué miran | Peso | Qué tiene que verse en la entrega |
|---|---|---|
| Decisiones y tradeoffs | 25% | Para cada elección fuerte, las otras opciones que consideraste, el costo de la que elegiste y qué te haría cambiarla. Una base sola, SNS en vez de Kinesis, la deuda en lugar del saldo negativo |
| Correctitud ante fallos | 20% | Que la plata no se pierda, no se invente y no se pague dos veces cuando hay dos apuestas a la vez, un reintento, un resultado repetido, uno fuera de orden, una corrección o un worker que muere a la mitad |
| Encuadre del problema | 15% | Los huecos y las contradicciones del brief, la asunción que tomaste en cada uno y lo que dejaste afuera a propósito |
| Escala y medición | 15% | Números detrás de lo que afirmás: cuánto tardan las 500.000, cómo medís el p99 y el 99,95%, qué se rompe a 10× y un costo mensual aproximado |
| Colaboración con IA | 15% | Los chats completos, sin editar, y una página de dónde la IA se equivocó, qué le corregiste y cómo lo verificaste |
| Comunicación | 10% | Que otro ingeniero pueda construir el sistema desde el repo, sin haber estado en esta conversación |

El 25% más el 20% es casi la mitad de la nota, y es diseño: elegir y que el dinero sobreviva a los fallos. El 15% de escala es el agujero que vimos recién, porque esos números todavía no están corridos. El 15% de IA no se gana usando el asistente. Se gana mostrando que lo empujaste, como cuando sacaste la segunda base, Kinesis y el commit de 500 usuarios.

---

**User**

empecemos con la que estan a medias. La 3 pregunta cuanto tarda, se puede deducir del dato de 500.000 apuestas abiertas y que el 95% tienen que estar dentro de los 60 segundo?

---

**Grok Build**

Esos dos números fijan el plazo, no la duración. De ahí sale la velocidad mínima que hay que sostener. Cuánto tarda de verdad sale de cómo escribimos y de cuántas apuestas mueven plata, y ese porcentaje el brief no lo da.

El 95% de 500.000 es 475.000 apuestas. En 60 segundos hay que liquidarlas a **7.900 por segundo**. El 5% que queda, 25.000, puede tardar hasta 5 minutos: eso es solo **1.700 por segundo** si se usara todo el margen. El número que manda es el de los 60 segundos. Un diseño más rápido puede terminar antes. Uno más lento no cumple el plazo aunque el promedio de los 5 minutos cierre.

El tiempo se va en las escrituras. Encontrar las 500.000 por el índice es cuestión de segundos.

| Camino | Qué hace | Estimación |
|---|---|---|
| Pierde, delta cero | Un lote de 500, sin tocar `accounts`. Son 1.000 transacciones | Del orden de **15 a 50 segundos** con pocos workers. No compite por la fila del saldo |
| Gana, anula o corrige | Una transacción por usuario | Hay que sostener **~8.000 commits por segundo** para entrar en los 60 segundos |

Esa velocidad no está medida contra Aurora. La cifra de planificación es **5 ms** por transacción corta de un usuario: una conexión sola hace unos 200 commits por segundo. Para 7.900 hacen falta unas **40 transacciones en paralelo**, de usuarios distintos. Con eso, el peor caso —las 475.000 mueven plata— queda **alrededor del minuto**. Si durante ese minuto el mismo writer también está absorbiendo la ráfaga de 12.000 colocaciones, los 60 segundos no alcanzan. Los 5 minutos siguen siendo el margen.

Para la respuesta de la pregunta 3 usaría esto: el plazo pide 7.900 liquidaciones por segundo. Las pérdidas salen en un lote y no deciden el reloj. El reloj lo deciden las que mueven dinero, y las dimensionamos como si fueran todas, en unas 40 transacciones paralelas, para terminar el 95% cerca de los 60 segundos. El supuesto que hay que declarar es el de los 5 ms, porque no hay un benchmark.

---

**User**

oka, entonces ese dato deberíamos obtenerlo de pruebas de estres, obtener la demora y en base a eso ver cuantas transacciones en paralelo usar en el worker

---

**Grok Build**

Sí. Los 7.900 por segundo salen del plazo y no se miden. Los 5 ms y las 40 transacciones en paralelo son un supuesto hasta que un stress test los reemplace.

El test tiene que correr la transacción real, en una base del mismo tamaño que producción, con las 500.000 apuestas repartidas en muchos usuarios. En el camino de dinero: lock de la cuenta, asiento, actualización de saldo y outbox. En el de pérdidas: el lote de 500, sin tocar `accounts`. Las dos demoras se miden aparte.

La concurrencia del worker queda en configuración, no fija en el código:

`paralelas = techo(7.900 × demora_medida_en_segundos)`

Si el test dice 5 ms, son unas 40. Si dice 8 ms, son unas 64. Se usa la menor cantidad que sostiene los 7.900.

Hay que repetirlo con colocaciones al mismo tiempo, a 200 y a 4.000 por segundo. En una base vacía la demora sale más baja de la real. El techo aparece cuando agregar workers ya no sube la tasa, o cuando el p99 de colocar se acerca a 400 ms. Ahí no se suma paralelismo: el writer está lleno y ese caso es el que se declara, no se esconde subiendo el pool.

---

**User**

sigamos con el 5

---

**Grok Build**

La fuente de verdad es `ledger_entries`, append-only, ordenado por `ledger_seq` de esa cuenta. La fila de `accounts` es un cache que se actualiza en la misma transacción. Si no coinciden, manda el ledger y la fila se reescribe desde ahí. Nunca al revés.

Hoy el contabilizado y la deuda ya se reconstruyen sumando. Lo retenido por retiros, no: vive en filas de `withdrawals` que se actualizan. Un regulador que pregunte por qué bajó el disponible no lo encuentra en el diario. Para que las tres cifras salgan del mismo lugar, el retiro también deja asiento, en un tercer `bucket`, `held`.

| Bucket | Suma | Qué es |
|---|---|---|
| `posted` | `posted_balance_minor` | Plata de la cuenta. No baja de cero |
| `receivable` | `amount_due_minor` | Lo que el usuario debe |
| `held` | `pending_withdrawal_minor` | Retiros pedidos y todavía no confirmados |

```text
disponible = 0 si amount_due > 0
             si no, posted − pending
```

Un retiro de 200 con saldo 1.000 anota `held +200`. El contabilizado sigue en 1.000 y el disponible pasa a 800. Si el proveedor confirma, en la misma transacción van `held −200` y `posted −200`. Si falla, solo `held −200`. Si una corrección achica un retiro que sigue en `pending`, el asiento es un `held` negativo por ese monto.

Para un usuario se demuestra releyendo sus asientos en orden de `seq`. El acumulado de cada bucket tiene que cerrar con las tres columnas, `max(seq)` tiene que ser igual a la cantidad de asientos, y cada fila apunta al depósito, la apuesta, el retiro o la revisión que la explica. No se reconstruye rejugando las apuestas: un comando repetido no vuelve a escribir porque la clave de idempotencia del asiento ya está.

En el camino de la colocación no se hace ese `SUM`. A 12.000 por segundo sería otra escritura de más. La transacción solo suma el monto del asiento nuevo al cache y rechaza si el resultado rompe las reglas: contabilizado y deuda no negativos, retenido no mayor que el contabilizado, y sin saldo libre mientras haya deuda.

La prueba de todo el sistema corre en el reader, por cuenta, desde el último `seq` ya conciliado, no desde el día cero:

```sql
SELECT a.id
FROM accounts a
JOIN (
  SELECT account_id,
         SUM(amount_minor) FILTER (WHERE bucket = 'posted')     AS posted,
         SUM(amount_minor) FILTER (WHERE bucket = 'receivable') AS due,
         SUM(amount_minor) FILTER (WHERE bucket = 'held')       AS held,
         MAX(seq) AS max_seq,
         COUNT(*) AS n
  FROM ledger_entries
  WHERE seq > a.reconciled_seq
  GROUP BY account_id
) l ON l.account_id = a.id
WHERE a.posted_balance_minor <> l.posted
   OR a.amount_due_minor    <> l.due
   OR a.pending_withdrawal_minor <> l.held
   OR a.ledger_seq <> l.max_seq
   OR l.max_seq <> l.n + a.reconciled_seq;
```

Si una cuenta no cierra, se pagina, se deja de operar esa cuenta y se reescriben las columnas desde el ledger. El diario no se edita. El archivo de cinco años va a S3 partido por cuenta, así esa misma suma se puede hacer para un usuario sin recorrer a los otros tres millones.

---

**User**

veo bien lo del held sin eso el disponible baja y en el diario no hay ningún asiento.
la query no cierra. el SUM es solo de los seq nuevos y lo comparás contra el saldo completo, así que una cuenta sana da mal. y adentro del JOIN usás a.reconciled_seq, donde a no existe: tiene que ser LATERAL. hay que guardar el saldo ya conciliado y comparar contra reconciled_posted + lo nuevo. el max(seq) solo sirve para ver huecos, no los montos.
un held negativo no cobra la corrección. suelta el retiro y esa plata vuelve al disponible. en la misma transacción tiene que entrar el débito a posted o, si no alcanza, la deuda.
y no frenaría la cuenta desde el reader. puede ir atrasado y congelás una cuenta que el writer ya arregló. chequear, se puede en el reader. frenar y reescribir las columnas, en el writer, con el mismo FOR UPDATE. el diario no se toca.

---

**Grok Build**

El `held` negativo solo suelta el retiro. En la misma transacción tiene que cobrarse la corrección: débito a `posted` por lo que haya quedado libre y, si no alcanza, el resto a `receivable`.

Con contabilizado 200, retenido 200 y una corrección de 250, el disponible arranca en 0. El libre no alcanza, así que se suelta el retiro entero.

| Paso, en una sola transacción | Contabilizado | Retenido | Deuda | Disponible |
|---|---:|---:|---:|---:|
| Al empezar | 200 | 200 | 0 | 0 |
| `held −200` | 200 | 0 | 0 | 200 |
| `posted −200` | 0 | 0 | 0 | 0 |
| `receivable +50` | 0 | 0 | 50 | 0 |

Si la transacción terminara en el `held −200`, el disponible volvería a 200 y la corrección no se cobró. Si el libre ya alcanza, no hay asiento `held`: solo el débito a `posted`. Un retiro `submitted` no se suelta.

La conciliación guarda, por cuenta, el corte ya verificado: `reconciled_seq`, `reconciled_posted`, `reconciled_due` y `reconciled_held`. El reader compara el saldo completo contra ese corte más los asientos nuevos. `max(seq)` entra solo para ver huecos.

```sql
SELECT a.id
FROM accounts a
CROSS JOIN LATERAL (
  SELECT
    COALESCE(SUM(e.amount_minor) FILTER (WHERE e.bucket = 'posted'), 0)     AS delta_posted,
    COALESCE(SUM(e.amount_minor) FILTER (WHERE e.bucket = 'receivable'), 0) AS delta_due,
    COALESCE(SUM(e.amount_minor) FILTER (WHERE e.bucket = 'held'), 0)       AS delta_held,
    MAX(e.seq) AS max_seq,
    COUNT(*)   AS n
  FROM ledger_entries e
  WHERE e.account_id = a.id
    AND e.seq > a.reconciled_seq
) l
WHERE a.posted_balance_minor     <> a.reconciled_posted + l.delta_posted
   OR a.amount_due_minor         <> a.reconciled_due    + l.delta_due
   OR a.pending_withdrawal_minor <> a.reconciled_held   + l.delta_held
   OR (l.n = 0 AND a.ledger_seq <> a.reconciled_seq)
   OR (l.n > 0 AND l.max_seq <> a.reconciled_seq + l.n);
```

El reader y el ledger de esa query tienen que salir del mismo snapshot. Si una cuenta no cierra, el reader solo la marca como candidata. En el writer se toma la fila con `FOR UPDATE` y se vuelve a calcular. Si ahí cierra, el reader iba atrasado: se adelanta el corte y la cuenta sigue operando. Si no cierra, se frena esa cuenta y se reescriben las tres columnas y el corte desde la suma del ledger. Los asientos no se modifican.

---

**User**

oka, entonces sigamos con el punto 6

---

**Grok Build**

Los equipos de downstream no leen la base. Reciben un evento por cada hecho ya commiteado, publicado desde el outbox hacia SNS. Cada equipo tiene su cola y un filtro. Si no están suscritos, no les llega.

La entrega es al menos una vez. El `event_id` es el id de la fila del outbox: un reintento del publicador manda el mismo id, y el consumidor deduce con eso. No hay orden en SNS ni en SQS. El orden por cuenta existe solo en los eventos que escriben el ledger, y es `ledger_seq`. Una pérdida no escribe asiento, así que ese evento no trae seq y no entra en esa orden. Un hueco en la secuencia es un evento de dinero que todavía no llegó, o que no se publicó.

SQS retiene lo no consumido hasta 14 días. La cola y la dead-letter queue son de cada equipo. Si dejan de leer, no se frena el publicador. Se pagina cuando envejece el outbox. SNS no se rebobina. El dinero histórico se reconstruye desde el ledger en S3. El desenlace de la apuesta, incluida la pérdida, desde `bet_settlements` archivado. El ledger solo no alcanza para saber que alguien perdió.

| Evento | Cuándo se emite | `ledger_seq` | Quién lo recibe |
|---|---|---|---|
| `DepositConfirmed` | Entró la confirmación. Trae cuánto pagó deuda y cuánto sumó al contabilizado | Sí | Bonos, analytics |
| `BetAccepted` | Se debitó el stake | Sí | Riesgo, notificaciones, analytics |
| `BetRejected` | Rechazo guardado: fondos, deuda o cuenta frenada. Una cuota vencida no emite nada, porque no hay transacción | No | Riesgo, analytics |
| `BetSettled` | Primera liquidación. En una pérdida el delta es cero y no viaja el saldo | Solo si movió plata | Bonos, notificaciones, analytics |
| `BetCorrected` | Revisión nueva sobre una apuesta ya liquidada. Trae el delta de `posted`, `held` y `receivable` | Sí | Bonos, notificaciones, analytics |
| `WithdrawalRequested` | Se retuvo el monto (`held` positivo) | Sí | Integración de pagos, notificaciones |
| `WithdrawalAdjusted` | Una corrección soltó un retiro que seguía en `pending`. No cobra la corrección: ese cobro va en `BetCorrected` | Sí | Integración de pagos, notificaciones |
| `WithdrawalCompleted` | El proveedor pagó. `held` negativo y débito a `posted` | Sí | Integración de pagos, notificaciones, analytics |
| `WithdrawalFailed` | El proveedor falló. Se suelta el `held` y, si había deuda, esa plata la paga en la misma transacción | Sí | Integración de pagos, notificaciones |
| `AccountRestricted` | El writer frenó la cuenta después de una conciliación que no cerró | No | Riesgo, notificaciones |

Los reportes regulatorios no usan la cola como archivo. Usan el ledger y las liquidaciones en S3. Pueden suscribirse si además quieren tiempo real.

Todos los eventos comparten el mismo sobre. Los atributos para el filtro son `event_type`, `schema_version` y `currency`. El cuerpo repite el sobre y agrega los datos del hecho.

```json
{
  "event_id": "6f1c0c3e-1b2a-4d5e-9a10-0a1b2c3d4e5f",
  "event_type": "BetAccepted",
  "schema_version": 1,
  "occurred_at": "2026-12-14T23:10:00Z",
  "account_id": "a1",
  "user_id": "u1",
  "currency": "MXN",
  "ledger_seq": 18,
  "bet_id": "b1",
  "market_id": "m1",
  "selection_id": "s1",
  "stake_minor": 10000,
  "odds_millis": 2500,
  "posted_balance_minor": 90000,
  "pending_withdrawal_minor": 0,
  "amount_due_minor": 0
}
```

Un campo nuevo sube `schema_version` y se publica una sola vez. Quien lee la versión anterior ignora lo que no conoce. No se cambia el significado de un campo ni se borra. Si el hecho pasa a ser otro, es un `event_type` nuevo: se publican los dos hasta que nadie filtre por el viejo, y después el viejo se deja de emitir. Cada uno lleva su propio `event_id`.

---

**User**

no veo el payload del mensaje en si, osea, debería tener un json con un payload que pueda cambiar segun la novedad y un parámetro para que los sqs puedan filtrar la/las novedades que necesiten

---

**Grok Build**

El mensaje tiene dos partes. El atributo `event_type` es lo que usa el filtro de la suscripción. El cuerpo es un sobre fijo más un `payload` que cambia según la novedad.

```json
{
  "event_id": "6f1c0c3e-1b2a-4d5e-9a10-0a1b2c3d4e5f",
  "event_type": "BetAccepted",
  "schema_version": 1,
  "occurred_at": "2026-12-14T23:10:00Z",
  "account_id": "a1",
  "user_id": "u1",
  "currency": "MXN",
  "ledger_seq": 18,
  "payload": {
    "bet_id": "b1",
    "market_id": "m1",
    "selection_id": "s1",
    "stake_minor": 10000,
    "odds_millis": 2500,
    "posted_balance_minor": 90000,
    "pending_withdrawal_minor": 0,
    "amount_due_minor": 0
  }
}
```

En SNS esos tres van como atributos del mensaje, que es lo que la política de la cola puede mirar: `event_type`, `schema_version` y `currency`. El cuerpo los repite para quien consume, pero el filtro no depende del JSON.

Riesgo, que solo quiere apuestas aceptadas:

```json
{
  "event_type": ["BetAccepted"]
}
```

Notificaciones, con varias novedades:

```json
{
  "event_type": ["BetAccepted", "BetSettled", "BetCorrected", "WithdrawalCompleted"]
}
```

El `payload` de una pérdida no trae saldo, porque esa transacción no tocó la cuenta. `ledger_seq` va en `null`.

```json
{
  "event_id": "91aa",
  "event_type": "BetSettled",
  "schema_version": 1,
  "occurred_at": "2026-12-14T23:40:00Z",
  "account_id": "a1",
  "user_id": "u1",
  "currency": "MXN",
  "ledger_seq": null,
  "payload": {
    "bet_id": "b1",
    "market_id": "m1",
    "selection_id": "s1",
    "revision": 3,
    "outcome": "lost",
    "stake_minor": 10000,
    "odds_millis": 2500,
    "net_amount_minor": 0
  }
}
```

Una corrección sí mueve plata, así que el `payload` es otro:

```json
{
  "event_id": "92bb",
  "event_type": "BetCorrected",
  "schema_version": 1,
  "occurred_at": "2026-12-14T23:55:00Z",
  "account_id": "a1",
  "user_id": "u1",
  "currency": "MXN",
  "ledger_seq": 41,
  "payload": {
    "bet_id": "b1",
    "market_id": "m1",
    "previous_revision": 3,
    "revision": 4,
    "previous_outcome": "won",
    "outcome": "lost",
    "delta_minor": -25000,
    "posted_delta_minor": -20000,
    "held_delta_minor": 0,
    "due_delta_minor": 5000,
    "posted_balance_minor": 0,
    "pending_withdrawal_minor": 0,
    "amount_due_minor": 5000
  }
}
```

Un campo nuevo entra adentro de `payload` y sube `schema_version`. El atributo `event_type` no cambia, así que las colas que ya filtran por esa novedad la siguen recibiendo.

---

**User**

sigamos con el punto 7

---

**Grok Build**

Lo primero que se rompe es el writer de Aurora. Hoy la ráfaga son 12.000 colocaciones por segundo, cada una una transacción sobre la fila del usuario. A diez veces son 120.000 por segundo, durante un minuto, y hay un solo writer. No hay una segunda instancia a la que derivarlas.

Ese número no está medido. El stress test tiene que decir cuántos commits por segundo sostiene un writer con el p99 de colocar por debajo de 400 ms. Con lo que ya sabemos del tamaño de esa transacción, 120.000 queda muy por encima de un nodo. En ese minuto se va el 99,95%: el presupuesto del mes son unos 22 minutos.

| | Pico de hoy | ×10 |
|---|---:|---:|
| Colocación, ráfaga | 12.000/s | 120.000/s |
| Colocación, sostenido | 4.000/s | 40.000/s |
| Lecturas de saldo | 240.000/s | 2.400.000/s |
| Usuarios concurrentes | 400.000 | 4.000.000 |
| Liquidar el 95% de un mercado de 500.000 | 7.900/s | 7.900/s |

El mercado de 500.000 no lo multipliqué. Diez veces el pico es la carga de colocación, las lecturas y los concurrentes. Si ese partido también tuviera diez veces más apuestas, la liquidación pasa a unos 79.000 commits por segundo y cae sobre los mismos writers.

Lo que haría es partir por `user_id` recién cuando el test muestre que un writer no entra en el p99. Misma forma de tablas en cada nodo, foreign keys adentro del nodo, y la colocación sigue siendo una transacción local. La cantidad de nodos sale de `techo(120.000 / commits_medidos_por_writer)`, dejando lugar para liquidar en esos mismos nodos. Cada nodo liquida las apuestas de ese mercado que ya tiene, con el índice local. No volvería a armar una base ordenada por mercado.

Después de eso se quedan cortos los readers. 2,4 millones de lecturas por segundo no entran en uno, y se suman readers. La consulta de saldo no pasa al writer. La API, en Fargate, escala de a tareas para los 4 millones de conexiones. SNS aguanta la ráfaga de un minuto. El feed de cuotas no crece con las apuestas: crece con los partidos, no con los 120.000 pedidos.

No pondría el saldo autoritativo en Redis ni encolaría la colocación. Lo primero rompe la fuente de verdad. Lo segundo se come los 400 ms.

---

**User**

veamos el punto 8, que propones?

---

**Grok Build**

Un solo repositorio y una sola imagen. En producción corre como procesos distintos del mismo binario, porque la API y la liquidación se escalan aparte, pero el código que mueve la plata es uno solo. El lenguaje que usaría es Go: la transacción se lee entera en una función y no hay un framework administrándola.

```text
cmd/
  api/            colocación, saldo, depósitos, retiros, webhook de resultados
  settlement/     páginas, pérdidas en lote, dinero por usuario
  outbox/         publica a SNS después del commit
  odds/           la conexión al servicio de cuotas y Redis
  archive/        ledger y bet_settlements a S3
  reconcile/      la query del reader y el FOR UPDATE en el writer
internal/
  account/        el único que actualiza accounts y appendea el ledger
  bet/            aceptar, rechazar, idempotencia
  settlement/     delta cero contra delta con plata
  deposit/
  withdrawal/
  result/         revisión nueva, vieja o repetida
  odds/           caché en memoria y la regla de 1 segundo
  outbox/
  postgres/
```

`account` es el módulo que justifica la estructura. Ahí están el `FOR UPDATE`, el disponible, el corte entre `posted`, `held` y `receivable`, y el asiento. Colocar, depositar, retirar y liquidar arman el movimiento y se lo pasan. Ningún handler escribe SQL contra `accounts`. Si la regla de la corrección cambia, cambia en un solo lugar, y el test de las dos apuestas simultáneas vive al lado de esa función.

Las reglas que no necesitan la base quedan en funciones puras: si la cuota sirve, si la apuesta es pérdida, y cómo se parte un débito entre saldo libre, retiro `pending` y deuda. Esas se testean sin Postgres. El lock, no. Ese test usa la base de verdad.

| Patrón | Para qué |
|---|---|
| Monolito modular, varios procesos | Seis personas operan una imagen. La liquidación escala sin duplicar la regla del saldo |
| Lock pesimista de la fila | El chequeo y los inserts tienen que ver el mismo saldo |
| Diario append-only con fila materializada | Se reconstruye el saldo sin rehacer la apuesta en el camino caliente |
| Outbox en la misma transacción | No se publica lo que no se commiteó |
| Receptor idempotente | Depósitos, resultados y la misma clave de colocación |

Dejé afuera partir en microservicios de wallet, apuestas y liquidación. El débito y la apuesta tienen que commitear juntos, y con seis personas el on-call se lo lleva el mapa de servicios. Dejé afuera event sourcing de todo el sistema: el diario es solo el dinero. La apuesta tiene estado, y la pérdida no escribe asiento. Dejé afuera un CQRS con otro store de lecturas: alcanza el reader de Aurora. Dejé afuera sagas y two-phase commit, porque no hay una segunda base que coordinar. Y dejé afuera el lock optimista: un `version` que falla obliga a reintentar la decisión, y con dos apuestas simultáneas la que pierde tiene que ver el saldo ya debitado, no chocar y volver a empezar.

---

**User**

por lo que veo en tu propuesta no consideras ddd y clean architecture, por qué?

---

**Grok Build**

Las consideré y las dejé afuera del esqueleto de carpetas. Del DDD me quedé con lo que coincide con el límite de consistencia. De Clean Architecture, con las reglas que no tocan la base.

El agregado es la cuenta. El invariante —contabilizado, retenido, deuda, disponible— se cumple o no se cumple entero, y el límite es la fila con el `FOR UPDATE`. Los eventos de dominio son los del outbox. El contexto es este sistema: wallet y liquidación. KYC, el cálculo de cuotas, el cliente del proveedor de pagos y los equipos de downstream quedan afuera. Eso ya es DDD, sin carpetas `entity`, `valueobject` y `repository`.

No armé el repo en capas concéntricas porque el invariante de este problema es la transacción de Postgres, no un objeto en memoria. El débito, la apuesta, la idempotencia y el outbox tienen que commitear juntos. Si eso queda detrás de un `AccountRepository.Save` llamado desde un use case, el lock y el orden de los inserts pasan al adapter. En un incidente de plata, ese es el código que hay que leer, y queda en el borde en vez del centro.

Las reglas que sí entran al centro, y que se testean sin base, ya están separadas: si la cuota sirve, si el delta es cero, y cómo se parte un débito entre saldo libre, retiro `pending` y deuda. Ahí Clean Architecture paga. En el `COMMIT`, no.

Con seis personas y on-call, una carpeta `domain`, otra `application` y otra `infrastructure` por cada acción obliga a recorrer cuatro directorios para ver una colocación. Prefiero `internal/account`, con la regla pura al lado de la función que abre la transacción, y que colocar, liquidar y retirar la llamen. El handler HTTP no escribe SQL. Eso es el use case, sin la cebolla.

En la respuesta de la pregunta 8 las nombraría entre lo que dejé afuera, con este límite: el agregado y los eventos se quedan. El mapa de capas, no.

---

**User**

sigamos con la 9

---

**Grok Build**

La pregunta 9 es el alcance que cortamos a propósito. Lo que el brief ya deja afuera se nombra y no se diseña. El resto son cosas que consideramos y decidimos no construir, o no resolver de forma automática.

El brief deja afuera el registro y el KYC, el cliente del proveedor de pagos, el cálculo de cuotas, el frontend y los sistemas de bonos, riesgo, analytics y reportes. Nosotros publicamos el evento y recibimos el webhook. No operamos lo que hay del otro lado.

| No construimos | Por qué |
|---|---|
| Parlays, cashout y apuestas gratis | El brief habla de una selección. Cambian la liquidación y el débito |
| Conversión de moneda | Hay una segunda moneda en 12 meses, no un tipo de cambio. Una cuenta por usuario y moneda, desde el día uno |
| Límites de producto, topes y autoexclusión | Alcanza con un stake mayor a cero que entre en el disponible. Lo demás es producto y está pegado al KYC |
| Un ok de riesgo antes de debitar | Riesgo reacciona al `BetAccepted`. Esperarlo mete otro sistema en los 400 ms |
| Shards el día uno | Un writer alcanza hasta que el stress test muestre que el p99 no entra. Partir por `user_id` es el plan del ×10, no el arranque |
| Saldo autoritativo en Redis, cola delante de la colocación, segunda base por mercado, Kinesis | Ya están en la 8. Redis no es el diario, la cola se come los 400 ms, y el índice de `bets` alcanza para las 500.000 |

| No lo resolvemos solos | Por qué |
|---|---|
| Soltar un retiro porque el proveedor no contesta | El dinero puede haber salido. El `held` queda, se alerta, y lo suelta la respuesta del proveedor o una persona |
| Éxito del proveedor y, después, un fallo | No hay un reverso automático. Es un asiento compensatorio operativo. Lo automatizaría solo con un contrato claro de su parte |
| La apuesta que entra en el instante en que el cierre todavía no llegó | Queda aceptada y se liquida. Cerrarla a tiempo dependería de un RPC a cuotas, y eso lo sacamos del camino caliente |
| El pool de liquidación en 40 | Sale de `techo(7.900 × demora medida)`. No se hardcodea |
| El costo mensual fino | El brief da piso, pico y ráfaga, no el día típico. Sin esa tasa, una factura es un número inventado |
| Rebobinar SNS, frenar una cuenta desde el reader, editar un asiento | La historia está en S3. El reader solo marca candidatos. El diario no se reescribe |
| Evento cuando la cuota está vencida | No hay transacción, así que no hay novedad. El reintento puede volver a cotizar |
| Cobrar una corrección soltando un retiro `submitted` | Ese monto puede estar pagándose. Se anota deuda y se espera al proveedor |
| Pagar deuda de una moneda con depósito de otra | La deuda es de esa cuenta. No hay tipo de cambio que cruce el cobro |

---

**User**

como estamos ahora con la rúbrica?

---

**Grok Build**

Las nueve preguntas ya tienen respuesta de diseño. La rúbrica no puntúa esta conversación: puntúa el repo, y el repo sigue vacío. Con lo que hay hoy, un revisor no tiene nada que leer.

| Criterio | Peso | Cómo está el contenido | Qué falta para que cuente |
|---|---|---|---|
| Decisiones y tradeoffs | 25% | Es lo más fuerte. Una base, captura al aceptar, deuda, `held`, SNS, pérdidas fuera del lock, sin DDD de carpetas. En cada una quedó la opción que salió y por qué | Bajarlas a 5–8 registros: qué más miramos, qué resignamos y qué nos haría cambiar. El costo sigue siendo cualitativo |
| Correctitud ante fallos | 20% | Cubre las nueve fallas que les importan: dos apuestas, reintento, 500.000, duplicado, orden, corrección, worker muerto, conciliación | Falta pasarlo en limpio. El test del saldo no está, y es el único código que suma acá |
| Encuadre | 15% | Los huecos del brief los vimos al principio: liquidar rápido contra corregir, el 99,95% contra el servicio de cuotas, un saldo contra el disponible | No están escritos en una página, con la asunción y la pregunta que le haríamos a Draftea |
| Escala y medición | 15% | Ya están las cuentas: 7.900 liquidaciones por segundo, 120.000 colocaciones y 2,4 millones de lecturas a ×10, y que el writer se rompe primero | Falta cómo se mide el p99 y el 99,95%, el plan de rollout y un costo mensual. Sin la tasa media, el costo es un rango, no una factura |
| Colaboración con IA | 15% | El ida y vuelta está: sacaste la segunda base, Kinesis, el commit de 500, el `held` que no cobra, y la query que comparaba mal | Falta exportar estos chats sin editar y una página de qué corregiste y cómo lo verificaste |
| Comunicación | 10% | Los diagramas y los payloads alcanzan para que alguien construya | Están en el chat. El README y los docs, con el tope de páginas, no existen |

Correctitud y decisiones son las que ya se pueden redactar sin abrir otra rama. Encuadre es una sentada corta: esa lista del primer día, en una página. Escala es el único hueco de contenido que todavía mueve el 15%: la medición de los SLO, el rollout y el costo. El 15% de IA y el 10% de comunicación aparecen recién cuando eso está en el repo.

---

**User**

completemos lo que falta de Escala y Medición, el p99 de colocar se toma del lado del servidor, desde que entra el request hasta que sale la respuesta, en ventanas de 5 minutos, con un histograma. No se promedia el p99 de cada task. Cuenta como éxito un rechazo de negocio: fondos insuficientes, mercado suspendido, cuota distinta. Cuenta como caída un timeout, un 5xx y el lock_timeout. El 99,95% es esa misma cuenta en el mes, unos 22 minutos. El reloj de liquidación arranca cuando se persiste la revisión, no cuando el proveedor la mandó.
Para el rollout conbinemos blue green con canary, asi liberamos por porcentaje y vamos viendo las metricas, si hay que hacer un rollout, se hace rápido con la image viva de la versión anterior. Podemos dejar 24 hs viva es imagen.
Respecto a los costos, podemos buscar en aws un estimado en base a los componentes que vamos a usar y el flujo que vamos a menejar? 

---

**Grok Build**

El p99, el 99,95% y el reloj de liquidación quedan como los definiste. Voy a bajar el rollout a blue/green con canary y a armar el costo con precios de AWS para esta carga.

El indicador de colocar se mide en el servidor, del momento en que entra el pedido hasta que sale la respuesta. Todas las tasks publican la latencia al mismo histograma, sin dimensión de task: el p99 de una ventana de 5 minutos es el de todos los pedidos juntos. Promediar el p99 de cada task no sirve.

Cuenta como éxito una aceptación y un rechazo de negocio: fondos insuficientes, mercado suspendido o cuota distinta. Cuenta como caída un timeout, un 5xx y el `lock_timeout`. El 99,95% es esa razón sobre las colocaciones del mes. El 0,05% de un mes de reloj son unos 22 minutos. Con la tasa de abajo, el mes tiene unas 605 millones de colocaciones y el presupuesto es de unas 300.000 fallas. En la ráfaga de 12.000 por segundo, una caída total se come ese presupuesto en unos 25 segundos.

El reloj de liquidación arranca cuando queda persistida la revisión en `market_results`, no cuando el proveedor la envió. El 95% y los 5 minutos se miden contra ese instante.

El deploy es blue/green de ECS con CodeDeploy, en canary. Sube un target group nuevo al lado del que está sirviendo, pasa 10% del tráfico, espera una ventana de 5 minutos entera, y mira el p99 y la razón de caídas. Si entran, sigue a 50% y después a 100%. Si no, el peso vuelve al target group anterior en segundos: ese rollback no reconstruye nada. La imagen anterior queda en ECR 24 horas para un rollback posterior, que es volver a desplegar esa task definition. No dejamos las dos flotas prendidas 24 horas. La API va primero. Los workers, sobre la misma imagen, enseguida. Se corta el canary si el p99 de la ventana pasa 400 ms o si la razón de caídas se come el presupuesto del mes.

Los precios son de lista, on-demand, us-east-1, vigentes a diciembre de 2026. Conviene correr en México Central por latencia. Allá ElastiCache está unos puntos arriba. El brief no da el día típico, así que el variable usa este supuesto: 12 horas a 200 apuestas por segundo todos los días, y 8 días al mes con 3 horas extra a 4.000 por segundo. Son unas **605 millones de apuestas por mes**. La ráfaga de 60 segundos la absorbe la capacidad que ya está paga.

| Pieza | Cómo se cuenta | USD/mes |
|---|---|---:|
| Aurora writer `db.r6g.4xlarge` | 730 h, hasta que el test diga que alcanza uno menor | 1.515 |
| Aurora reader, igual | las ~20 lecturas por apuesta | 1.515 |
| Aurora storage | 1 TB caliente, unos 30 días | 100 |
| Aurora I/O Standard | 15 I/O por apuesta × 605 M × $0,20 / millón | 1.815 |
| Fargate | API, workers, outbox, cuotas, archivo. Unas 10.500 task-horas de 1 vCPU y 2 GB, a $0,049 | 520 |
| ElastiCache Redis | dos `cache.r6g.large`, primario y réplica | 300 |
| ALB | hora + LCU, sobre todo conexiones | 150 |
| WAF | $0,60 / millón sobre colocaciones y lecturas, unas 12.700 millones de requests | 7.630 |
| SNS | dos eventos por apuesta, $0,50 / millón. La entrega a SQS no se cobra. Las colas las pagan los otros equipos | 650 |
| S3 | archivo del ledger y de las liquidaciones, año 1 | 80 |
| Salida a internet, NAT, CloudWatch, KMS, Route 53, ECR | | 850 |
| **Total** | | **unos 15.100** |

El writer y el reader se pagan enteros todo el mes porque el pico los define, no el promedio. Fargate no: se escala a las 4.000 por segundo y la ráfaga de un minuto casi no pesa, porque se factura por segundo.

WAF es la mitad de la factura, por las 20 lecturas por apuesta. Si el ACL cubre solo colocar, depositar, retirar y los webhooks, esa línea baja a unos 400 dólares y el total queda cerca de **8.000**.

Aurora I/O-Optimized sale unos 800 dólares menos con estos 15 I/O por apuesta, y bastante menos si el test muestra más I/O. La instancia y el modo de I/O se cierran con el stress test. Esto es el techo de lista, sin reserved instances. Un año de reserva en Aurora baja esa línea cerca de un 40%, y no lo metí en los 15.100.

---

**User**

los workers que serían aca? lo sqs?

---

**Grok Build**

No. Los workers son procesos nuestros en Fargate. SQS son las colas de los otros equipos, y no entran en esa línea.

En los 520 dólares de Fargate van estos procesos, todos de la misma imagen:

| Proceso | Qué hace |
|---|---|
| API | Colocar, saldo, depósitos, retiros y el webhook que guarda la revisión |
| Settlement | Lee las páginas en Aurora, cierra las pérdidas en lote y liquida el dinero por usuario |
| Outbox | Después del commit publica a SNS |
| Odds | Mantiene la conexión al servicio de cuotas y escribe en Redis |
| Archive | Copia el ledger y las liquidaciones a S3 |
| Reconcile | Corre la query en el reader y, si hace falta, el `FOR UPDATE` en el writer |

El de liquidación no consume una cola. Toma el `settlement_job` de Aurora. SNS entrega a las colas SQS de riesgo, bonos, notificaciones, analytics y pagos. Esas colas las pagan ellos. Nosotros pagamos el publish, que es la línea de SNS.

---

**User**

oka, completemos entonces los .md que pide el challenge. Consultame dudas y cuidado con los diagramas, que sean entendibles, el challenge permite usar Mermaid. Si este chat se esta llenando el contexto fijate para hacer un resumen para otro chat, sino prosigue. Alguna duda?

---

**Grok Build**

No hay dudas que cambien el diseño: las decisiones ya quedaron cerradas en este chat. El contexto alcanza para escribir los archivos acá. El único hueco es el transcript sin editar: lo tenés que exportar vos a `ai/transcripts/`, porque yo no puedo rearmar este chat palabra por palabra. Empiezo por la estructura y los límites de página.

El diseño queda en español, con los cortes que fuimos cerrando. Los diagramas van en Mermaid y cortos, para que se lean en una pantalla.

`docs/assumptions.md` se pasa de una página. Lo acorto y corrijo una etiqueta del diagrama de colocación que se leía mal.

Quedaron escritos los archivos del challenge. No hizo falta partir el chat: el diseño ya estaba cerrado y entraba en este contexto.

| Archivo | Límite | Qué tiene |
|---|---|---|
| `README.md` | 1 página | Enfoque, cinco decisiones, tres riesgos, qué sigue |
| `docs/assumptions.md` | 1 página | Huecos del brief, la asunción y la pregunta |
| `docs/architecture.md` | 6 páginas | Contexto, contenedores, colocación, liquidación y la corrección |
| `docs/data-and-events.md` | 5 páginas | Tablas, el índice, la conciliación y el sobre con `payload` |
| `docs/operations.md` | 3 páginas | Cuentas, SLOs, ×10, canary y los 15.100 dólares |
| `docs/decisions/` | 1 página cada uno | Ocho registros, del ledger al job de conciliación |
| `specs/` | sin límite | Guardrails y cuatro specs para implementar |
| `ai/notes.md` | 1 página | Dónde la propuesta inicial se corrigió |

Los diagramas son Mermaid y están recortados a un flujo por figura: contexto, contenedores, colocar, liquidar y la corrección de 250 con `held` y deuda.

`ai/transcripts/` no tiene el chat. El brief pide el export sin editar, y rearmarlo desde acá lo recortaría. Exportá esta conversación y dejala en esa carpeta. El `LEEME.md` que está ahí solo dice eso.

---

**User**

en el diagrama pones el worker de liquidación fuera de la api, por que´?

---

**Grok Build**

El worker está fuera de la API porque es otro proceso, no otro sistema. Los dos salen de la misma imagen y llaman al mismo módulo `account`. El diagrama separa procesos, que es lo que se puede escalar y reiniciar por separado.

El webhook no puede liquidar. Cuando llega la foto, la API inserta `market_results` y el job, y responde 200. Liquidar 500.000 apuestas adentro de ese request deja la conexión abierta todo el minuto, y el proveedor, que entrega al menos una vez, la vuelve a mandar. El reloj de 60 segundos arranca en ese insert. El trabajo largo lo sigue el worker, con cursor, y si se muere retoma la página.

Tampoco conviene que corra en las mismas tasks que colocan. Esas tasks tienen el p99 de 400 ms y se escalan con las 12.000 apuestas por segundo. El worker se escala con las 7.900 liquidaciones. Si viven en el mismo proceso, una liquidación grande les saca CPU y conexiones del pool justo cuando entra una ráfaga.

---

**User**

pero podes rodearlo al menos con lineas punteadas, porque sería un mismo servicio

---

**Grok Build**

El worker queda dentro del mismo servicio que la API. El recuadro punteado marca esa imagen: adentro son procesos distintos, no otro sistema.

El recuadro punteado de `docs/architecture.md` agrupa la API, el worker de liquidación, el publicador, el adaptador de cuotas y la caché en memoria. Es un solo servicio. Adentro siguen siendo procesos distintos: el worker no atiende el request, y se puede escalar sin escalar la API. Aurora, Redis, SNS y las colas quedan afuera porque no son ese servicio.

---

**User**

subi esto al repo remoto

---

**Grok Build**

Voy a ver el estado del repo y el remoto, y después subo estos archivos.

No pude subirlo. El `.git` está en Documentos y esta terminal no tiene permiso para leerlo: `git status` falla antes de ver la rama o el remoto, así que no hay commit ni push.

En tu terminal, que sí entra a esa carpeta:

```bash
cd /Users/familiazequin/Documents/Repos/draftea-challenge
git status
git add README.md docs specs ai
git commit -m "$(cat <<'EOF'
Documenta el diseño de wallet y liquidación.

Deja por escrito las decisiones de dinero, escala y operación para poder defenderlas sin depender del chat.
EOF
)"
git push -u origin HEAD
```

Si `origin` no existe, el `push` va a decirlo. Pasame la URL del remoto y lo dejo configurado en cuanto esta terminal pueda leer el repo.

