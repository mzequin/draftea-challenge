# Spec: liquidar un mercado

## Entrada

Un webhook persiste `market_results (market_id, revision, outcome, winning_selection_id)`. La misma revisión no hace nada. Una revisión menor a la máxima ya guardada no crea job. Una mayor crea `settlement_jobs` y responde 200 sin liquidar en el request. `revision_persisted_at` es el commit de esa fila. El reloj sale de ahí.

## Worker

Leer páginas de 500 con el índice de apuestas `accepted`, `id > cursor`, sin `FOR UPDATE`.

Clasificar contra la foto. Si la apuesta sigue `accepted` y el delta de dinero es cero, es pérdida. El resto es por `account_id`.

Pérdidas, una transacción, sin leer ni actualizar `accounts`:

```sql
UPDATE bets
SET status = 'lost', applied_revision = $revision
WHERE id = ANY($ids)
  AND status = 'accepted'
  AND (applied_revision IS NULL OR applied_revision < $revision)
RETURNING id;
```

Insertar `bet_settlements` y outbox `BetSettled` solo con esos ids. `ledger_seq` del evento va null. `net_amount_minor` es 0.

Por cada usuario con delta distinto de cero: lock de la cuenta, aplicar el delta con la spec de la cuenta, insertar `bet_settlements`, actualizar la apuesta, outbox. Commit. Soltar la fila antes del usuario siguiente.

Ganar acredita stake × cuota, half up al centavo, primero contra la deuda. Anular acredita el stake, también primero contra la deuda. El delta de una corrección es el neto nuevo menos el neto ya aplicado. Neto de pérdida: 0. De ganancia: stake × cuota. De anulación: el stake.

Cuando la página terminó, avanzar el cursor al último `id`. Si el proceso muere antes, la página se repite.

## Criterios de aceptación

- 1.000 apuestas, todas perdedoras: `accounts` no recibe updates. Quedan `lost`. Un segundo pase no duplica outbox.
- Una ganadora de stake 100 y cuota 2,50 acredita 250. Si había deuda 250, la deuda queda en 0 y posted no sube.
- Corrección de ganada a perdida con posted 200 y held 200 por 250 de clawback: held 0, posted 0, deuda 50, y el retiro `pending` quedó cancelado o reducido. Un `submitted` no cambia.
- Matar el worker a la mitad deja el cursor atrás. Al reiniciar no hay doble crédito.
- Una revisión vieja que llega después no pisa `applied_revision`.

## Paralelismo

El número de transacciones de dinero en vuelo es configuración. No hardcodear 40. El default de desarrollo puede ser 4.
