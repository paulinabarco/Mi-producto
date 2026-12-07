---
created: 2026-11-21 13:28
opportunity: independientes-sin-ingreso-incapacidad
solutions: docs/product/opportunities/independientes-sin-ingreso-incapacidad/solutions.md
status: designed
revised: 2026-11-21 (T1 y T2 rediseñadas por la PM antes de construir material; ver corrections.md)
---

# Pruebas: Independientes sin ingreso al incapacitarse

## Why test
- Problema: el dolor está evidenciado (`secondary` y `synthetic`). Solución: nadie ha reaccionado a esta oferta con dinero o con compromiso real. El banner (`unverified`) mide interés, no pago.
- A1 y A6 comparten producto y creencia de retención; A6 solo cambia el canal.
- La retención al mes 3 (creencia 2) no se puede refutar antes del lanzamiento. Queda como next step, no como prueba previa.
- Las pruebas siguen el embudo real: primero una oferta breve que mide intención (T1), y después la pantalla con más información que ve quien muestra interés, que mide si se entiende (T2).

## T1. A1, intención ante la oferta breve
- **Test status:** ready (material construido el 2026-11-21; legal y Pepa aprobaron el texto con monto y "10 días seguidos o más", según la PM, el 2026-11-21; datos confirmó que hay suficientes independientes; falta anotar la regla exacta del perfil al correr)
- **Belief under test:** [feature: pago-unico-embebido] [value] Quien ve la oferta breve en el pago de una factura toca "Quiero esta protección". (Por registrar en el overview con esta redacción.)
- **Risk:** value
- **Test type:** fake-door
- **What we do:** se muestra una oferta breve en la pantalla de pago de facturas a usuarios reales: nombre del producto, $8.800/mes, $500.000 si no puedes trabajar 10 días seguidos o más, y el botón "Quiero esta protección". Quien toca pasa a la pantalla ampliada de T2, completa un pre-registro sin cobro y ve el aviso de que el producto aún no está disponible.
- **With whom:** usuarios Nequi que pagan facturas, con perfil de independiente. Mínimo 3.000 usuarios que vean la oferta (disponibilidad confirmada por la PM el 2026-11-21).
- **Material needed:** la oferta breve con su botón, el enlace a la pantalla ampliada de T2, el pre-registro sin cobro y el aviso. Se registran vistas, toques y pre-registros completos. Se deja fuera cobro, póliza y datos sensibles como la cédula.
- **Material:** docs/product/opportunities/independientes-sin-ingreso-incapacidad/materials/t1-pago-unico-embebido/ (01-oferta-breve.md, 02-despues-del-toque.md, 03-hoja-de-captura.md). Aseguradora: Pepa.
- **Duration:** 2 semanas, o hasta alcanzar el mínimo de vistas.
- **Signal and threshold:** toques en "Quiero esta protección" sobre usuarios que ven la oferta breve. **Umbral: 1 %** (fijado por la PM el 2026-11-21, antes de correr). El pre-registro se reporta como dato, pero no decide: depende de la pantalla ampliada, que mide T2. El umbral no se mueve después de ver datos; cualquier cambio queda en `corrections.md`.
- **Decision rule:** 1 % o más → `continue`; menos de 1 % → `change` (oferta o monto) o `discard`.
- **Expected provenance:** `primary` (conducta real, sin pago).
- **Next step if it passes:** lanzamiento con una cohorte pequeña, con recordatorios mensuales, medida al mes 3 (creencia 2). Antes hay que definir qué es "mantener".
- **Dependencias:** visto bueno de la aseguradora y de legal, obtenido (informado por la PM el 2026-11-21) para la pantalla que revisaron. Hay que confirmar si cubre la oferta breve y la pantalla ampliada, que son dos textos.

