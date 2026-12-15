# La cuota no se consulta al aceptar

## Contexto

El servicio de cuotas es la fuente de verdad y el precio cambia muchas veces por segundo. Colocar tiene p99 de 400 ms y 99,95% durante el partido. Ese servicio no lo operamos nosotros.

## Opciones

1. Llamarlo en el camino de la apuesta y aceptar solo si responde a tiempo.
2. Caché local, con tope de un segundo, y aceptar solo si la cuota es exactamente la que mandó el cliente.
3. Honrar una cuota mejor que la pedida y guardar la de la caché.

## Elección

La 2. Un adaptador mantiene la única conexión externa y publica en Redis. Cada task lee su memoria. Si la caché tiene más de un segundo, el mercado está cerrado o la cuota no coincide, se rechaza sin abrir transacción. Ese rechazo cuenta como éxito del SLO. La task con caché vencida sale del balanceador, y eso sí cuenta como caída.

La apuesta que entra en el instante en que el cierre todavía no llegó queda aceptada y se liquida.

## Qué se resigna

Hasta un segundo de precio viejo. Una mejora de cuota para el usuario se rechaza. Dependemos de que el feed traiga también el estado del mercado.

## Qué la cambiaría

Un feed que no suspende antes del resultado, si el negocio no acepta la apuesta que se cuela. O un requisito de honrar la mejora y mostrarla en el ticket.
