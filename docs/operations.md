# Operación

## Capacidad

| | Hoy | ×10 |
|---|---:|---:|
| Colocación, ráfaga de 60 s | 12.000/s | 120.000/s |
| Colocación sostenida | 4.000/s | 40.000/s |
| Lecturas de saldo | 240.000/s | 2.400.000/s |
| Concurrentes | 400.000 | 4.000.000 |
| 95% de un mercado de 500.000 | 7.900/s | 7.900/s |

El mercado de 500.000 no se multiplica con el pico. Si ese partido también tuviera diez veces más apuestas, la liquidación pasa a unos 79.000 commits por segundo sobre los mismos writers.

El 95% de 500.000 es 475.000 apuestas en 60 segundos, unas 7.900 por segundo. Encontrarlas por el índice es cuestión de segundos. El tiempo está en las escrituras. Las pérdidas van en lotes de 500 y no toman la fila del saldo. Las que mueven plata son una transacción por usuario. El pool es `techo(7.900 × demora_medida_en_segundos)`, la menor cantidad que sostiene esa tasa. El supuesto, hasta medir, es 5 ms y unas 40 en paralelo. El test corre la transacción real, con colocaciones al mismo tiempo. Se deja de sumar workers cuando la tasa no sube o el p99 de colocar se acerca a 400 ms.

## SLOs

El p99 de colocar se mide en el servidor, desde que entra el pedido hasta que sale la respuesta. Todas las tasks publican al mismo histograma, sin dimensión de task. La ventana es de 5 minutos. No se promedia el p99 de cada task.

Cuenta como éxito una aceptación y un rechazo de negocio: fondos insuficientes, mercado suspendido, cuota distinta. Cuenta como caída un timeout, un 5xx y el `lock_timeout`.

El 99,95% es esa misma razón sobre las colocaciones del mes. El 0,05% de un mes de reloj son unos 22 minutos. Con el supuesto de volumen de abajo, el mes tiene unas 605 millones de colocaciones y el presupuesto es de unas 300.000 fallas. A 12.000 por segundo, una caída total gasta ese presupuesto en unos 25 segundos.

El reloj de liquidación arranca cuando se persiste la revisión, no cuando el proveedor la mandó. Se mide `settled_at − revision_persisted_at`. El 95% tiene que quedar bajo 60 segundos y todas bajo 5 minutos.

## Qué se rompe primero

A diez veces el pico se rompe el writer. 120.000 transacciones de colocación por segundo no entran en un nodo, y en ese minuto se va el 99,95%. La respuesta es partir por `user_id` cuando el test lo muestre: la misma forma de tablas, foreign keys adentro del nodo, liquidación con el índice local de cada nodo. La cantidad es `techo(120.000 / commits_medidos_por_writer)`, dejando lugar para liquidar.

Después se quedan cortos los readers, a 2,4 millones de lecturas por segundo. Se suman readers. La consulta no pasa al writer. La API escala de a tasks para los 4 millones de conexiones. SNS aguanta la ráfaga de un minuto. El feed de cuotas crece con los partidos, no con los pedidos.

No se pone el saldo en Redis ni se encola la colocación.

## Rollout

Blue/green de ECS con CodeDeploy, en canary. Entra un target group nuevo, pasa el 10%, se espera una ventana de 5 minutos y se miran el p99 y la razón de caídas. Si entran, 50% y después 100%. Si no, el peso vuelve al target group anterior en segundos. La imagen anterior queda en ECR 24 horas para un rollback posterior, que es redesplegar esa task definition. No se dejan las dos flotas prendidas 24 horas. Primero la API, después los workers, sobre la misma imagen.

## Costo

Precios de lista, on-demand, us-east-1, diciembre de 2026. El sistema iría en México Central. Allá Redis está unos puntos arriba. El día típico no está en el brief. El supuesto es 12 horas a 200 apuestas por segundo, y 8 días al mes con 3 horas a 4.000. Unas 605 millones de apuestas al mes.

| Pieza | USD/mes |
|---|---:|
| Aurora writer `db.r6g.4xlarge` | 1.515 |
| Aurora reader, igual | 1.515 |
| Storage caliente, 1 TB | 100 |
| I/O Standard, 15 por apuesta | 1.815 |
| Fargate, unas 10.500 task-horas | 520 |
| Redis, dos `cache.r6g.large` | 300 |
| ALB | 150 |
| WAF sobre colocaciones y lecturas | 7.630 |
| SNS, dos eventos por apuesta | 650 |
| S3, archivo del año 1 | 80 |
| Salida, NAT, CloudWatch, KMS, DNS, ECR | 850 |
| **Total** | **unos 15.100** |

La instancia se paga todo el mes porque la define el pico. Fargate se escala con el tráfico. WAF es la mitad, por las 20 lecturas por apuesta. Si el ACL cubre solo los comandos y los webhooks, esa línea baja a unos 400 dólares y el total queda cerca de 8.000. I/O-Optimized ahorra unos 800 dólares con estos 15 I/O, y más si el test muestra más I/O. Un año de reserva en Aurora baja esa línea cerca de un 40%. Las colas SQS las pagan los equipos que las consumen.

## Fallas

| Falla | Qué pasa |
|---|---|
| Dos apuestas que juntas superan el saldo | Se serializan. La segunda recibe fondos insuficientes |
| Timeout del cliente | La misma clave devuelve la misma decisión |
| `lock_timeout` de 200 ms | Error para reintentar. No se guarda clave |
| Worker muerto a mitad de página | Se retoma el cursor. Lo ya aplicado es un no-op |
| Misma revisión dos veces | No hace nada |
| Revisión vieja | Se guarda y no abre job |
| Corrección con plata ya retirada | Deuda. Un `submitted` no se suelta |
| Caché de cuotas vencida | La task sale del balanceador y cuenta contra el 99,95% |
| Reader atrasado en la conciliación | No frena. El writer recalcula bajo lock |
| Proveedor de retiros mudo | El `held` queda. Lo suelta una respuesta o una persona |
