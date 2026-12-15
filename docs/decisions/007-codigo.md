# Un binario y un solo escritor del saldo

## Contexto

Lo operan seis personas, con guardia. La colocación y la liquidación tienen que compartir la regla del débito, del `held` y de la deuda. El p99 y el doble cobro se juegan en una transacción de Postgres.

## Opciones

1. Microservicios de wallet, apuestas y liquidación.
2. Clean Architecture y DDD con carpetas `domain`, `application` e `infrastructure`.
3. Un repo, una imagen, varios procesos. Un módulo `account` es el único que actualiza la fila y agrega asientos.

## Elección

La 3, en Go, porque la transacción se lee en una función. Los procesos son `api`, `settlement`, `outbox`, `odds`, `archive` y `reconcile`. Las reglas sin base son funciones puras. El lock se testea contra Postgres.

Del DDD se conserva el límite: el agregado es la cuenta y los eventos son el outbox. No se arma el mapa de capas. Un `Repository.Save` escondería el lock y el orden de los inserts en un adapter.

## Qué se resigna

Escalar la API escala también el binario, no un servicio chico. Quien espera un hexágono por feature no lo va a encontrar.

## Qué la cambiaría

Un segundo equipo dueño de la liquidación, con otro ciclo de deploy. Ahí el corte de procesos ya no alcanza y hay que partir el repo, no la transacción.
