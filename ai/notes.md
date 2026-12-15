# Notas de la colaboración

El diseño de partida traía una segunda base, con las apuestas de un mercado copiadas en un índice sin foreign key, y Kinesis para ordenar eventos. Las dos salieron. Una sola Aurora alcanza para recorrer 500.000 filas, y el orden por cuenta ya va en `ledger_seq`. SNS estándar es más simple de operar para seis personas. FIFO se dejó afuera porque el cupo cae justo en la ráfaga.

También arranqué con un commit de 500 usuarios y con saldo negativo. El commit grande retiene la fila y se come el p99 de colocar, que es de la apuesta, no de ver la liquidación. El saldo negativo se reemplazó por deuda en `receivable`, con el contabilizado en cero. Un `held` negativo no cobra la corrección: solo suelta el retiro, y en la misma transacción tiene que debitarse `posted` o anotarse la deuda.

La query de conciliación comparaba la suma de los seq nuevos contra el saldo completo, y usaba `reconciled_seq` en un join donde la cuenta no existía. Quedó en un `LATERAL`, contra el corte guardado más el delta. `max(seq)` solo mira huecos. Frenar se hace en el writer, bajo `FOR UPDATE`, porque el reader va atrasado.

El 5 ms y las 40 transacciones en paralelo no son una medición. Quedan como supuesto hasta un stress test con la transacción real. El costo de unos 15.100 dólares al mes usa precios de lista de us-east-1 de diciembre de 2026 y un día típico que el brief no da: 12 horas a 200 apuestas por segundo y 8 días con 3 horas a 4.000. WAF es la mitad si se inspeccionan las lecturas.

No verifiqué el commit de Aurora ni el techo de un writer. Lo que sí cierra en papel es la aritmética del plazo: 475.000 apuestas en 60 segundos son 7.900 por segundo, y a diez veces el pico la colocación son 120.000 por segundo sobre un solo nodo.
