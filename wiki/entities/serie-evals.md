---
title: Serie de 5 shorts sobre evals (propuesta)
type: entity
domain: [blackicelabs, swe]
created: 2026-12-17
updated: 2026-12-17
sources:
  - path: raw/blackicelabs/medium-ai-evals-full-course-2026-12-06.pdf
    fact_date: 2026-12-06
    ingest_date: 2026-12-17
    confidence: medium   # el contenido técnico de cada video sale de aquí
  - path: raw/blackicelabs/youtube-juanchivox-shorts-1000-vistas-2026-12-07.md
    fact_date: 2026-12-07
    ingest_date: 2026-12-17
    confidence: low      # la estructura de cada short sale de aquí, vía [[anatomia-del-short]]
---

# Serie de 5 shorts sobre evals

**Estado (2026-12-17):** propuesta, nada grabado. La pidió el usuario para acompañar
[[carrusel-ai-evals]], que sale el **18-dic-2026**. ⚠️ El usuario dijo "sábado 18", pero el 18-dic-2026
cae en **viernes**; falta confirmar el día.

*Vida del contenido:* la estructura de la serie es de **vida larga**. El calendario y las cifras de
referencia son de **vida corta**.

## Por qué así (con datos del canal, no solo del video)

1. **Journey, no tip.** En este canal el formato tip sacó **0.00** suscriptores por cada 1,000 y el de
   journey **5.49–9.48** (agosto, en [[estrategia-contenido-absadev]]). Evals contado como "5 tips de
   evals" cae en el formato que no convierte. Por eso la serie **es un experimento real**: le haces evals a
   un bot tuyo y cuentas lo que pasa.
2. **El bot: el de los RSVP de la boda.** "Taco contestando los RSVP" es una de las dos cosas que según
   Daniel pegaron (12-dic). Es vivido, el público ya lo conoce y no involucra a ningún cliente.
   ⚠️ **Falta confirmar** que existan las conversaciones guardadas. Y **ningún invitado, nombre ni recado
   sale a cuadro** (los datos de la boda son privados, ver [[boda-2026]]). Si no hay conversaciones, la
   alternativa es un bot nuevo y chico hecho para la serie. **No** la skill del trabajo, porque es del
   cliente.
3. **Las 5 se graban antes de subir la 1** (consejo 5 de [[daniel]], 12-dic, y [[patron-de-terminacion]]).
   Una serie dejada a medias cuesta más que no hacerla.
4. **Cada short se sostiene solo** (gancho → tensión → recompensa, ver [[anatomia-del-short]]). Quien
   llega a la 3 sin haber visto la 1 tiene que entenderla. La serie es la razón para **seguir**, no un
   requisito para entender.
5. **Cada uno apunta a algo.** Hoy los shorts no le mandan nada al largo (0% de impresiones, 15-oct).
   - En TikTok e IG, cada short apunta al **carrusel fijado**, el material que se guarda.
   - En YouTube, si se hace, a un **largo** que junta los 5 (ver "Pieza opcional"). Si no, al siguiente
     short.
6. **Para no devs también.** El 35% tiene 45 o más y casi nadie en TikTok programa. Cada video tiene una
   línea para quien usa ChatGPT en su negocio y no programa nada.

## Los 5 videos

Etiqueta visual fija en todos: **"EVALS 1/5"** en la esquina, misma tipografía que el carrusel. Los datos
que todavía no existen van como `[RELLENAR]` y **se llenan con lo que pase de verdad**, no se inventan.

