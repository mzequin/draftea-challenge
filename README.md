# Wallet y liquidación

Una sola base es la fuente de verdad del dinero. Cada movimiento es un asiento inmutable. La fila de la cuenta es un cache que se actualiza en la misma transacción. Colocar una apuesta debita el stake ahí mismo. Liquidar un mercado recorre las apuestas por un índice, cierra las pérdidas sin tocar el saldo y mueve plata de a un usuario.

## Cinco decisiones

1. **El ledger manda.** `posted`, `held` y `receivable` se reconstruyen sumando asientos. El disponible sale de esas tres cifras. El saldo no queda negativo: lo que no se puede cobrar queda como deuda.
2. **Una sola Aurora.** La apuesta vive junto al saldo, con foreign key. El mercado se recorre con un índice parcial sobre `bets`. No hay una segunda base.
3. **Lock de la fila e idempotencia.** Dos apuestas del mismo usuario se serializan. La misma clave de cliente devuelve la misma decisión y no debita dos veces.
4. **SNS, no un log ordenado.** La entrega es al menos una vez. El orden por cuenta es `ledger_seq` dentro del evento. El archivo de cinco años es S3, no el bus.
5. **Un binario, varios procesos.** La regla del saldo está en un solo módulo. Se parte por `user_id` solo cuando un stress test muestre que un writer no cumple el p99.

## Tres riesgos

1. **El writer no está medido.** 4.000 colocaciones sostenidas, una ráfaga de 12.000 y 7.900 liquidaciones por segundo comparten el mismo nodo. Si el commit es más lento que el supuesto, se caen el p99 y los 60 segundos juntos.
2. **La corrección llega tarde.** Si el usuario ya retiró, la deuda queda y un retiro `submitted` no se puede soltar. Hay plata afuera que el sistema no recupera solo.
3. **La cuota es un feed.** Si la caché pasa de un segundo, las tasks salen del balanceador. En la ráfaga, unos 25 segundos de caída total gastan el 99,95% del mes.

## Después

Correr el stress test con la transacción real y fijar el pool de liquidación y el tamaño de Aurora. Con ese número, decidir I/O-Optimized y si el WAF cubre también las lecturas de saldo. El shard por `user_id` queda dibujado y no se construye hasta que el test lo pida.
