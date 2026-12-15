# El ledger es la fuente de verdad

## Contexto

Cada cambio de saldo tiene que explicarse a un regulador, en orden, durante cinco años. El disponible no es un solo número: hay plata contabilizada, retiros retenidos y deuda por correcciones.

## Opciones

1. Una columna de saldo, y se actualiza en el lugar.
2. Event sourcing de todo el sistema. El saldo es siempre un fold.
3. Diario append-only de dinero, y una fila de cuenta que se actualiza en la misma transacción.

## Elección

La 3. Tres buckets: `posted`, `held` y `receivable`. El disponible es posted − held, o cero si hay deuda. El stake se debita al aceptar. Una pérdida no escribe asiento. Una corrección no deja el saldo negativo: lo que no se puede cobrar queda en `receivable`.

Sin `held`, el disponible baja cuando se pide un retiro y en el diario no hay nada. Un `held` negativo solo suelta el retiro. En la misma transacción entra el débito a `posted` o, si no alcanza, la deuda.

## Qué se resigna

La fila puede desviarse del diario si hay un bug. Hace falta conciliación. Guardar el `held` duplica el estado que ya tiene la tabla de retiros.

## Qué la cambiaría

Que el regulador exija que una pérdida también sea un asiento, aunque el monto sea cero. O que la deuda tenga que vivir en otro sistema de cobranza y no en esta cuenta.
