# Lock de fila e idempotencia

## Contexto

Dos apuestas del mismo usuario pueden llegar juntas y superar el saldo. El cliente puede reintentar porque se le venció el timeout. El p99 es 400 ms.

## Opciones

1. `SELECT … FOR UPDATE` en `READ COMMITTED`, y una clave de idempotencia del cliente.
2. Lock optimista con `version`. Si choca, se reintenta la decisión.
3. Reservar el stake en Redis con un decremento atómico y asentar el ledger después.

## Elección

La 1. La cuota se mira antes, en memoria. Adentro de la transacción está la clave y el saldo. La misma clave y el mismo cuerpo devuelven la decisión ya guardada, incluso si fue un rechazo por fondos o por deuda. Otra clave es otra apuesta. Sin clave, se rechaza el pedido. Si el lock no se toma en 200 ms, se responde para reintentar y no se guarda nada.

## Qué se resigna

Un usuario que manda muchas apuestas juntas hace cola sobre su fila. El p99 de los demás no se entera. Guardar el rechazo obliga a usar otra clave si después entra un depósito y el usuario quiere intentar de nuevo.

## Qué la cambiaría

Un test donde el lock de 200 ms se come el presupuesto de 400 ms en el caso normal, no solo cuando la fila está trabada. O un cliente que no puede mandar la clave.
