# Cruces de las entrevistas (práctica): pérdida de clientes, tamaño del hueco y cobro oculto

- **Fuente:** `source: synthetic` (práctica). Doce entrevistas generadas por un simulador; los cruces son patrones para probar con personas reales y no diferencias.
- **Oportunidad:** independientes-sin-ingreso-incapacidad (product/opportunities/2026-11-10-1611-independientes-sin-ingreso-incapacidad.md)
- **Insights de origen:** 2026-11-21-entrevistas-practica-insights.md (misma carpeta)
- **Transcripciones (n = 12):** nota y ensayos/entrevistas
- **Fecha:** 2026-11-21
- **Límite:** cada celda tiene entre 1 y 5 personas. En el tercer cruce, "canal" es el canal por el que se vendió o cobró cada seguro (13 seguros: 10 cancelados y 3 vigentes), no un canal de adquisición de Nequi.

## 1. Pérdida de clientes al volver, por perfil

Solo las 10 personas con un episodio propio de 10 días o más (Mauricio y Tatiana no tuvieron uno).

| Perfil | Personas | Perdió clientes al volver | Perdió durante la incapacidad | Sin pérdida |
|---|---|---|---|---|
| Negocio propio (Luz Marina, Nubia, Esteban, Gloria, Fabio) | 5 | 2 (Luz Marina, Nubia) | 2 (Esteban, Fabio) | 1 (Gloria) |
| Servicio (Jhoan, Ricardo, Doris, Wilson, Karen) | 5 | 4 (Jhoan, Doris, Wilson, Karen) | 0 | 1 (Ricardo) |

- La frecuencia es igual (4 de 5 en cada perfil); cambia el momento: 4 de 5 en servicio pierden al volver y 2 de 5 en negocio propio.
- Probable: quien presta un servicio personal pierde la relación con el cliente mientras no está; quien tiene local o taller pierde porque el negocio rinde menos sin él. Gloria no perdió porque su hija atendió el local; Ricardo pasó los trabajos a un colega.
- Para la propuesta: en servicio, la asistencia útil ayuda a reactivar clientes al volver; en negocio propio, cubre la operación mientras el dueño no está.

## 2. "$500.000 es poco", por tamaño del hueco reportado (S4)

| Hueco reportado | Personas | Dijeron "poco" sin que se les preguntara | Qué cubren los $500.000 |
|---|---|---|---|
| Hasta $1,0 M | Ricardo ($0,8 M), Esteban ($0,9 M), Karen ($1,0 M), Tatiana ($1,0 M) | 3 de 4 (Tatiana no: no le interesa el producto) | 50 % a 62 % |
| $1,1 M a $1,5 M | Jhoan ($1,1 M), Luz Marina ($1,2 M), Nubia ($1,5 M) | 2 de 3 (Nubia creyó que era un préstamo) | 33 % a 45 % |
| $1,8 M o más | Doris ($1,8 M), Wilson ($2,0 M), Mauricio ($2,0 M), Fabio ($2,5 M) | 4 de 4 | 20 % a 28 % |

- Gloria no tuvo hueco y no entra. Las 3 personas que no dijeron "poco" tenían razones distintas al monto.
- Probable: incluso con el hueco más pequeño ($800.000) la cifra les parece baja; el monto por sí solo no da una zona cómoda.
- Dos cifras de hueco son atenuadas: la de Esteban es después de ahorros y un préstamo del hermano (sin eso, $3,5 M); la de Karen es hipotética porque vive con sus papás; la de Mauricio también es hipotética.
- Para el diseño: probar varios niveles de cobertura con su prima antes de fijar uno. Con esta evidencia no se puede decir cuánto pagarían por cada nivel.

## 3. Cancelación por cobro oculto, por canal y por recordatorio o educación

| Canal por el que se vendió o cobró el seguro | Seguros | Cancelados por cobro oculto | Cancelados por otra razón | Siguen pagándolo |
|---|---|---|---|---|
| Cobro dentro de tarjeta, crédito o cuota de un banco, almacén o financiera (Jhoan, Mauricio, Tatiana, Wilson, Ricardo, Nubia, Esteban) | 7 | 7 | 0 | 0 |
| Venta presencial con explicación y pago directo (Doris, Fabio, Gloria seguro de vida, Luz Marina, Gloria exequial) | 5 | 0 | 3 (sin plata, siniestro negado, precio por edad) | 2 (exequiales de 10 y 12 años) |
| App con recordatorio de lo pagado (Karen) | 1 | 0 | 0 | 1 |

| ¿Recibió recordatorio o explicación? | Seguros | Cancelados por cobro oculto | Siguen pagándolo |
|---|---|---|---|
| Recordatorio de lo pagado (Karen) | 1 | 0 | 1 |
| Explicación de una persona al venderlo (Luz Marina, Fabio, Doris) | 3 | 0 | 1 |
| Ninguno documentado | 7 | 7 | 0 |
| Sin dato (los dos seguros de Gloria) | 2 | 0 | 1 |

- En los 7 casos de cobro oculto, nadie recibió recordatorio ni explicación; lo descubrieron en el extracto entre 2 meses y 2 años después.
- Probable: el problema no es que el canal sea digital. Mauricio (app del banco, sin recordatorio) canceló por cobro oculto; Karen (app con recordatorio) lo mantiene. Lo que parece pesar es que el seguro se agregue a otro pago sin que quien lo paga lo vea.

## Qué implica para transparencia y onboarding

- Confirmación en la compra: monto, fecha del primer cobro y cómo cancelar, en la misma pantalla.
- Recordatorio recurrente con lo pagado, como el de Karen: "este mes pagaste $8.800, y si no puedes trabajar 10 días o más recibes $500.000".
- Cancelar dentro de la app, sin llamar (Jhoan y Ricardo esperaron entre 20 y 40 minutos por teléfono).
- Onboarding que diga quién es la aseguradora, desde qué día cuenta, qué papel prueba la incapacidad y a quién llamar; cuatro personas no sabían si el papel de incapacidad de la EPS era un pago.
- Medir desde el lanzamiento: cancelaciones antes y después del primer recordatorio, y cuántas personas dicen "no me acordaba" al cancelar.
