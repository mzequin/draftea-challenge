# Guardrails para implementar

Estas reglas no se negocian en un prompt de implementación. Si una tarea las contradice, se para y se pregunta.

- El único paquete que hace `UPDATE` de `accounts` o `INSERT` de `ledger_entries` es `account`.
- Toda escritura de dinero abre una transacción en el writer, toma `SELECT … FOR UPDATE` de esa cuenta, y hace `COMMIT` o `ROLLBACK` antes de cualquier llamada de red.
- El orden de locks es la cuenta primero. Nunca la apuesta y después la cuenta.
- `posted_balance_minor` y `amount_due_minor` no bajan de cero. `pending_withdrawal_minor` no supera a posted. Si hay deuda, el disponible es cero.
- Un `held` negativo solo suelta un retiro `pending`. En la misma transacción tiene que entrar el débito a `posted` o el alta de deuda. No se toca un retiro `submitted`.
- No se edita ni se borra un asiento. Una corrección agrega asientos.
- La clave de idempotencia del cliente se guarda también cuando el rechazo es por fondos, deuda o cuenta frenada. No se guarda si el rechazo es de cuota o si el lock no se tomó a tiempo.
- El outbox se inserta en la misma transacción que el hecho. El `event_id` es el id de esa fila. Publicar no crea otro id.
- Las lecturas de saldo van al reader. No toman lock.
- No se agrega Redis como saldo, ni una cola delante de colocar, ni una segunda base por mercado.
- Tests de dinero corren contra Postgres. No se mockea el ledger.