## T2. A1, comprensión de la pantalla ampliada
- **Test status:** designed
- **Belief under test:** [feature: pago-unico-embebido] [usability] Un independiente entiende solo, en la pantalla ampliada que ve tras mostrar interés, qué cubre, desde qué día y cómo reclama. (Por registrar en el overview.)
- **Risk:** usability
- **Test type:** prototype-shown
- **What we do:** se muestra la pantalla ampliada en una sesión de 20 minutos, con la tarea de "continuar hasta el pre-registro". Se le pide a la persona explicar con sus palabras qué cubre, desde qué día paga, cómo reclama y quién asegura.
- **With whom:** 6 personas reales del segmento (independientes sin incapacidad pagada), sin limitarlas a quienes tocaron la oferta de T1. Pueden venir de la encuesta real, de la base de clientes o de quienes dejaron su consentimiento en el pre-registro de T1. Se registra el origen de cada una (tocó la oferta de T1 o no). No son los participantes `synthetic` de práctica.
- **Material needed:** la pantalla ampliada con monto, fecha del primer cobro, aseguradora, qué cubre, desde qué día, cómo reclama (qué papel prueba la incapacidad), cómo cancelar y a quién llamar. Más el pre-registro sin cobro. Se deja fuera cualquier asistencia, recordatorio o login real.
- **Material:** docs/product/opportunities/independientes-sin-ingreso-incapacidad/materials/t2-pago-unico-embebido/ (01-pantalla-ampliada.md, 02-guion-de-sesion.md, 03-hoja-de-captura.md, 04-mensaje-de-reclutamiento.md). Construido el 2026-11-21 sin condiciones particulares (decisión de la PM); versión 2 ajustada el mismo día con hipótesis de un ensayo `synthetic`, que legal y Pepa aprobaron el 2026-11-21 (informado por la PM). **Conflicto abierto:** esa pantalla no puede producir la señal tal como está escrita ("desde qué día" y "cómo reclama"); no pasa a `ready` hasta que se cambie la señal en `/design-solution-tests` o se agreguen esos datos, y hasta que legal y Pepa aprueben el texto.
- **Duration:** 6 sesiones de 20 minutos, en una semana. Puede correr antes o en paralelo con T1.
- **Signal and threshold:** número de las 6 que explican bien qué cubre y desde qué día, y número que la ven como cobro oculto o piden hablar con una persona. Umbral: al menos 5 de 6 explican bien y como máximo 1 de 6 la ve como cobro oculto o pide una persona.
- **Decision rule:** cumple ambos → `continue`. Falla en comprensión pero la reacción es positiva → `change` (rediseñar la pantalla ampliada y repetir). Falla en ambos → `discard` el canal embebido autogestionado.
- **Expected provenance:** `primary`.
- **Next step if it passes:** lanzamiento con la cohorte pequeña de T1.
- **Dependencias:** visto bueno de legal y de la aseguradora sobre el texto de la pantalla ampliada (por confirmar). Si T2 cambia el texto, hay que pedirlo de nuevo.

## T3. A6, oferta push
- **Test status:** designed (aplazada por la PM el 2026-11-21: no se corre por ahora; vuelve cuando tech confirme la base de propensión y se separe la señal de reconocimiento)
- **Belief under test:** [feature: oferta-push-propension] [viability] El cliente con alta propensión que recibe la oferta por push toca la oferta y reconoce la notificación como de Nequi, no como cobro o fraude. (Por registrar.)
- **Risk:** viability
- **Test type:** fake-door
- **What we do:** la misma oferta breve de T1, enviada por notificación push a clientes con alta propensión.
- **With whom:** muestra de la base de propensión. Mínimo 3.000 usuarios que vean la oferta. **Pregunta abierta:** si existe una base de propensión para este producto (`to check with tech`).
- **Material needed:** el mismo de T1, más el texto de la notificación. Se registran envíos, aperturas, vistas de la oferta y toques. Se deja fuera el cobro.
- **Duration:** 2 semanas, en paralelo con T1.
- **Signal and threshold:** toques sobre usuarios que ven la oferta, el mismo denominador que T1. **Umbral: 1 %**, igual que T1. Se reportan envíos y aperturas aparte. La restricción del equipo ("el pop-up por propensión no es el primer canal") sigue vigente.
- **Decision rule:** 1 % o más → `continue` y decidir si la restricción cambia; menos de 1 % → `discard` el push como canal.
- **Expected provenance:** `primary`.
- **Next step if it passes:** decidir si el push pasa a ser canal de lanzamiento.

## Results

**T1:** `not run`. El 2026-11-21 solo se leyó la oferta con 6 personas simuladas; la tasa de toque no se puede producir con ellas.

**T2 (ensayo, `synthetic`):** 6 personas simuladas, pantalla versión 2 (nota y ensayos/2026-11-21-ensayo-t1-t2-v2-sinteticos.md). 5 de 6 explican qué cubre; 0 de 6 explican desde qué día (la pantalla no da las condiciones particulares); 2 de 6 ven cobro oculto o piden persona. Resultado: `inconclusive`: el material no puede producir la señal escrita en el diseño. Es un ensayo del material, no evidencia sobre el segmento.

## Decision

Sin decisión sobre A1 ni sobre A6. El ensayo no mueve ninguna creencia. Pendientes antes de la corrida real: (1) cambiar la señal de T2 o agregar las condiciones a la pantalla, para que el material pueda producir lo que mide el umbral; (2) revisar los cinco puntos de redacción que salieron del ensayo (llamada o mensaje en el botón, domingos y festivos, lesión previa, quién es Pepa, cobro visible para quien no mira la cuenta). La PM decidió el 2026-11-21 dejar T2 como está; la corrida real quedará `inconclusive` en "desde qué día" mientras la señal no cambie.
