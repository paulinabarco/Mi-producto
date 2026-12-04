# T1. Hoja de captura

Una fila por usuario único (código anónimo), aunque vea la oferta varias veces. Esto la hace leer el umbral sobre personas y no sobre vistas.

| Fecha de la primera vista | Usuario (código anónimo) | Vio la oferta | Tocó el botón | Abrió la pantalla ampliada | Completó el pre-registro | Aceptó la llamada |
|---|---|---|---|---|---|---|
| | | Sí | Sí / No | Sí / No | Sí / No | Sí / No |

## Datos del conjunto (se anotan una vez, antes de correr)
- Regla con la que se eligió el perfil de independiente: datos confirmó (2026-11-21, informado por la PM) que hay suficientes independientes para alcanzar el mínimo; regla exacta: {anotar antes de correr}
- Fecha de inicio y de fin de la corrida: {}
- Texto de oferta aprobado (versión y fecha): legal y Pepa aprobaron el 2026-11-21 (informado por la PM), con "10 días seguidos o más"

## Cómo se lee
- **Señal:** usuarios únicos que tocan "Quiero esta protección" ÷ usuarios únicos que vieron la oferta.
- **Umbral:** 1 %, fijado el 2026-11-21 antes de correr. No se mueve; cualquier cambio va a `corrections.md`.
- **Mínimo:** 3.000 usuarios únicos que vean la oferta antes de leer el resultado.
- **Se reportan, sin decidir:** abrió la pantalla ampliada, completó el pre-registro y aceptó la llamada.
- **Regla de decisión:** 1 % o más → `continue`; menos → `change` (oferta o monto) o `discard`.
