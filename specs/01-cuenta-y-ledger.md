# Spec: cuenta y ledger

Construí el módulo `account` y las tablas `accounts` y `ledger_entries`. Es la feta que prueba el riesgo de concurrencia.

## Tablas

`accounts`: `id`, `user_id`, `currency`, `posted_balance_minor`, `pending_withdrawal_minor`, `amount_due_minor`, `ledger_seq`, `restricted`, `reconciled_seq`, `reconciled_posted`, `reconciled_due`, `reconciled_held`. Única `(user_id, currency)`. Los montos arrancan en cero. `restricted` arranca en falso.

`ledger_entries`: `id`, `account_id`, `seq`, `bucket` (`posted`, `receivable`, `held`), `amount_minor` con signo, `entry_type`, `reference_type`, `reference_id`, `revision` nullable, `idempotency_key`, `created_at`. Única `(account_id, seq)` y `(account_id, idempotency_key)`.

## Comando

`Apply(ctx, accountID, []Entry) (Decision, error)` abre la transacción, toma la fila con `FOR UPDATE` y `lock_timeout` de 200 ms, aplica los asientos en orden, actualiza las tres columnas y `ledger_seq`, inserta el outbox si el caller pasó eventos, y hace commit.

Disponible antes de aplicar: cero si `amount_due_minor > 0` o `restricted` es verdadero. Si no, posted − pending.

Si el resultado deja posted o deuda negativos, o pending mayor que posted, o deuda mayor que cero con saldo libre, hace rollback y devuelve error de invariante.

## Criterios de aceptación

- Dos goroutines aplican débitos de 500 sobre una cuenta con 900. Una commitea. La otra recibe fondos insuficientes. El ledger tiene un solo débito. El posted queda en 400.
- Repetir la misma `idempotency_key` no inserta otro asiento y devuelve la decisión original.
- Un débito de 250 con posted 200 y held 200 produce, en una transacción, `held -200`, `posted -200` y `receivable +50`. Al final posted es 0, held es 0 y la deuda es 50.
- Si no se toma el lock en 200 ms, no hay filas nuevas.
- `SUM` por bucket desde el primer seq coincide con las tres columnas.

## Fuera de esta spec

HTTP, cuotas, mercados y SNS real. El outbox puede ser una tabla que nadie publica todavía.
