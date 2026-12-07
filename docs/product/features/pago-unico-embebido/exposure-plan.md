# Plan de exposición: Pago único embebido
created: 2026-11-23 09:48

**Spec:** docs/product/features/pago-unico-embebido/spec.md

## Hipótesis (tomada del spec)
Creemos que mostrar la oferta breve en el pago de facturas a independientes hará que al menos 1 % de quienes la ven toque "Quiero esta protección", y que al menos 60 % de quienes contratan paga 3 meses seguidos. Se falsifica si menos de 1 % toca la oferta en 3.000 usuarios únicos, o si menos de 60 % de quienes contratan paga 3 meses seguidos.

## Creencias en secuencia
1. Al independiente que ve la oferta le interesa lo bastante como para tocarla.
2. Quien toca entiende qué recibe, cuánto paga y quién lo asegura, y no lo vive como un cobro oculto.
3. Quien entiende emite la póliza y paga el primer cobro, que se debita al momento de emitirla.
4. Al menos 60 % de quienes emiten la póliza paga 3 meses seguidos cuando recibe un recordatorio mensual.

Si la 1 falla, las otras no se pueden leer. La 4 solo tiene sentido si la 3 se cumple.

## Frecuencia esperada
El pago de facturas es mensual (dato de la PM, 2026-12-04; sin medición propia). Por eso el cobro de la póliza coincide con el ritmo del uso: la retención se lee mes a mes. "Mantener" es que al menos 60 % de quienes emiten la póliza pague 3 meses seguidos (definido por la PM el 2026-12-04). El primer cobro se debita al emitir la póliza.

## Nivel 1. Oferta breve en el pago de facturas
- **Qué se revela:** la oferta "Protege tu ingreso" con prima, monto, "10 días seguidos o más" y Pepa, y el botón. Sigue oculto: la contratación y el cobro.
- **Creencia:** quien ve la oferta la toca.
- **Audiencia:** usuarios que pagan una factura y cumplen la regla de perfil de independiente definida por datos.
- **Duración:** 2 semanas, o hasta 3.000 usuarios únicos que vean la oferta.
- **Validación:** *Avanzar si* al menos 1 % toca el botón. *Parar si* queda por debajo de 1 %; entonces se cambia la oferta o se descarta.

## Nivel 2. Pantalla ampliada y pre-registro
- **Qué se revela:** la pantalla con qué recibe, cuánto paga, quién asegura y cómo cancela, y el pre-registro sin cobro.
- **Creencia:** quien toca entiende qué cubre, cuánto paga y quién asegura, y no ve un cobro oculto ni pide hablar con una persona.
- **Audiencia:** quienes tocaron en el nivel 1, más 6 personas reales del segmento en sesiones de 20 minutos.
- **Duración:** 1 a 2 semanas, en paralelo con el final del nivel 1.
- **Validación:** *Avanzar si* al menos 5 de 6 explican qué cubre, cuánto pagan y quién asegura, y como máximo 1 de 6 ve un cobro oculto o pide una persona. *Parar si* 2 o más ven un cobro oculto o piden una persona; se rediseña la pantalla.
- **Aviso:** el diseño de T2 todavía exige "desde qué día", que esta pantalla no da. Este plan usa la señal alternativa, y hay que corregirla en `/design-solution-tests`.

## Nivel 3. Contratación con pago real
- **Qué se revela:** contratar, con el primer cobro debitado al emitir la póliza, la confirmación con el monto cobrado y la fecha del siguiente cobro, y cancelar desde la app.
- **Creencia:** quien entiende la oferta emite la póliza y paga el primer cobro, que se debita al emitirla.
- **Audiencia:** cohorte pequeña de quienes completaron el pre-registro.
- **Duración:** 4 semanas desde la apertura, prevista para finales de enero de 2027.
- **Validación:** *Avanzar si* se alcanza el umbral de pago que la PM fije **antes de abrir** (pendiente: falta el porcentaje de quienes ven la pantalla ampliada y emiten la póliza). *Parar si* queda por debajo.

## Nivel 4. Recordatorio mensual del cobro
- **Qué se revela:** un recordatorio cada mes con lo pagado, además de lo anterior.
- **Creencia:** al menos 60 % de quienes emiten la póliza paga 3 meses seguidos y cancela menos por "cobro oculto".
- **Audiencia:** todos los que contrataron en el nivel 3.
- **Duración:** tres cobros seguidos: cerca de 2 meses desde la emisión (marzo de 2027 si se abre a finales de enero).
- **Validación:** *Avanzar si* al menos 60 % de quienes emitieron la póliza paga 3 cobros seguidos ("mantener", definido por la PM el 2026-12-04). *Parar si* queda por debajo de 60 % o si las cancelaciones por no recordar el cobro superan las que se esperan.

## Mecanismo de revelación
Recomiendo **feature flags**. El factor decisivo: el nivel 1 se muestra solo a un perfil de usuarios y el nivel 2 solo a quienes tocaron, y eso exige apuntar a subgrupos de comportamiento, que el desarrollo incremental no entrega. La decisión final es de ingeniería.

## Validaciones en paralelo
- **Viabilidad:** la comisión depende de la retención y la siniestralidad de Pepa; confirmar con la aseguradora el efecto de una cohorte pequeña.
- **Valor del monto:** que $500.000 cubra una parte decisiva de los gastos fijos (creencia 11) no es un nivel: se prueba con sesiones reales aparte.
- **Reclamo:** el periodo de espera, el documento y el plazo de pago deben definirse con Pepa antes del nivel 3.
- **Legal:** cada pantalla nueva necesita aprobación de legal y Pepa.

## Preguntas abiertas
- ¿Qué porcentaje mínimo de quienes ven la pantalla ampliada emite la póliza (nivel 3)? "Mantener" ya está definido (60 % paga 3 meses seguidos); falta ese porcentaje.
- Si el débito falla por saldo insuficiente, ¿cuenta como "no pagó" en el nivel 4? ¿Cuántas pólizas debe tener la cohorte para que 60 % se lea con confianza?
- ¿La oferta por push (A6) se suma como canal o se deja para después del nivel 3?
- ¿Cuál es la regla exacta con la que datos elige a los independientes?
- ¿Sigue vigente el prototipo de "$300.000 al mes"?
- ¿Quién corre las 6 sesiones del nivel 2 y cuándo?
