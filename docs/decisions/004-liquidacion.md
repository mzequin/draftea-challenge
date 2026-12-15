# Liquidar por página, no por un commit grande

## Contexto

Un mercado popular tiene 500.000 apuestas. El 95% tiene que liquidarse en 60 segundos de persistida la revisión, y todas en 5 minutos. El proceso puede morir a la mitad. El mismo writer sirve para colocar, con p99 de 400 ms.

## Opciones

1. Una transacción por página de 500 usuarios.
2. Una transacción por apuesta, todas iguales.
3. Página de lectura de 500. Las pérdidas, en un lote, sin tocar la cuenta. El dinero, una transacción por usuario.

## Elección

La 3. El cursor avanza cuando la página terminó. Si el worker muere, la página se repite. `(bet_id, revision)` y el `UPDATE` condicionado hacen el reintento inocuo. El paralelismo del dinero es configuración: `techo(7.900 × demora medida)`.

## Qué se resigna

Una pérdida no tiene `ledger_seq`, así que su evento no entra en el orden de la cuenta. Hay dos caminos de código. El 95% en el peor caso —todas mueven plata— depende de una demora que todavía no medimos.

## Qué la cambiaría

Un test donde el lote de pérdidas retiene locks que golpean el p99, o donde 40 transacciones cortas no llegan a 7.900 por segundo sin pasar los 400 ms de colocar.