| # | Pregunta que contesta | Gancho (0–3 s) | Tensión / bucle | Recompensa | Métrica objetivo |
|---|---|---|---|---|---|
| 1 | ¿Cómo sabes si tu IA te está mintiendo? | "El bot de mi boda le dijo a un invitado `[RELLENAR: falla real]`. Y no marcó ningún error." | Si no hubo error, ¿cómo me enteré? | Las IA fallan **en silencio**: responden bonito aunque estén mal. Para eso son los evals. Cierre: "Voy a medir mi bot en 5 videos." | % eligió verlo (≥ 52%, la referencia del canal) |
| 2 | ¿Por dónde empiezo a medir? | "Leí `[RELLENAR: N]` conversaciones de mi bot. Falla de `[RELLENAR: X]` formas." | "La #1 no me la esperaba." | Antes de medir, **lees**. Anotas cada falla en una frase, las agrupas y cuentas. | Comentarios: "¿cuál te ha hecho ChatGPT?" |
| 3 | ¿Le pido a otra IA que califique a la mía? | "No le preguntes a una IA si tu IA lo hizo bien. Todavía no." | Entonces, ¿qué uso? | La escalera: un `if` atrapa `[RELLENAR]` de las fallas gratis. El juez IA va al final, para lo que el código no puede. | Shares |
| 4 | ¿Puedo confiar en un juez IA? | "Le pedí a una IA que eligiera la mejor respuesta. Eligió la primera `[RELLENAR: N de N]` veces." | ¿Era mejor o solo era la primera? | El **sesgo de posición**: hay que voltear el orden y comparar con lo que diría una persona. | Comentarios y % eligió verlo (es el más sorprendente) |
| 5 | ¿Cómo sé si lo arreglé? | "Cambié una línea del prompt. Arregló `[RELLENAR]` y rompió `[RELLENAR]`." | ¿Qué rompió? | Siempre mide lo que arreglaste **y** lo que ya servía. El checklist completo está en el carrusel. | Follows y guardados del carrusel |

**CTA con fricción** (regla del guion): en el 5, en vez de "¿qué opinas?", preguntar *"¿Qué IA usas
todos los días que nunca has medido?"*.

**El 4 es el gancho más fuerte** y el más fácil de repetir con un modelo real: veinte pares donde las dos
respuestas dicen lo mismo, corridos en los dos órdenes (la guía reporta que un juez eligió la primera en
20 de 20). Si el resultado sale distinto, se cuenta lo que salió.

## Pieza opcional: el largo que junta los 5

"Le hice evals al bot de mi boda", de 8 a 10 minutos. Es la pieza a la que apuntarían los shorts en
YouTube, y en este canal el largo convierte unas 17 veces más que el short (15-oct). Suma horas, así que
**la decide el usuario**. Sin él, la prueba de "short → largo" de [[anatomia-del-short]] se queda pendiente.

## Calendario (propuesta)

- **Vie 18-dic** (o sáb 19, por confirmar): [[carrusel-ai-evals]] en las 3 redes. Se fija en el perfil.
- **Antes de subir la 1:** una sesión para correr el experimento y grabar los 5 (regla de grabar por lote).
- **Publicación:** lunes, miércoles y viernes, dentro del techo de 3.5 por semana. Por ejemplo, del 4 al
  13 de enero de 2027 (lun 4, mié 6, vie 8, lun 11, mié 13), para no caer en Navidad ni Año Nuevo y tener
  tiempo de grabar. Es criterio mío, no un dato de que esas fechas rindan menos.

## Cómo se lee

- Por short: "% eligió verlo" contra el **52%** de referencia y suscriptores por cada 1,000 contra **0.47**
  (shorts grabados a propósito, 15-oct). A las 48 h y a los 7 días.
- Por serie: ¿la 2–5 retienen a quien vio la 1? ¿Subieron los guardados del carrusel en la semana de la
  serie?
- Cambian el tema (evals), el formato (serie numerada) y la estructura (checklist de la anatomía) al
  mismo tiempo. Un buen resultado no dirá cuál de los tres lo causó.

## Pendiente del usuario

1. Viernes 18 o sábado 19.
2. Si hay conversaciones guardadas del bot de la boda, o se hace un bot nuevo.
3. Si se hace el largo.
4. Fechas de publicación.
