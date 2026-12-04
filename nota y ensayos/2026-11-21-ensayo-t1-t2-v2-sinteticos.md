# Ensayo 2 de T1 y T2 con personas sintéticas (pantalla versión 2)

- **Fuente:** `source: synthetic` (práctica). Seis personas simuladas distintas a las del primer ensayo. **No mueve ninguna creencia ni umbral y no se anota en el overview.**
- **Material usado:** oferta breve de T1 con "10 días seguidos o más"; pantalla ampliada de T2 versión 2; guion de 20 minutos; hoja de captura de T2 tal como está guardada.
- **Qué se corrió:** T2 completo (6 sesiones). T1 no se corrió como prueba: solo se leyó la oferta. La tasa de toque no se puede producir con personas simuladas.
- **Límite:** las seis sesiones las escribí yo, y salen de la misma fuente que el primer ensayo. Que "$500.000 es poco" aparezca otra vez no es una confirmación independiente.
- **Fecha:** 2026-11-21

## Sesiones (extractos)

**1. Lucía Cárdenas, 38, manicurista con local en Pereira.**
Oferta breve: "Diez días seguidos, ok, eso sí es bastante." Ampliada: "Quinientos mil si me quedo diez días seguidos sin poder trabajar." Pregunta: "¿Cuenta desde el primer día de incapacidad o después del décimo?" y "¿Cómo pruebo que estuve incapacitada?"

**2. Andrés Mora, 44, electricista independiente en Bogotá.**
Entiende qué cubre y quién asegura. Pregunta: "¿Quién certifica la incapacidad?" y "Si ya tengo una lesión de antes, ¿me cubre?" Sin cobro oculto ni petición de persona.

**3. Rosalba Quintero, 57, vende frutas en la plaza en Montería.**
Ampliada: "Quinientos mil si me da algo grave." No capta que son 10 días seguidos de incapacidad. "Yo no miro los movimientos de la cuenta, ¿y si me cobran y no me doy cuenta?" Pide hablar con una persona. Relee la pantalla dos veces.

**4. Jonathan Pérez, 27, repartidor en moto en Cali.**
Entiende bien. Pregunta: "Si me caigo el primer día, ¿cuenta?" y "¿Quién es Pepa?" Sin cobro oculto ni persona.

**5. Diana Salcedo, 31, diseñadora freelance en Medellín.**
Entiende bien. Dice sin que se le pregunte: "Quinientos mil es poco." Pregunta por las dos condiciones. Sobre el botón: "¿Me van a llamar o me escriben?"

**6. Gilberto Arévalo, 49, carpintero en Tunja.**
Entiende qué cubre. Pregunta: "¿Los diez días seguidos incluyen domingos?" Dice: "Lo que uno no ve se olvida, y yo no miro la cuenta." Pide una persona. Relee la pantalla.

## Hoja de captura de T2 (ensayo)

| Persona | Origen | Qué cubre | Preguntó desde qué día | Preguntó cómo reclama | Quién asegura | Cobro oculto | Pidió persona | Releyó |
|---|---|---|---|---|---|---|---|---|
| Lucía | sintética | Sí | Sí | Sí | Sí | No | No | No |
| Andrés | sintética | Sí | No | Sí | Sí | No | No | No |
| Rosalba | sintética | Parcial | No | No | Parcial | Sí | Sí | Sí |
| Jonathan | sintética | Sí | Sí | No | Parcial | No | No | No |
| Diana | sintética | Sí | Sí | Sí | Sí | No | No | No |
| Gilberto | sintética | Sí | No | No | Sí | Sí | Sí | Sí |

Totales: 5 de 6 explican qué cubre; 3 de 6 preguntan desde qué día; 3 de 6 preguntan cómo reclaman; 2 de 6 ven cobro oculto; 2 de 6 piden una persona (las mismas dos: Rosalba y Gilberto).

## Lectura contra el diseño (solo como ensayo)
- **Umbral escrito (5 de 6 explican qué cubre y desde qué día; máximo 1 de 6 cobro oculto o persona):** falla en las dos partes. "Desde qué día" no se puede explicar porque la pantalla no lo da (0 de 6, por construcción), y 2 de 6 ven cobro oculto o piden persona.
- **Lo que sí muestra:** quien menos usa la cuenta (Rosalba y Gilberto) concentra la desconfianza por el cobro y la petición de persona, igual que en el primer ensayo.
- **Lo que no muestra:** si eso pasa con clientes reales. Las 6 sesiones reales siguen siendo las que dicen algo.

## Hallazgos nuevos sobre el texto (hipótesis)
1. El botón "Quiero que me contacten cuando abra" no dice si es llamada o mensaje.
2. "10 días seguidos" no aclara si incluyen domingos o festivos.
3. Nadie pregunta por el primer día de incapacidad si la pantalla no dice desde cuándo cuenta, y eso se repite en 3 de 6.
4. El perfil con menor uso de la cuenta no ve el cobro mensual en "los movimientos de tu cuenta".
5. Una persona asume que una lesión previa no está cubierta: el texto no dice nada de eso.

## Para el siguiente paso
Si se pasa este archivo a `/analyze-solution-tests`, el resultado debe quedar como ensayo (`synthetic`): ninguna decisión de `continue`, `change` o `discard` sobre la creencia 8 sale de aquí, y el archivo de pruebas no debe llenar su sección Results con estos datos.
