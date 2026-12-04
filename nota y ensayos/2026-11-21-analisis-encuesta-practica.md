# Análisis de encuesta (práctica): incapacidad en independientes

- **Fuente:** `synthetic (práctica)`. Datos generados por un simulador para practicar el análisis. No es evidencia real y no debe anotarse en las creencias del overview ni mezclarse con `product/insights/`.
- **Oportunidad:** independientes-sin-ingreso-incapacidad (product/opportunities/2026-11-10-1611-independientes-sin-ingreso-incapacidad.md)
- **Diseño de la encuesta:** product/surveys/2026-11-21-0735-incapacidad-independientes.md
- **Resultados:** respuestas_encuesta_v2.csv (misma carpeta)
- **Fecha del análisis:** 2026-11-21
- **n:** 40 ingresos = 27 completas, 3 parciales, 10 descalificadas. Elegibles: 30.

## Denominador y límites

- 10 de 40 (25%) quedaron fuera por el filtro: 4 con contrato de trabajo, 2 sin ingresos, 2 con menos de la mitad del ingreso por cuenta propia, 1 menor de 18 y 1 de 65 o más.
- Descalificadas por canal: pago de facturas 6 de 20 (30%), banner 3 de 12 (25%), correo a independientes 1 de 8 (12%). Probable: el correo llega a un público ya filtrado.
- Meta del diseño: 400 respuestas y al menos 30 por segmento. Segmentos obtenidos: negocio propio n = 13, servicio n = 17, incapacidad de 10 días o más n = 10. Todos direccionales.
- No se puede calcular tasa de respuesta por canal: el alcance está como "unknown" en el diseño.

## Objetivo 1: cuántos, por cuánto tiempo y cuánto cayó el ingreso

- 16 de 30 elegibles (53%) tuvieron un episodio en 24 meses. 10 de esos 16 duraron 10 días o más (33% de la muestra).
- De los 10 episodios largos, 8 recibieron menos de la mitad de su ingreso (5 "Nada", 3 "Menos de la mitad"). De los 9 que contestaron Q4, ninguno dijo "Sí, completamente": 5 "No, casi nada" y 4 "Solo una parte".
- Probable: el umbral de 10 días deja fuera a gente que ya sufre. Los 3 con episodios de 5 a 9 días dijeron "Solo una parte"; los 3 de 1 a 4 días dijeron "Sí, completamente". Con n = 3 es una pista.
- Dato a revisar: R26 recibió "Todo" su ingreso (Q3) pero dijo que no alcanzó "casi nada" (Q4). Puede ser un ingreso pequeño o un error de lectura de Q3.

## Objetivo 2: cómo cubrieron la diferencia (creencias 3 y 4)

- De los 9 episodios largos con Q5, 6 usaron familia, deuda o atrasos (R04, R09, R13, R16, R20, R26); 3 usaron solo ahorros o un seguro o incapacidad pagada.
- Frecuencia: familia 5, atrasos 4, ahorros 4, préstamo informal 3, préstamo de banco o app 2, vender o empeñar 2.
- Probable: la cotización separa dos grupos. Los 5 que no cotizan dijeron "casi nada" en Q4; los 4 que cotizan a salud dijeron "una parte". Con n = 10 no concluye.
- La condición de falsificación "lo cubrió con ahorros" no se cumple: 4 de 9 usaron ahorros, casi siempre combinados. La otra condición de la creencia 3 sí se cumple en esta base: ver "Contraste con las creencias".

## Objetivo 3: seguros voluntarios y retención (creencia 2)

- De 28 respuestas a Q7: 13 nunca pagaron uno, 7 lo mantienen, 8 lo cancelaron. De quienes alguna vez pagaron (15), el 53% lo canceló.
- Razones (n = 8): "me parecía caro" 3, "un mes me quedé sin plata" 2, "no me acordaba del cobro" 2, "no lo usé" 2, "no entendía qué cubría" 2, "siniestro sin pago" 1, otro 1.
- Probable: 5 de 8 citan precio, falta de plata o no recordar el cobro; solo 2 citan "no lo usé". Es un seguro análogo, no el producto, así que no mide su retención.

## Cortes por segmento (direccionales)

- Prestadores de servicio: 10 de 17 tuvieron episodio y 8 de 17 (47%) uno de 10 días o más.
- Dueños de negocio: 6 de 13 tuvieron episodio y 2 de 13 (15%) uno de 10 días o más.
- Hipótesis para la ronda real: el problema pesa más en quien vive de su trabajo diario que en quien tiene un negocio con activos.
- Por edad no hay un patrón legible (el tramo de 35 a 44 años es el más grande de la muestra).

## Por canal

- Correo: 7 de 7 cotizan salud y pensión y ninguno declara ingresos bajos.
- Pago de facturas: 10 de 14 no cotizan y 10 de 14 están en los dos rangos de ingreso más bajos.
- Banner: 5 de 9 no cotizan.
- Conclusión: lo que se diga sobre protección por EPS depende del canal. El total mezclado le atribuiría al segmento algo que viene del canal.

