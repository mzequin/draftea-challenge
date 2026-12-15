# Spec: colocar una apuesta

Sobre la spec de la cuenta. Un endpoint coloca una selección simple.

## Pedido

`Idempotency-Key`, `account_id`, `market_id`, `selection_id`, `stake_minor`, `odds_millis`. Sin clave, 400 y no se escribe nada.

## Antes de la transacción

Leer la caché en memoria. Si tiene más de un segundo, el mercado no está abierto o la cuota no es exactamente `odds_millis`, responder rechazo y no abrir transacción. No guardar la clave.

## Adentro

Lock de la cuenta. Buscar la clave en `idempotency_records` con scope `place_bet`.

- Misma clave y mismo hash del cuerpo: devolver esa decisión. No debitar.
- Misma clave y otro cuerpo: conflicto. No escribir.
- `restricted`, deuda o disponible menor que el stake: guardar el rechazo y commit.
- Si no: asiento `posted` negativo por el stake, insertar `bets` en `accepted`, la clave aceptada y el outbox `BetAccepted`. Commit.

El stake sale del contabilizado en ese momento. No es un hold.

## Criterios de aceptación

- Saldo 1.000, apuesta 100 a cuota 2.500 milésimas. Posted queda en 900. Hay un asiento y una apuesta.
- Dos pedidos simultáneos de 500 con claves distintas y saldo 900. Una aceptada, una rechazada por fondos. Un solo débito.
- Reintento de la aceptada con la misma clave después de cerrar la conexión: la misma apuesta, posted no vuelve a bajar.
- Cuota de la caché distinta: rechazo, cero filas, y un reintento con la cuota ya coincidente puede aceptar.
- Con `amount_due_minor > 0`, rechazo aunque posted alcance.

## Evento

Sobre común más `payload` con bet, mercado, selección, stake, cuota y los tres saldos de después. Atributo `event_type=BetAccepted`.
