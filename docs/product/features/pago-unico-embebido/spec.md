---
created: 2026-11-22 10:42
slug: pago-unico-embebido
opportunity: independientes-sin-ingreso-incapacidad
solutions explored: docs/product/opportunities/independientes-sin-ingreso-incapacidad/solutions.md
solutions tested: docs/product/opportunities/independientes-sin-ingreso-incapacidad/solution-tests.md
status: draft
---

# Spec: Pago único embebido (`pago-unico-embebido`)

**Oportunidad:** independientes-sin-ingreso-incapacidad · **Alternativa:** A1 · **Salida prevista:** finales de enero de 2027 · **Persona principal del recorrido:** Wilmer Ospina (con Yesenia Cárdenas como lente de desconfianza)

## Problema
Un independiente informal que no puede trabajar 10 días o más pierde ingreso mientras las cuotas y el arriendo siguen corriendo, y lo cubre con deuda, familia o mora. Hoy casi ninguna cobertura formal lo protege.
- Informalidad laboral de 54,5 % y cotización contributiva de independientes cercana al 13 % (`secondary`, docs/product/evidence/research/2026-11-08-mercado-seguro-ingresos.md).
- Lulo y BBVA ya venden coberturas parecidas y no publican ventas (`secondary`).
- Wilmer: "Esos días no me entró un peso... y la cuota de la moto igual llegó" (`synthetic`, docs/product/evidence/interviews/2026-11-21-0947-wilmer-ospina.md). Los ensayos con 12 personas simuladas muestran el problema partido en dos grupos (quien lo cubre con deuda y quien lo absorbe); son solo una señal.
- El banner mide interés: 206 mil clics y 37.543 taps en planes (`unverified`). Nadie ha pagado.

## Recorrido (Wilmer, domiciliario)
1. Paga una factura en la app y ve la oferta breve: "Protege tu ingreso. Por solo $8.800 al mes. Si no puedes trabajar 10 días seguidos o más por incapacidad, recibes $500.000. Aseguradora: Pepa."
2. Toca "Quiero esta protección" y llega a la pantalla ampliada: qué recibe, cuánto paga, quién asegura, cómo cancela, y un aviso de que las condiciones particulares se muestran antes del primer pago.
3. Deja su contacto o contrata. El primer cobro se debita al emitir la póliza, y el cobro mensual aparece en los movimientos de su cuenta.
4. Cada mes ve el cobro y puede cancelar desde la app, sin llamar.
5. Si se incapacita, reclama desde la app. **Este paso no está definido:** el periodo de espera, el documento que prueba la incapacidad y el plazo de pago son datos de la póliza que faltan.

## Historias críticas
1. **Ver la oferta.** Como independiente, veo una oferta breve al pagar una factura, para decidir si me interesa. *Aceptación:* solo la ve quien cumple la regla de perfil de datos; muestra prima, monto, "10 días seguidos o más" y Pepa; sin urgencia ni cobro.
2. **Entender antes de decidir.** Como independiente, veo qué recibo, cuánto pago y cómo cancelo antes de contratar. *Aceptación:* la pantalla ampliada muestra los cuatro datos y avisa dónde están las condiciones particulares; no pide cédula antes de contratar.
3. **Confirmar la compra.** Como cliente, recibo confirmación con el monto cobrado al emitir la póliza, la fecha del siguiente cobro y cómo cancelar. *Aceptación:* se muestra en la misma pantalla y llega al correo o a la app.
4. **Ver y cancelar sin llamar.** Como cliente, veo el cobro mensual y cancelo desde la app. *Aceptación:* el cobro aparece en los movimientos de la cuenta; la cancelación termina en la app, sin llamada, y el efecto empieza antes del siguiente cobro.
5. **Reclamar.** Como cliente incapacitado, reclamo desde la app. *Aceptación:* **por definir** con Pepa (documento, plazo y periodo de espera).

## Hipótesis
Creemos que mostrar la oferta breve en el pago de facturas a independientes hará que **al menos 1 % de quienes la ven toque "Quiero esta protección"** (T1), y que al menos 60 % de quienes contratan paga 3 meses seguidos. **Falsificada si:** menos de 1 % toca la oferta en 3.000 usuarios únicos, o si menos de 60 % de quienes contratan paga 3 meses seguidos.

## Alternativas consideradas
Ver docs/product/opportunities/independientes-sin-ingreso-incapacidad/solutions.md. A2 renta por duración, A3 protección de cuotas y A4 vaca de imprevistos: estacionadas. A5 Segurísimo embebido: descartada ("no es una opción", sin más detalle). A6 oferta push: aplazada como T3.

## Probado antes del spec
Archivo: docs/product/opportunities/independientes-sin-ingreso-incapacidad/solution-tests.md.
- **T1 (fake door, valor):** `not tested (declared)`. No se corrió.
- **T2 (usabilidad):** ensayo `synthetic`, `inconclusive`: la pantalla no da "desde qué día" y el umbral lo exigía. No aplica como evidencia.
- **T3 (push):** aplazada.

## Supuestos (registrados en docs/product/overview.md, sin lista propia)
Ya registrados: creencias 1 y 2 (pago y retención), 6 (venta autogestionada), 7 (toque), 8 (comprensión), 11 ($500.000 cubre una parte decisiva).
Nuevos, registrados el 2026-11-22: creencia 12 (`[feature: pago-unico-embebido] [feasibility]`) y creencia 13 (`[feature: pago-unico-embebido] [viability]`).

## Abiertos
- "Mantener" = al menos 60 % de quienes contratan paga 3 meses seguidos (definido por la PM el 2026-12-04). El primer cobro se debita al emitir la póliza.
- Si el débito falla por saldo insuficiente, ¿cuenta como "no pagó"? Tamaño mínimo de la cohorte para leer el 60 %.
- Frecuencia esperada: el pago de facturas es mensual (dato de la PM, 2026-12-04; sin medición propia).
- Los datos de reclamo de la póliza (documento, plazo, periodo de espera).
- Si el prototipo con "$300.000 al mes" que vio la entrevistadora sigue vigente.
- Por qué Segurísimo no es una opción.
