---
created: 2026-11-10 16:11
status: framed
segment: Independientes informales de ingresos medios a bajos (dueños de negocio pequeño o prestadores de servicios) que viven de su trabajo diario
personas: yesenia-cardenas, wilmer-ospina, alvaro-mejia
---

# Opportunity: Independientes sin ingreso al incapacitarse

Cuando un independiente informal no puede trabajar por enfermedad o accidente, su ingreso se reduce, en muchos casos hasta cero, a un nivel que no alcanza para sus gastos fijos, y financia la brecha con deuda, familia o atrasos en cuotas, y hoy casi ninguna cobertura formal lo protege; ahora, porque Lulo y BBVA acaban de salir con ofertas parecidas y el equipo ya tiene un experimento de interés.

## Segment and personas
- Yesenia Cárdenas (primary) — suffers it
- Wilmer Ospina (primary) — suffers it
- Álvaro Mejía (primary) — suffers it
- Jhon Fredy Ortiz (primary) — does not suffer it (es empleado; va a la oportunidad de desempleo)
- Marcela Rincón (tertiary) — does not suffer it; su evidencia informa la viabilidad
- Camilo Restrepo (negative) — does not suffer it; marca el límite del alcance
- Missing: none

## Signals
| Signal | Provenance | Source |
|---|---|---|
| Informalidad laboral de 54,5 % (abr–jun 2026) | secondary | docs/product/evidence/research/2026-11-08-mercado-seguro-ingresos.md (Infobae/DANE) |
| Cotización contributiva de independientes cercana al 13 % en Colombia | secondary | misma investigación (BID, vía resumen) |
| Aporte mínimo de un independiente: $499.008/mes sin ARL ni caja | secondary | misma investigación (Publimetro) |
| Lulo (oct. 2026) y BBVA (oct. 2026) lanzaron coberturas de incapacidad/desempleo | secondary | misma investigación |
| Los independientes recurren a deuda informal, familia, ahorros o atrasos al perder ingresos | unverified | afirmado por el equipo, sin datos |
| Yesenia, Wilmer y Álvaro describen el problema en su historia | synthetic | docs/product/personas/ |
| Banner: 206 mil clics, 170.374 segundos taps y 37.543 taps en planes. Mide interés en un producto, no la existencia del problema | unverified | contado por el equipo, no guardado en archivo |

## Business outcome
Comisión recurrente por prima recaudada, dentro de un negocio de seguros con caso de negocio a 5 años y tolerancia inicial hasta hallar product-market fit. Depende de que el cliente siga pagando.

## Constraints
- La aseguradora aliada asume el riesgo y el fraude; el equipo solo puede ajustar el producto para pólizas nuevas.
- Venta 100 % digital y de autogestión, sin intervención humana.
- La cobertura de incapacidad aplica cuando esta es de 10 días o más (decisión del equipo, ajustada el 2026-11-21; antes era de 15 días).
- Salida prevista a finales de enero de 2027, embebido en el pago de facturas dentro de la app (confirmado por el equipo el 2026-11-21).
- Salida prevista a finales de enero de 2027, embebido en la transacción de pago de facturas (dato del equipo). El pop-up por propensión no es el primer canal.
- Presupuesto y requisitos regulatorios: desconocidos.

## Beliefs
- [opportunity: independientes-sin-ingreso-incapacidad] [value] Los independientes informales de ingresos medios a bajos que no pueden trabajar 10 días o más por enfermedad o accidente ven su ingreso reducido a un nivel que no les alcanza para sus gastos fijos del mes, y cubren la diferencia con deuda, familia o atrasos, no con ahorros ni con una cobertura; si la mayoría no tuvo un episodio así en 24 meses o lo cubrió con ahorros, la creencia cae. (registrada en el overview, creencia 3)
- [product] [viability] El interés se convierte en pago real (creencia 1 del overview)
- [product] [viability] Quien compra lo mantiene (creencia 2 del overview)

## Research agenda
Las fechas son una propuesta, aprobada por la PM el 2026-11-10.

| Belief | Instrument | Decision it unlocks | By when |
|---|---|---|---|
| Valor (3) | Datos propios del problema si existen; encuesta (`/design-survey`) en campo del 23 nov al 4 dic; entrevistas (`/design-interview`) del 30 nov al 18 dic con quienes acepten | Si el problema es lo bastante frecuente y grave como para sostener el lanzamiento o ajustar el segmento | Análisis listo el 18 dic 2026 |
| 1 (pago) | Datos internos de conversión a compra pagada y de abandono tras el segundo tap | Si se mantiene el rango de precio ($8.800/mes, $45.000/semestre) | 20 nov 2026 |
| 2 (retención) | Entrevistas con quienes cancelaron un seguro (perfil de Wilmer); datos de renovación de Segurísimo si son accesibles | Qué se mide después del lanzamiento y qué cifra de renovación obliga a ajustar el producto | Criterios definidos antes del 18 dic 2026; medición real después de lanzar |

Pendiente: definir qué resultado de la encuesta o las entrevistas haría posponer o cambiar el lanzamiento (hoy no existe ese umbral).

## Candidate ideas (not evaluated)
- Pago único de $500.000 con prima mensual o semestral (el producto del overview)
- Renta mensual por hasta 6 meses (modelo Lulo/BBVA)
- Renta diaria por incapacidad (modelo Colmena)
- Cobertura atada a crédito o tarjeta (modelo Bancolombia)
