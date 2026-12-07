# Seguro de protección de ingresos

mode: new · commercial

Seguro 100 % digital y de autogestión que paga una indemnización única si el cliente sufre una incapacidad total temporal de 10 días o más (independientes) o un desempleo involuntario (empleados), con asistencias ligadas a su actividad económica que se activan al ocurrir el siniestro. Hay varios planes (el valor asegurado sube con el plan) y se paga mensual o semestralmente; ejemplo: $8.800/mes o $45.000/semestre por una indemnización única de $500.000. Se ofrece embebido en transacciones (pago de facturas) y con pop-ups de notificación según bases de propensión. La aseguradora aliada asume el riesgo y el fraude; la compañía gana una comisión directa sobre la prima recaudada, dentro de un negocio de seguros con un caso de negocio a 5 años y tolerancia inicial mientras se encuentra el product-market fit. Lo que se considera nuevo es el modelo, no las coberturas ni la categoría (Lulo y BBVA ya venden desempleo e incapacidad, según [docs/product/evidence/research/2026-11-08-mercado-seguro-ingresos.md]): el diferencial frente a ellos es el pago único de $500.000, el precio bajo y la venta embebida en pagos.

## Para quién / Who it's for

Hipótesis, aún sin cuantificar (edad exacta sin definir):
- Independientes informales con ingresos medios a bajos: dueños de un negocio pequeño o personas que prestan un servicio. Probablemente no cotizan incapacidad temporal y a veces no tienen quien los cubra en su ausencia.
- Empleados con salarios medios bajos o bajos, en cargos operativos o al inicio de su carrera.
- En ambos casos, personas en edad productiva y con responsabilidades que les impiden quedarse sin ingresos.

## Creencias no verificadas / Unverified beliefs

Ordenadas por impacto × incertidumbre; la primera es la que hay que atacar.

1. [product] [viability] El interés se convierte en pago: usuarios de este perfil pagarán de verdad $8.800/mes (o $45.000/semestre) por una indemnización única de $500.000. Evidencia parcial: 206 mil clics en el banner, 170.374 segundos taps y 37.543 taps en las opciones de plan; nadie ha pagado.
2. [product] [viability] Quien compra el seguro lo mantiene: sigue pagando pasados los primeros meses y renueva al terminar el semestre, aunque no tenga siniestro y sin intervención humana que le recuerde el valor de la póliza.
3. [opportunity: independientes-sin-ingreso-incapacidad] [value] Los independientes informales de ingresos medios a bajos que no pueden trabajar 10 días o más por enfermedad o accidente ven su ingreso reducido a un nivel que no les alcanza para sus gastos fijos del mes, y cubren la diferencia con deuda, familia o atrasos, no con ahorros ni con una cobertura; si la mayoría no tuvo un episodio así en 24 meses o lo cubrió con ahorros, la creencia cae.
4. [product] [value] Quien pierde ingresos de golpe hoy se apoya en familia, amigos, préstamos informales o atrasos en pagos, no tiene una cobertura (los independientes casi no cotizan incapacidad) y preferiría un seguro a esas salidas.
5. [product] [value] Un solo producto sirve a independientes (incapacidad) y empleados (desempleo); si no, son dos propuestas con clientes, precios y fraude distintos.
6. [product] [viability] La venta autogestionada (embebida y por pop-up de propensión) llega al perfil correcto, y los siniestros se reclaman y se validan sin humano sin que la siniestralidad o el fraude obliguen a cambiar el producto.
7. [feature: pago-unico-embebido] [value] Quien ve la oferta breve en el pago de una factura toca "Quiero esta protección"; si menos del 1 % de quienes ven la oferta la toca, cae. Prueba diseñada: T1 (`fake-door`).
8. [feature: pago-unico-embebido] [usability] Un independiente entiende solo, en la pantalla ampliada que ve tras mostrar interés, qué cubre, desde qué día y cómo reclama; si no puede explicarlo con sus palabras o pide hablar con una persona, cae. Prueba diseñada: T2 (`prototype-shown`, 6 personas), docs/product/opportunities/independientes-sin-ingreso-incapacidad/solution-tests.md.
9. [feature: oferta-push-propension] [viability] La notificación push al cliente con alta propensión convierte en toque sobre la oferta (umbral 1 % sobre quienes ven la oferta) y, más adelante, en compra que se mantiene al mes 3; si queda por debajo del umbral, cae. Prueba diseñada: T3 (`fake-door`).
10. [feature: oferta-push-propension] [usability] El cliente reconoce la notificación como de Nequi y no como un cobro o un fraude; si la mayoría desconfía, cae. Prueba diseñada: T3 (señal de reconocimiento por definir con el equipo).
11. [feature: pago-unico-embebido] [value] Quien recibe $500.000 a los 10 días de incapacidad cubre una parte decisiva de sus gastos fijos (arriendo o una cuota) y evita una deuda informal o una mora; si la mayoría dice que esa cifra no cambia lo que habría hecho, cae. Sin prueba diseñada: T1 mide intención, no este alivio.
12. [feature: pago-unico-embebido] [feasibility] Tech puede mostrar la oferta solo a usuarios con perfil de independiente en el pago de facturas, registrar vistas, toques y pre-registros, y permitir cancelar desde la app; si no puede segmentar o medir por usuario único, cae. Dueño: tech. Sin prueba diseñada.
13. [feature: pago-unico-embebido] [viability] Un recordatorio mensual del cobro y la cancelación dentro de la app reducen las cancelaciones por "cobro oculto" frente a un cobro sin recordatorio; si no cambian las cancelaciones, cae. Señal previa solo `synthetic`. Sin prueba diseñada.

## Pendiente de decidir (no es una creencia)

- "Mantener" el seguro = al menos 60 % de quienes contratan paga 3 meses seguidos (definido por la PM el 2026-12-04); el primer cobro se debita al emitir la póliza. Falta un umbral de pólizas activas que diga cuándo el producto no funciona.
- Los riesgos del banco que no cubre la aseguradora: reputación por siniestros negados y conducta de venta a clientes de ingresos bajos.
