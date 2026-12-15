# Huecos, conflictos y asunciones

El brief se contradice en dos lugares y deja el resto abierto. Cada fila es la asunción con la que se construyó, y la pregunta que habría que hacer antes de darla por cerrada.

| Tema | Qué choca o qué falta | Asunción | Pregunta |
|---|---|---|---|
| Reloj y corrección | 95% en 60 segundos, y el resultado puede venir desordenado o corregido ya pago | Cada revisión es una foto. Se aplica al persistirla. Corregir es otra revisión y el reloj vuelve a correr | ¿Los 60 segundos valen también para la corrección? |
| SLO y cuotas | p99 400 ms y 99,95%, con un precio externo que cambia muchas veces por segundo | Caché de 1 segundo y cuota exacta. Rechazo de negocio es éxito. Caché vieja, timeout, 5xx y `lock_timeout` son caída | ¿El feed suspende el mercado antes del resultado? |
| Un saldo y el disponible | Hay "un saldo", el stake sale del disponible, perder cierra y anular reintegra | Se debita al aceptar. Disponible = posted − held, o cero si hay deuda. Ganar acredita stake × cuota, half up al centavo | ¿Ese crédito y ese redondeo están bien? |
| Lecturas | 20 lecturas por apuesta, y dos apuestas no pueden pasar el saldo | La pantalla lee el reader. Solo el débito usa el writer, con lock | |
| Auditoría y eventos | Cinco años inmutables, y schemas que van a cambiar | S3 es el archivo. SNS lleva `schema_version` | |
| Usuario y mercado | El débito es por usuario y el recorrido es por mercado | Una base. Índice parcial sobre apuestas abiertas | |
| Riesgo | Reacciona después, y el dinero sale al aceptar | No hay ok de riesgo en la colocación | ¿Aceptan esa exposición? |
| Reintento | No hay clave en el brief | `Idempotency-Key` obligatoria. Sin clave se rechaza. No se deduce del monto | ¿El cliente puede mandarla? |
| Volumen | No hay día típico | 12 h a 200/s y 8 días con 3 h a 4.000/s. Unas 605 millones al mes | ¿Cuál es el día típico? |
| Otra moneda, una selección, void, retiro mudo | Segundo país en 12 meses. "Una selección". Hay que reintegrar el void. El proveedor puede no contestar | Cuenta por usuario y moneda, sin cambio. Sin parlays ni cashout. El void viene en la foto. El `held` no vence solo | ¿Quién suelta un retiro a mano? |