## Q9 abierta (n = 10)

- Deuda, intereses o arriendo: 3 (R04, R09, R16). "Pagar los intereses del préstamo, eso me quitó más que la enfermedad misma."
- Pérdida de clientes o contratos: 2 (R09, R27). "Perdí dos contratos grandes porque no pude entregar a tiempo."
- Carga o vergüenza ante la familia: 2 (R20, R26). Trabajar enfermo: 1 (R18). Incertidumbre sobre si podía reclamar: 1 (R13). Sin impacto real: 2 (R07, R24).

## Preguntas para entrevistas ("por qué")

- Por qué el contrato o cliente perdido pesó más que el dinero de esos días.
- Qué hace que los cotizantes sigan diciendo "solo una parte": qué cubre y qué no la incapacidad de la EPS, y si sabían cómo reclamarla.
- Por qué los cancelados citan precio o no recordar el cobro y no "no lo usé".

## Grupo de reclutamiento (12 aceptaron R1 y R2)

- **Grupo A, contradicen la creencia 3 (primero):** R27 (ahorros solamente; también Grupo B), R06 (más de la mitad, ahorros y seguro), R22 (ahorros y seguro).
- **Grupo A, confirman:** R04, R09, R13, R20.
- **Grupo B, cancelaron por una razón distinta a "no lo usé":** R04, R23 (caro), R25 (siniestro sin pago), R27 (cambio de plan).
- **No cumplen el criterio del Grupo A (episodio de 1 a 4 días):** R07, R15, R24. R15 canceló solo por "no lo usé": último para el Grupo B.
- **No candidato:** R05 (R1 = No).
- Los celulares del archivo son ficticios.

## Contraste con las creencias (overview.md y oportunidad)

Ejercicio de práctica: con datos sintéticos no se anota nada en el overview.

- **Creencia 3 [opportunity] [value]. Cae por su primera condición en esta base.** La creencia dice que cae "si la mayoría no tuvo un episodio así en 24 meses o lo cubrió con ahorros". 20 de 30 elegibles (67%) no tuvieron un episodio de 10 días o más, así que la mayoría no lo tuvo. La parte de gravedad se sostiene entre quienes sí lo tuvieron (n = 10): ninguno de los 9 con Q4 dijo que alcanzó completamente, 8 de 10 recibieron menos de la mitad de su ingreso y 6 de 9 cubrieron con familia, deuda o atrasos. Con datos reales, esto se leería como `weakened` y no `contradicted`, porque n = 10 y los canales sobrerrepresentan a los activos en la app. Cuidado: el 33% no se lee solo. El documento de la oportunidad no define qué frecuencia basta para sostener el lanzamiento, y la agenda de investigación lo deja pendiente.
- **Creencia 4 [product] [value].** La parte de "se apoya en familia, préstamos o atrasos" se sostiene (6 de 9). "Los independientes casi no cotizan": 15 de 28 no cotizan (54%) y 10 de 28 cotizan salud. Solo 2 de 9 recibieron un seguro o incapacidad. La parte "preferiría un seguro a esas salidas" no se puede medir con esta encuesta (no pregunta disposición a pagar), así que queda sin evidencia.
- **Creencia 2 [product] [viability].** La encuesta mide cancelación de seguros análogos, no del producto: 8 de 15 que alguna vez pagaron uno lo cancelaron; 5 de 8 citan precio, falta de plata o no recordar el cobro, y 2 de 8 "no lo usé". Se parece al caso de la guía de entrevistas (dejar de pagar sin recordar el cobro), y no mide el tiempo hasta cancelar.
- **Creencia 1 (pago real).** No se puede evaluar con una encuesta: se mide con conversión interna.
- **Creencia 5 (un producto para ambos).** Fuera de alcance: el filtro excluye a los empleados.
- **Creencia 6 (autogestión).** Solo hay una señal indirecta: 2 de 8 que cancelaron dicen que no entendían qué cubría. La compra embebida se prueba con las entrevistas y el prototipo.

## Pendiente antes de la corrida real

- Definir el umbral que haría posponer o cambiar el lanzamiento (la oportunidad lo marca como pendiente). Sin él, un 33% de incidencia o cualquier cifra real se interpreta después de verla.
- En la oportunidad, la restricción de "salida a finales de enero de 2027" aparece dos veces (líneas 38 y 39).

## No se hizo, a propósito

- No se anotó ninguna creencia del overview: los datos son sintéticos y la muestra es pequeña.
- No se guardó en `product/insights/`. Con datos reales: repetir con el export de la herramienta de encuestas, guardar con `source: survey` y proponer `weakened` (nunca `confirmed`) mientras los segmentos no lleguen a 30.

## Siguiente paso natural

Con datos reales, diseñar entrevistas de seguimiento para los "por qué" de arriba reclutando del grupo que aceptó (`/design-interview`).
