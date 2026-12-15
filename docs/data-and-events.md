# Datos y eventos

## Stores

Aurora PostgreSQL es la única base de negocio. El writer atiende comandos. El reader atiende la consulta de saldo y el archivado. Redis reparte la última cuota a las tasks. S3 con Object Lock guarda cinco años de ledger y de liquidaciones, partido por cuenta. SNS reparte eventos. Las colas SQS son de cada equipo.

La fila de `accounts` es un cache. La fuente de verdad es `ledger_entries`. Si no coinciden, manda la suma del ledger.

## Tablas

Todo vive en la misma base. `bets.account_id` referencia `accounts.id`.

| Tabla | Para qué | Clave que evita el doble pago |
|---|---|---|
| `accounts` | Cache: posted, held, deuda, seq, corte de conciliación | única `(user_id, currency)` |
| `ledger_entries` | Asientos `posted`, `receivable`, `held` | única `(account_id, seq)` y `(account_id, idempotency_key)` |
| `bets` | Apuesta y su estado | única `(account_id, idempotency_key)` |
| `bet_settlements` | Una fila por revisión aplicada | única `(bet_id, revision)` |
| `idempotency_records` | La decisión, también si fue un rechazo | única `(account_id, scope, idempotency_key)` |
| `deposit_receipts` | Confirmación del proveedor | única `(provider, provider_payment_id)` |
| `withdrawals` | `pending`, `submitted`, `completed`, `failed` | única `(account_id, idempotency_key)` |
| `outbox_events` | Lo que todavía no se publicó | el `id` es el `event_id` |
| `market_results` | Foto por revisión | primaria `(market_id, revision)` |
| `settlement_jobs` | Cursor de la página | primaria `(market_id, revision)` |

No hay índice copiado por mercado. La liquidación usa:

```sql
CREATE INDEX bets_open_by_market
  ON bets (market_id, id)
  WHERE status = 'accepted';
```

Montos en centavos. La cuota va en milésimas: 2,50 es `2500`. El pago es stake × cuota, half up al centavo. Ids de mercado, selección y pago son los del proveedor (`text`). Los nuestros son `uuid`.

`disponible = 0` si `amount_due_minor > 0`. Si no, `posted_balance_minor - pending_withdrawal_minor`. Al commit se cumple: posted y deuda no negativos, retenido no mayor que posted, y sin saldo libre mientras haya deuda.

Un retiro pedido anota `held` positivo. Confirmado: `held` negativo y débito a `posted`. Fallido: `held` negativo y, si había deuda, esa plata la paga en la misma transacción. Una corrección que suelta un `pending` anota el `held` negativo y, además, el débito a `posted` o la deuda. El `held` solo no cobra.

## Acceso

| Operación | Dónde | Cómo |
|---|---|---|
| Consulta de saldo | Reader | Por `account_id`. Puede ir atrasada |
| Colocar, depositar, retirar, corregir | Writer | `SELECT … FOR UPDATE` de esa cuenta, después los inserts |
| Pérdidas de una página | Writer | `UPDATE bets … WHERE id = ANY` sin tocar `accounts` |
| Liquidar un mercado | Writer | Índice parcial, `id > cursor`, páginas de 500 |
| Conciliar | Reader, y el writer solo si no cierra | Suma desde `reconciled_seq` |

En la colocación no se hace `SUM` del ledger. La transacción suma el asiento nuevo al cache.

## Consistencia

`READ COMMITTED` más el lock de la fila. No hace falta `SERIALIZABLE`: el invariante es una cuenta. El reader es eventual. Dos escrituras del mismo usuario se ordenan. Dos usuarios no.

La conciliación guarda `reconciled_seq`, `reconciled_posted`, `reconciled_due` y `reconciled_held`. Compara el saldo completo contra ese corte más los asientos nuevos. `max(seq)` solo busca huecos: la cantidad de asientos nuevos tiene que ser `max(seq) - reconciled_seq`.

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

El reader solo marca candidatas, leyendo fila y asientos del mismo snapshot. En el writer, con `FOR UPDATE`, se recalcula. Si cierra, se adelanta el corte. Si no, se frena la cuenta y se reescriben las columnas desde el ledger. Los asientos no se editan.

Reconstruir un usuario es releer sus asientos en orden de `seq`. No se rejuegan las apuestas. El archivo en S3 está partido por cuenta para poder hacer esa suma sin recorrer a los demás.

## Eventos

Se publican después del commit, desde el outbox, a un topic SNS estándar. Cada equipo filtra con una política sobre el atributo `event_type`. También van `schema_version` y `currency`. El cuerpo repite el sobre y mete el hecho en `payload`.

La entrega es al menos una vez. El `event_id` es el id del outbox: un reintento manda el mismo id. No hay orden en SNS ni en SQS. El orden por cuenta es `ledger_seq`, y solo en los eventos que escribieron asiento. Una pérdida lleva `ledger_seq` en null. Un hueco en la secuencia es un evento de dinero que falta.

SQS retiene 14 días lo que nadie consume. La cola y su dead-letter queue son del equipo. SNS no se rebobina. El dinero histórico sale del ledger en S3. El desenlace, incluida la pérdida, de `bet_settlements` archivado.

| Evento | `ledger_seq` | Quién |
|---|---|---|
| `DepositConfirmed` | Sí | Bonos, analytics |
| `BetAccepted` | Sí | Riesgo, notificaciones, analytics |
| `BetRejected` | No. Solo fondos, deuda o cuenta frenada | Riesgo, analytics |
| `BetSettled` | Solo si movió plata | Bonos, notificaciones, analytics |
| `BetCorrected` | Sí | Bonos, notificaciones, analytics |
| `WithdrawalRequested` | Sí | Pagos, notificaciones |
| `WithdrawalAdjusted` | Sí. Soltó un `pending`. No cobra | Pagos, notificaciones |
| `WithdrawalCompleted` | Sí | Pagos, notificaciones, analytics |
| `WithdrawalFailed` | Sí | Pagos, notificaciones |
| `AccountRestricted` | No | Riesgo, notificaciones |

Una cuota vencida no emite evento: no hubo transacción. Los reportes regulatorios leen S3. Pueden suscribirse si quieren tiempo real.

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

Una pérdida cambia el `payload`: trae `revision`, `outcome`, `net_amount_minor` y no trae saldos. Una corrección trae el delta de `posted`, `held` y `receivable`, la revisión anterior y los saldos de después.

Un campo nuevo entra en `payload` y sube `schema_version`. Se publica una sola vez. Quien no conoce el campo lo ignora. No se cambia el significado de uno existente. Si el hecho pasa a ser otro, es un `event_type` nuevo: se emiten los dos hasta que nadie filtre por el viejo, cada uno con su `event_id`.
