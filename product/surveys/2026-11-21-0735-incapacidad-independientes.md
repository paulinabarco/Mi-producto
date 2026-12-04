# Survey: Cuando una enfermedad o un accidente te impide trabajar

- **Opportunity:** independientes-sin-ingreso-incapacidad (product/opportunities/2026-11-10-1611-independientes-sin-ingreso-incapacidad.md)
- **Learning goals:**
  1. Cuántos independientes tuvieron en 24 meses una incapacidad de 10 días o más, por cuánto tiempo y cuánto cayó su ingreso (decide si el problema sostiene el lanzamiento y el segmento).
  2. Cómo cubrieron la diferencia y si cotizan a EPS con incapacidad (valida las creencias 3 y 4 del overview).
  3. Qué seguros voluntarios han tenido y por qué los mantienen o los cancelaron (insumo para la creencia 2).
- **Target respondents:** personas de 18 a 64 años que trabajan por su cuenta (negocio propio o prestando un servicio) y de eso sacan la mayor parte de sus ingresos.
- **Estimated length:** 3 de filtro + 10 preguntas, unos 4-5 minutos (menos si no tuvieron un episodio).

## Screening
S1. ¿Cuál de estas describe mejor cómo generas tus ingresos?
   - Tengo un negocio propio (tienda, comida, ventas, etc.)
   - Presto un servicio por mi cuenta o por plataformas (belleza, oficios, transporte, domicilios, etc.)
   - Tengo un contrato de trabajo con una empresa → termina
   - Hoy no genero ingresos → termina
S2. ¿Qué parte de tus ingresos viene de trabajar por tu cuenta?
   - Casi todo / Más de la mitad / Menos de la mitad → termina
S3. ¿En qué rango está tu edad?
   - Menos de 18 → termina / 18–24 / 25–34 / 35–44 / 45–54 / 55–64 / 65 o más → termina

## Questions
Q1. En los últimos 24 meses, ¿hubo algún periodo en el que no pudiste trabajar por una enfermedad o un accidente? [type: single choice]
   - Sí, una vez / Sí, más de una vez / No
   > Goal: 1

Q2. (Si Q1 es Sí) Pensando en la vez que fue más larga, ¿cuántos días seguidos no pudiste trabajar? [type: single choice]
   - 1 a 4 días / 5 a 9 días / 10 a 14 días / 15 a 30 días / 31 a 60 días / Más de 60 días
   > Goal: 1

Q3. (Si Q1 es Sí) En esa vez, ¿cuánto de tu ingreso normal seguiste recibiendo? [type: single choice]
   - Todo / Más de la mitad / Menos de la mitad / Nada / No sé
   > Goal: 1

Q4. (Si Q1 es Sí) ¿Lo que recibiste alcanzó para tus gastos fijos de ese mes (arriendo, servicios, cuotas)? [type: single choice]
   - Sí, completamente / Solo una parte / No, casi nada
   > Goal: 1 y 2

Q5. (Si Q1 es Sí) ¿Cómo cubriste lo que faltó? Marca todo lo que aplique. [type: multiple choice]
   - Ahorros / Ayuda de familia o amigos / Préstamo de un banco o app / Préstamo informal (gota a gota, prestamista, fiado) / Me atrasé en pagos / Vendí o empeñé algo / Un seguro o una incapacidad que me pagaron / No lo cubrí / Otro
   > Goal: 2

Q6. Hoy, ¿cotizas a salud y pensión como independiente? [type: single choice]
   - Sí, a salud y pensión / Solo a salud / Estoy como beneficiario de otra persona / No cotizo / No sé
   > Goal: 2

Q7. ¿Has pagado alguna vez de tu bolsillo un seguro voluntario (de vida, accidentes, salud, exequial u otro)? [type: single choice]
   - Sí, lo tengo hoy / Sí, pero lo cancelé o dejé de pagarlo / Nunca he pagado uno
   > Goal: 3

Q8. (Si Q7 es "lo cancelé") ¿Por qué dejaste de pagarlo? Marca todo lo que aplique. [type: multiple choice]
   - Me parecía caro / No lo usé y sentí que perdía el dinero / Un mes me quedé sin plata / No entendía bien qué cubría / Me cobraron y no me acordaba de que lo tenía / Tuve un siniestro y no me pagaron / Otro
   > Goal: 3

Q9. (Si Q1 es Sí) Cuéntanos con tus palabras: ¿qué fue lo más difícil de esos días sin poder trabajar? [type: open]
   > Goal: 1 y 2

Q10. Aproximadamente, ¿cuánto ganas en un mes normal? [type: single choice]
   - Menos de $1.000.000 / $1.000.000 a $1.750.000 / $1.750.001 a $3.000.000 / Más de $3.000.000 / Prefiero no decir
   > Goal: segmenta los resultados por ingreso (medios a bajos)

## Screening + opt-in (interview recruitment)
R1. ¿Podrías hablar por llamada o videollamada entre semana? [yes / no] → no candidato si responde que no
R2. ¿Aceptarías una conversación de 30 minutos sobre este tema? [yes / no]
R3. Si respondiste que sí, ¿cómo podemos contactarte? (celular o WhatsApp) [open, optional]

## Distribution
| Channel | Who it reaches | Approx. reach | Link |
|---|---|---|---|
| Notificación en el pago de facturas (Nequi) | Usuarios que pagan facturas en la app: el público del lanzamiento. Sobrerrepresenta a los activos y conformes con la app | unknown | {enlace con ?canal=pago-facturas} |
| Banner en servicios financieros (Nequi) | Usuarios que exploran la sección donde se hizo el experimento. Sobrerrepresenta a los curiosos | unknown | {enlace con ?canal=banner-servicios} |
| Correo a usuarios con perfil independiente (Nequi) | Usuarios que la base identifica como independientes. Sobrerrepresenta a quien abre correos | unknown | {enlace con ?canal=correo-independientes} |

- **Target n:** 400 respuestas, con al menos 30 en cada segmento que importa: dueños de negocio, prestadores de servicio, y quienes tuvieron una incapacidad de 10 días o más. Por debajo de 30 por segmento, el resultado es direccional.
- **First review:** 2026-11-30
- **Closes:** 2026-12-04, o antes si se alcanza la meta

## Notas del equipo (no van a la herramienta de encuestas)
- Invitación sugerida: "Encuesta de Nequi sobre cómo las personas que trabajan por su cuenta enfrentan imprevistos de salud". No mencionar un seguro de ingresos para no sesgar las respuestas de quien ya vio el banner.
- Confirmar con el área de datos el texto de autorización de uso de datos antes de publicar, porque R3 pide un celular de contacto.
- Una sola respuesta por persona; cada canal con su propio enlace para poder cortar el análisis por canal.
- Si a mitad de campo no se llega a 30 respuestas con incapacidad de 10 días o más, ampliar la difusión o tratar esa cifra como direccional.
