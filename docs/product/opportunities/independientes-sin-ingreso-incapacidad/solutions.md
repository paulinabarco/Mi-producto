---
created: 2026-11-21 12:29
opportunity: independientes-sin-ingreso-incapacidad
status: testing-several
chosen: pago-unico-embebido, oferta-push-propension
tests: docs/product/opportunities/independientes-sin-ingreso-incapacidad/solution-tests.md
---

# Solutions for: Independientes sin ingreso al incapacitarse

## What the evidence says now
- La creencia 3 (`[opportunity: independientes-sin-ingreso-incapacidad] [value]`) sigue sin anotación en el overview: no está `contradicted` ni `confirmed`.
- Investigación de mercado (`secondary`): cerca del 61 % de las incapacidades dura menos de 10 días en afiliados formales, así que el disparador de 10 días se activaría en una minoría. No hay datos de independientes informales. Lulo y BBVA ya venden coberturas parecidas y no publican ventas.
- Las creencias 1 y 2 (pago real y retención) y la 6 (venta autogestionada) siguen sin evidencia real. El banner (170.374 segundos taps) mide interés y es `unverified`.
- Solo hay evidencia `synthetic` de ejercicios de práctica (nota y ensayos, no en `docs/product/`): el problema se parte en dos grupos de tamaño parecido (5 con deuda informal o mora, 5 que lo absorbieron con colchón, ayuda o ayudante); los $500.000 cubren entre el 20 % y el 60 % de lo que faltó (mediana de lo que faltó: $1.200.000); la compra dentro de la factura repite el mecanismo de cobro invisible que explica 7 de 10 cancelaciones de seguros; 9 de 12 cumplen alguna condición que la guía fija para falsificar la creencia 6. Son señales, no pruebas.

## Baseline: what people do today
Fiado con el tendero, natillera o vaca, ayuda de familia, atrasos con mora, adelantos de clientas y, en los casos más duros, el gota a gota (hasta 12,1 % del endeudamiento de hogares de menores ingresos, `secondary`; en las entrevistas de práctica `synthetic`, costó entre 30 % y 40 % más en semanas). Quien cotiza cobra la incapacidad de la EPS tarde (50 a 60 días, `synthetic`) o no la cobra si está en mora. Fuentes: docs/product/evidence/research/2026-11-08-mercado-seguro-ingresos.md (`secondary`), lo afirmado por el equipo (`unverified`) y las entrevistas de práctica (`synthetic`).

## Alternatives
### A1. Pago único embebido (`pago-unico-embebido`)
Pago único de $500.000 si hay una incapacidad de 10 días o más, por $8.800/mes o $45.000/semestre, ofrecido dentro del pago de una factura en la app. Ataca la falta de liquidez al día 10. Para Yesenia, Wilmer y Álvaro (los tres `primary`). Reemplaza el fiado, la natillera y el gota a gota.

### A2. Renta por duración (`renta-por-duracion`)
Pagos mensuales hasta 6 meses o diarios mientras dure la incapacidad (modelos Lulo y BBVA, desde $20.000 a $26.490/mes, y Colmena). Ataca las incapacidades largas. Para Álvaro y Wilmer. Une las dos ideas de renta que estaban estacionadas en la oportunidad.

### A3. Protección de cuotas (`proteccion-de-cuotas`)
La póliza paga directamente las cuotas fijas (crédito, tarjeta, cuota de la moto) mientras dura la incapacidad (modelo Bancolombia). Ataca la mora y los intereses. Para Wilmer y Yesenia.

### A4. Vaca de imprevistos (`vaca-de-imprevistos`)
Fondo entre pares tipo natillera, con aportes pequeños y reglas simples de retiro por incapacidad, sobre una herramienta que ya usan. No es software nuevo. Mejora el workaround. Para Yesenia y Álvaro.

### A5. Segurísimo embebido (`segurisimo-embebido`)
Ofrecer Segurísimo (que ya incluye incapacidad temporal, $24.250 por semestre, `secondary`) dentro del pago de facturas, sin crear un producto nuevo. Lo más pequeño que podría funcionar. Para Yesenia y Wilmer. La PM indicó después que no es una opción (ver Decision).

### A6. Oferta push al cliente propenso (`oferta-push-propension`)
El mismo producto de A1, ofrecido por notificación push a los clientes con alta propensión según las bases de propensión, en lugar de esperar al pago de una factura. Ataca el alcance: llega a quien ya mostró interés. Para Wilmer y Yesenia. Es un canal distinto de A1 y no un producto distinto (ver Decision).

## Comparison
| Alternative | Desirable | Feasible | Viable | Riskiest belief |
|---|---|---|---|---|
| A1 | mixed: pain evidenced, relief not tested (`synthetic`, banner `unverified`) | to check with tech | mixed (assumption) | Quien contrata el pago único a $8.800/mes sigue pagando al mes 3 sin que nadie le recuerde el valor de la póliza |
| A2 | mixed: pain evidenced, relief not tested (`synthetic`) | to check with tech | unknown | Personas de ingresos medios a bajos pagan entre 2 y 3 veces la prima actual por una renta que crece con la duración |
| A3 | weak (`synthetic`: 5 de 10 usaron deuda informal) | to check with tech | mixed (`secondary`) | La mayor parte del hueco de un episodio son cuotas de crédito formal y no arriendo, mercado y deuda informal |
| A4 | mixed: pain evidenced, relief not tested (`synthetic`) | to check with tech | weak | Aportes pequeños de pares alcanzan para cubrir un episodio de 10 días o más sin vaciarse con el primer caso |
| A5 | unknown (assumption) | to check with tech | weak | La compra dentro del pago de una factura convierte a quien no buscaba un seguro sin que lo viva como cobro oculto |
| A6 | unknown (assumption): ninguna evidencia sobre la reacción a una oferta push | to check with tech (que existan las bases de propensión para este producto) | mixed (assumption) | La notificación push al cliente con alta propensión convierte en compra pagada y esa compra se mantiene al mes 3, y el cliente la reconoce como de Nequi y no como un cobro o un fraude |

