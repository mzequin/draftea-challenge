# Conciliar en el reader, corregir en el writer

## Contexto

La fila de la cuenta puede no cerrar con la suma del ledger. El reader va atrasado. Frenar una cuenta sana, o reescribir el diario, es peor que el desvío.

## Opciones

1. En cada colocación, hacer `SUM` del ledger y comparar.
2. Un job en el reader que frena la cuenta apenas la query no cierra.
3. El reader marca candidatas. El writer recalcula con `FOR UPDATE` y solo entonces frena y reescribe columnas.

## Elección

La 3. El corte guardado es `reconciled_seq` más los tres saldos ya verificados. La query suma solo lo nuevo y lo compara contra corte + delta. Va en un `LATERAL` porque el corte es de la fila de afuera. `max(seq)` mira huecos, no montos.

Si bajo el lock la cuenta cierra, se adelanta el corte y sigue operando. Si no cierra, se frena y las columnas se reescriben desde el ledger. Los asientos no se tocan.

## Qué se resigna

Entre el bug y el job, la fila puede estar mal. La colocación sigue usando el cache. El desfase lo acota la frecuencia del job, no el camino caliente.

## Qué la cambiaría

Un desvío que haya que detectar antes del siguiente débito. Ahí el chequeo barato entra en la transacción: el cache nuevo tiene que ser el cache viejo más el asiento, y se rechaza si no.
