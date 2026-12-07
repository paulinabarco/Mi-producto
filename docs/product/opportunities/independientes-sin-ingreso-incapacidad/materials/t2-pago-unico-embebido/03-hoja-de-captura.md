# T2. Hoja de captura

Una fila por persona (código anónimo).

| Persona | Origen | Qué cubre | Desde qué día | Cómo reclama | Quién asegura | Lo ve como cobro oculto | Pidió una persona | Releyó la pantalla | Frase textual clave |
|---|---|---|---|---|---|---|---|---|---|
| | tocó la oferta de T1 / encuesta / base de clientes | Sí / Parcial / No | Sí / Parcial / No | Sí / Parcial / No | Sí / Parcial / No | Sí / No | Sí / No | Sí / No | |

## Conflicto abierto con el diseño
La pantalla no da las condiciones particulares. Las columnas "Desde qué día" y "Cómo reclama" registran entonces si la persona lo **pregunta por sí sola** (`Sí` / `No`), no si lo entiende. El umbral escrito en el diseño exige que expliquen bien "qué cubre y desde qué día", y eso no se puede leer con esta pantalla. Hay que decidir en `/design-solution-tests` si se cambia la señal o se agregan esos datos.

## Cómo se lee
- **Señal:** cuántas de las 6 explican bien qué cubre y desde qué día (`Sí` en ambas); cuántas lo ven como cobro oculto o piden una persona.
- **Umbral:** al menos 5 de 6 explican bien y como máximo 1 de 6 lo ve como cobro oculto o pide una persona. Fijado el 2026-11-21 antes de correr; no se mueve.
- **Origen:** se reporta el resultado por origen. Se recomienda mezclar orígenes, con al menos 2 de personas que no tocaron la oferta de T1.
- **Regla de decisión:** cumple ambos → `continue`; falla en comprensión pero reacción positiva → `change`; falla en ambos → `discard` el canal embebido autogestionado.
