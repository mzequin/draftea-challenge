# Spec: retiros, publicación y conciliación

## Retiro

Pedirlo toma el lock. Si hay deuda, está `restricted` o el disponible no alcanza, se guarda el rechazo. Si no: `held` positivo, fila `withdrawals` en `pending`, outbox `WithdrawalRequested`.

El publicador, al entregar ese evento, pasa el retiro a `submitted`. A partir de ahí una corrección no lo suelta.

Webhook de éxito, misma transacción: `held` negativo y `posted` negativo por el monto pagado. Estado `completed`. Evento `WithdrawalCompleted`. Un éxito repetido no debita de nuevo.

Webhook de fallo: `held` negativo. Si había deuda, el disponible que aparece la paga. Estado `failed`. No hay un timer que haga esto solo.

## Publicador

Lee el outbox con `FOR UPDATE SKIP LOCKED`, publica a SNS con atributos `event_type`, `schema_version` y `currency`, y marca `published_at`. Si SNS acepta y el proceso muere antes de marcar, el reintento usa el mismo `event_id`.

El cuerpo es el sobre más `payload`. No publicar un segundo evento de saldo genérico.

## Conciliación

En el reader, la query lateral de `docs/data-and-events.md`. Mismo snapshot para la fila y los asientos. Las cuentas que no cierran son candidatas.

En el writer, por cada candidata: `FOR UPDATE`, recalcular. Si cierra, adelantar `reconciled_*` al saldo y al `ledger_seq` actuales. Si no cierra, `restricted = true`, reescribir las tres columnas desde la suma del ledger, adelantar el corte, outbox `AccountRestricted`. No modificar asientos.

## Criterios de aceptación

- Un depósito de 100 con deuda 250 deja la deuda en 150 y posted en 0. El evento dice cuánto fue a cada lado. La misma confirmación de proveedor no acredita dos veces.
- La query no marca una cuenta sana cuyo corte está atrás y cuyos asientos nuevos explican el saldo.
- Una cuenta que el reader ve mal y el writer ya ve bien no queda `restricted`.
- Forzar un posted distinto de la suma, pasar por el writer, y ver la columna reescrita y el asiento original intacto.