## Decision
Elegidas para pruebas por la PM: A1 y A6. La recomendación del agente era A1 y A5 en paralelo (A5 como prueba barata del canal embebido con dinero real). La PM eligió A6 en lugar de A5. La razón de la PM: Segurísimo no es una opción (sin más detalle; queda por confirmar por qué, porque la investigación de mercado lo encontró en la app desde 2023). Desacuerdo del agente: A6 comparte con A1 el producto y la creencia de retención, y solo cambia el canal; se tratará como un brazo de la prueba de A1 en `/design-solution-tests` y no como un producto aparte. La oportunidad registra además una restricción del equipo: "el pop-up por propensión no es el primer canal"; si A6 gana, hay que decidir si esa restricción cambia.

## To test
- A1 — [product] [viability] "Quien compra el seguro lo mantiene" (creencia 2 del overview): es la que mata el caso de negocio, porque la comisión recurrente depende de que siga pagando. El criterio de "mantener" sigue sin definir.
- A6 — La notificación push convierte en compra pagada que se mantiene al mes 3 y el cliente la reconoce como de Nequi: es la que decide si el canal de escala sirve o solo genera cobros que el cliente descubre y cancela. Diseñada en `/design-solution-tests`.

## Value proposition: A1, pago único embebido
- Pain relieved: "Si yo no trabajo, no entra plata" (Yesenia, persona `synthetic`); cuando para por una incapacidad financia la brecha con deuda, familia o atrasos (`synthetic`).
- Gain created: un pago de $500.000 al día 10 que ayuda a cubrir una parte de los gastos fijos antes de pedir prestado.
- Replaces: fiado, natillera y gota a gota, que cuestan intereses o favores; $8.800/mes es menos que una semana de esos intereses en los casos `synthetic` que los pagaron.
- Deliberately does not: cubrir incapacidades de menos de 10 días, pagar todo el hueco (en `synthetic` faltaron entre $800.000 y $2.500.000), reemplazar la EPS, cubrir desempleo (otra oportunidad) ni ofrecer un asesor humano.

## Value proposition: A6, oferta push al cliente propenso
- Pain relieved: el mismo de A1.
- Gain created: la oferta llega a quien ya mostró interés, sin esperar a que pague una factura.
- Replaces: el mismo workaround de A1; no reemplaza nada nuevo.
- Deliberately does not: cobrar sin confirmación explícita ni sin recordar el cobro de cada mes (propuesta de la PM por confirmar).

## Beliefs
- [opportunity: independientes-sin-ingreso-incapacidad] [value] referenciada tal como está registrada (creencia 3 del overview).
- [product] [viability] referenciadas tal como están registradas: creencia 1 (pago real), creencia 2 (retención) y creencia 6 (venta autogestionada).
- [feature: pago-unico-embebido] [value] Quien recibe $500.000 a los 10 días de incapacidad cubre una parte decisiva de sus gastos fijos (arriendo o una cuota) y evita una deuda informal o una mora; si la mayoría dice que esa cifra no cambia lo que habría hecho, cae.
- [feature: pago-unico-embebido] [usability] Un independiente entiende solo, en la pantalla del pago de facturas, qué cubre, desde qué día y cómo reclama; si no puede explicarlo con sus palabras o pide hablar con una persona, cae.
- [feature: oferta-push-propension] [viability] La notificación push al cliente con alta propensión convierte en compra pagada y esa compra se mantiene al mes 3 en una proporción comparable a la de la compra dentro de la factura; si la mayoría la ignora o cancela antes del mes 3, cae (el umbral numérico se define en `/design-solution-tests`).
- [feature: oferta-push-propension] [usability] El cliente reconoce la notificación como de Nequi y no como un cobro o un fraude; si la mayoría desconfía, cae.

## Discarded or parked
- A2 — parked: la renta por duración cuesta entre 2 y 3 veces la prima actual y no hay dato de conversión a ese precio. Vuelve si los datos reales muestran que la mayoría de los episodios son de más de un mes o si los $500.000 no alcanzan.
- A3 — parked: no toca la deuda informal, que fue la salida más común en el ejercicio `synthetic`, y depende de qué crédito tenga Nequi. Vuelve si el hueco real resulta ser sobre todo de cuotas formales.
- A4 — parked: no genera comisión por prima y el encaje regulatorio es desconocido. Vuelve si el equipo busca una opción que no sea seguro.
- A5 — discarded: la PM indicó que Segurísimo no es una opción. Era la forma más barata de probar la compra embebida con un producto existente; si se aclara que Segurísimo sí puede usarse, vuelve como prueba del canal en facturas.

## Outcome
{Added by /analyze-solution-tests, per alternative under test.}
