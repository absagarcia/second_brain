---
title: Absa Garcia (absa.garcia)
type: entity
domain: [blackicelabs]
created: 2026-07-22
updated: 2026-12-24
sources:
  - path: raw/blackicelabs/absa-garcia-youtube-ask-studio-28d-2026-12-24.md
    fact_date: 2026-12-23
    ingest_date: 2026-12-24
    confidence: low  # síntesis y recomendaciones generadas por IA de YouTube Studio; cifras globales y por video de primera parte
  - path: conversation (sesión con el usuario, 2026-12-24)
    fact_date: 2026-12-24
    ingest_date: 2026-12-24
    confidence: high  # declaración directa: rechaza el nicho de San Gabriel y quiere forjar su propia historia
  - path: raw/fitness/strava-historial-completo-2026-11-10/
    fact_date: 2024-10-27 → 2026-11-10
    ingest_date: 2026-11-10
    confidence: high
  - path: conversation (advisor session with the user, 2026-07-22)
    fact_date: 2026-07-22
    ingest_date: 2026-07-22
    confidence: high   # first-party, the user's own accounts and intent
  - path: web search — Listen Notes / Apple Podcasts / Anchor listings
    fact_date: 2020-02 → 2023-09
    ingest_date: 2026-07-22
    confidence: medium  # third-party podcast directories, not the user's own dashboard
  - path: raw/blackicelabs/absa-garcia-youtube-28d-2026-07-21/
    fact_date: 2026-06-24 → 2026-07-21   # 28-day analytics window
    ingest_date: 2026-07-22
    confidence: high   # YouTube Studio first-party export
  - path: raw/fitness/strava-2026-03-01-a-2026-08-25/
    fact_date: 2026-03-01 → 2026-08-25
    ingest_date: 2026-08-25
    confidence: high   # datos de dispositivo (Apple Watch) vía API de Strava
  - path: raw/reflections/journal-2026-09-08.md
    fact_date: 2026-09-08
    ingest_date: 2026-09-08
    confidence: medium   # journal personal, ideas sin ejecutar todavía
  - path: raw/blackicelabs/absa-garcia-youtube-catalogo-2026-09-17/contenido-canal-pegado.md
    fact_date: 2026-09-17
    ingest_date: 2026-09-17
    confidence: medium   # export de YouTube Studio pegado por el usuario, pero incompleto (se cortó en ~90 de 141 filas)
  - path: conversation (sesión con el usuario, 2026-09-17)
    fact_date: 2026-09-17
    ingest_date: 2026-09-17
    confidence: high   # declaración directa del usuario: motivo real de la poda + bio/banner del relanzamiento
  - path: raw/blackicelabs/absa-con-cafe-episodios-2026-10-05.md
    fact_date: 2024-05-03 → 2025-12-14   # fechas de publicación de los 4 episodios
    ingest_date: 2026-10-05
    confidence: high   # dashboard propio del podcast, pegado por el usuario
  - path: conversation (decisión de regresar Absa con Café, 2026-10-05)
    fact_date: 2026-10-05
    ingest_date: 2026-10-05
    confidence: high
---

# Absa Garcia (absa.garcia)

The user's **personal / lifestyle** creator brand — the non-tech
counterpart to [[absadev]]. Same person behind both.

- Instagram: https://www.instagram.com/absa.garcia/
- YouTube: https://www.youtube.com/@absagarcia
- TikTok: https://www.tiktok.com/@absagarcia
- Twitter/X: @absa_garcia

## Positioning (stated 2026-07-22)

**Active**, but historically **diverse/unfocused** in topic. Going forward
the user wants it narrowed to **lifestyle, running, and his current life —
explicitly *not* tech.** That's the deliberate split from [[absadev]],
which owns everything dev/tech.

⚠️ **Boundary rule agreed for content routing** (matters because
[[estrategia-contenido-absadev]]'s Series 8 "Fuera del código" also
covers personal material): the dividing line is **not** "personal vs
tech" — it's **"would a dev audience care?"**

| Content | Goes to |
|---|---|
| "Por qué correr me hizo mejor programador" | [[absadev]] |
| "Cómo entrené para mi primer 10K" | absa.garcia |
| "Burnout: cómo se siente de verdad" | [[absadev]] |
| "Mi rutina de domingo" | absa.garcia |

Running **as metaphor/context for the dev life** stays on Absadev (it's
what fixes that channel's diagnosed comments leak); running **as a sport**
belongs here. Stripping all personal content out of Absadev would leave it
pure utility content and re-create the 1-comment-per-60-days problem.

### El rumbo, concretado (2026-07-22, después de ver los datos)

El "lifestyle" de arriba dejó de ser abstracto. Lo que el usuario quiere
documentar, en sus palabras, es **el año que está viviendo**:

- **-10 kg desde abril de 2026** (proceso en curso a la fecha de este
  registro).
- **Camino al medio maratón** — entrenando, aún no corrido. Carrera
  objetivo confirmada 2026-07-22: **Medio Maratón del Atlas, Guadalajara,
  domingo 6 de septiembre de 2026** (46 días / 6.6 semanas desde el
  registro).
- **Se está casando.**
- **Terminó la maestría**, lo que le libera horas por primera vez en
  mucho tiempo.

Esto no es una lista de temas, es **un arco con fecha**: estado inicial,
meta declarada y capítulos que solo tienen sentido en secuencia. Importa
estratégicamente porque es lo único planteado hasta ahora que ataca el
cuello de botella real del canal (ver datos abajo): los 446 videos
históricos están **completos en sí mismos** — se ven y no queda nada
pendiente, así que no hay razón para suscribirse. Un arco sí la da.

⚠️ **Advertencia epistémica.** No hay evidencia de que esto vaya a
funcionar. El usuario nunca ha publicado contenido en formato de arco, así
que **ningún renglón del export de 2026-07 se le parece**. Los datos
explican por qué lo viejo no creció; no predicen esto. Registrado como
apuesta declarada, no como conclusión.

**Explícitamente descartado:** encerrar el canal en San Gabriel (ver
corrección abajo). El usuario **no quiere ser recordado como "el que hace
videos del pueblo de su papá"**.

### Ideas de contenido (2026-07-22)

Sugeridas por el asesor a partir de este perfil. **Son ideas para grabar,
no un plan de publicación** — no llevan calendario ni meta de suscriptores
hasta la revisión de octubre (ver Priority).

**La columna vertebral — serie numerada "Camino a mi primer medio
maratón".** Episodios anclados a **hitos del entrenamiento que van a pasar
de todos modos**, no a fechas inventadas; así no hay calendario que
romper. La numeración no es estética: es el mecanismo que crea el "¿qué
pasa después?" que hoy no existe en el catálogo.

| Ep | Contenido | Nota |
|---|---|---|
| E0 | El antes — abril, los -10 kg | material que **ya existe** (fotos/pesos/primeras corridas) |
| E1 | "Me inscribí al Medio Maratón del Atlas" | **la fecha dicha en voz alta** = promesa pública |
| — | El primer long run que asuste (15-16 km) | |
| — | La semana que falló | el que casi nadie graba |
| — | Los tenis | formato de comparación con motivo real |
| — | "Me caso y estoy entrenando" | la colisión *es* la historia |
| — | El bajón (semana 4-5) | |
| — | El taper | bajarle cuando la cabeza pide subirle |
| — | La noche antes | 60 s, sin editar |
| — | **06-sep-2026: la carrera** | |
| — | El día después | el más importante, y el que más se deja sin grabar |

Los tres que más cargan la serie: **E0, E1 y "la noche antes"**.

> **Lente de un libro que el usuario ya leyó** (añadido 2026-07-23):
> [[de-que-hablo-cuando-hablo-de-correr]] (Murakami) es casi un manual para
> este arco. Dos ideas suyas encajan con la apuesta: **"el rival es el tú de
> ayer"** (un estándar interno, no comparativo — justo lo que da razón para
> seguir una serie numerada en vez de ver un video suelto) y **la corrida
> diaria como ritual de salud mental**. No es teoría prestada: es contenido
> running que el usuario ya subrayó. Refuerza, no origina, la decisión.

**Formato probado portado al tema nuevo.** Lo más "él" que hace son
**comparaciones** — *Flutter vs React Native* está en su top-3 de YouTube
y además lo disfruta ([[absadev]]). Eso es un dato sobre **cómo piensa**,
no sobre dev, y se porta tal cual: tenis baratos vs caros después de
-10 kg / correr en la mañana vs en la noche en Guadalajara / Strava vs
Nike Run Club vs el reloj / déficit calórico vs correr más / primer 10K vs
primer 21K. No es aprender un formato nuevo, es cambiarle el tema a uno
que ya domina.

**Los que generan conversación** (el cuello de botella de activación que
[[estrategia-contenido-absadev]] diagnosticó en el canal hermano):
"Bajé 10 kg y nadie me preguntó cómo" · "Hoy no entrené" · lo que nadie
te dice de bajar 10 kg (la ropa, la piel, la gente) · cuánto me ha costado
esto en dinero.

**Regla de captura.** Celular, mientras vive, sin producción — 20 s al
terminar la corrida, sin guion. Absadev conserva las 4-6 h/semana.
**Grabar aunque no se publique:** qué publicar es un problema de octubre;
el material del año irrepetible se pierde si no se captura ahora.

⚠️ **Riesgo físico, no de contenido.** No entrenar de más por conseguir
material. La rampa a 21K en 6.6 semanas es real. Si el cuerpo pide bajarle,
**eso es el episodio** — "el video que iba a grabar hoy no se pudo" vale
más que forzar la corrida. La cámara no debe manejar el entrenamiento.

**Ruteo (regla ya acordada — *¿le importaría a una audiencia dev?*):**
"Terminé la maestría y me sobra tiempo" → [[absadev]]. "Correr me ordenó
la cabeza para programar" → [[absadev]]. "Cómo entrené con chamba de
tiempo completo" → absa.garcia. **Maestría y trabajo no entran aquí** —
ese es el pantano temático donde el canal se perdió 9 años.

### El arco deja de ser declaración y pasa a ser dato (2026-08-25)

Hasta hoy, "el año que estoy viviendo" existía en el wiki **sólo como
intención dicha en conversación el 2026-07-22**. Con la ingesta del export
de Strava (mar → ago 2026) ese arco tiene por primera vez **evidencia
medida**: 218 actividades, 331.7 km corridos, y una mejora de ritmo medio
mensual **sin una sola regresión** (8:35/km en marzo → 7:44/km en agosto).
El detalle completo vive en [[bloque-entrenamiento-running-2026]].

Tres cosas cambian para esta página:

1. **Los dos capítulos intermedios ya ocurrieron y están documentados por
   él mismo.** La Carrera Andares Lululemon 12K (2026-07-12, 34 PRs) y la
   Carrera Dolphy 10K (2026-08-02, 27 PRs, 6:59/km). En la primera escribió
   una meta —*"espero bajar el pace 7:00 el km"*— y **la cumplió 21 días
   después**. Eso es una miniestructura de arco ya cerrada, con material
   grabable, que el canal todavía no ha usado.
2. **El desenlace tiene fecha y un problema.** Ver
   [[medio-maraton-atlas-2026]]: el objetivo escrito en Strava (sub-2h)
   está fuera de alcance por aritmética, la tirada más larga de su vida es
   de 12.02 km frente a los 21.1 de la carrera, y hay una **lesión en la
   ingle reportada el 2026-08-19**. Agosto es el peor mes del bloque en
   asistencia (9 días activos de 25).
3. **El "-10 kg" gana una fuente escrita y anterior.** El 2026-07-12 él
   mismo escribió *"desde que bajé 9.2 kilogramos"*. No contradice el -10 kg
   declarado el 22-jul: es la misma bajada en curso, diez días antes.

### El arco ya no termina el 6 de septiembre (2026-08-25, mismo día)

Horas después de la ingesta de Strava el usuario declaró una **escalera de
metas con fechas** ([[objetivos-carrera-2026-2027]]): el medio del 6-sep, un
maratón el **8-nov-2026** (que él mismo ve complicado) y el **Medio Maratón de
Guadalajara el 28-feb-2027 en 2:15**, su objetivo *"más real"* — y el único del
expediente que está dentro de su tendencia demostrada de mejora. Eso cambia la
forma del arco de esta página:

- **El medio del 6-sep deja de ser el desenlace y pasa a ser un capítulo
  intermedio.** El "arco con fecha" que justificaba la apuesta ya no cierra en
  septiembre; se extiende a un horizonte de temporadas (la brecha al sub-4h es
  de ~82 minutos sobre la proyección actual).
- **Para el canal eso es mejor noticia de lo que parece.** El problema
  diagnosticado eran 446 videos completos en sí mismos y ninguna razón para
  volver. Un objetivo a años, con carreras intermedias medibles, es más
  suscribible que uno que se agota en septiembre. Pero también **mueve el punto
  de revisión de octubre**: en octubre ya no se juzga "cómo salió el arco", sino
  "cómo va el capítulo 1 de algo largo". **Ahora ese horizonte tiene fecha
  concreta: 28-feb-2027.** El arco pasa de "termina en septiembre" a "tiene
  temporada completa", que es exactamente la forma que un canal necesita para
  que suscribirse tenga sentido.
- **Y hay material nuevo que no es deportivo.** El proceso corporal
  ([[composicion-corporal-2026]]) tiene el tipo de hecho concreto que
  [[daniel]] pidió: *perdió 10.5 kg de grasa pero la báscula sólo bajó 6.5*.
  Eso es una apertura por incidente vivido, no por explicación — la regla de
  guion del 2026-08-20.

⚠️ **La pregunta aplazada de octubre se vuelve más urgente, no menos.** Si
el running es *crónica de vida*, un 2h30 el 6 de septiembre es un capítulo
igual de bueno que un sub-2h. Si es *apuesta de retorno*, un objetivo
fallado y publicado es un riesgo que nadie ha decidido correr. **Esa
decisión ya no puede esperar a octubre: la carrera es antes.** El wiki no
la resuelve — sólo deja constancia de que el calendario se le adelantó al
punto de revisión.

## Podcasts

### Café con Absa (2020-2023) — ⛔ closed by Spotify
- Format: *"Absa García se sienta a tomar café con gente destacada de
  distintas áreas para conocer su forma de ver la vida."*
- Spanish, listed under category *Technology*.
- **27+ episodes**, Feb 2020 → **2023-09-04** (last: *"027. BlockChain no
  es solo criptomonedas"*). Irregular publication.
- **Listen Score 29 — top 10% of all podcasts.** In relative terms this
  is the best-performing asset across everything the user has built.
- Notable episodes: *"Seguidor de Hábitos"* (14 min), *"Tech-Life
  Balance"*, *"026. Celso Cardenas"* (58 min, digital-nomad interview).
  Topics ranged over habits, books, health/eating (with co-host Roberto
  Aceves), finance, blockchain.

> **Correction of an earlier inference (recorded deliberately).** On
> 2026-07-21 the advisor read the podcast's 2023 stop as the same
> inconsistency pattern documented for the YouTube channel. **That was
> wrong.** The user clarified on 2026-07-22 that **Spotify closed the
> podcast** — an external cause, not abandonment. The distinction matters:
> the one asset that reached top 10% was taken down, not dropped. The
> incorrect inference is kept here rather than silently deleted, per this
> wiki's retrospective-contamination rule.
> *(Reason for the closure: not yet known — asked, not yet answered.)*

### Absa con Café — successor, currently dormant
A **different podcast with a different name** (confirmed 2026-07-22 — not
a rename of *Café con Absa*), created after the closure. The user **wants
to revive it.**

#### Catálogo real (añadido 2026-10-05)

Fuente: `raw/blackicelabs/absa-con-cafe-episodios-2026-10-05.md` (dashboard
del podcast, pegado por el usuario). Hasta hoy el wiki sólo sabía que el show
existía; ésta es la primera vez que entra con datos.

| # | Título | Fecha | Formato | Duración | Plays & downloads | Audience |
|---|---|---|---|---|---|---|
| 001 | La gente ocupada me cae mal | 2024-05-03 | Video | 11:42 | **47** | 26 |
| 002 | Tecnológia en mi Rutina Diaria | 2024-07-31 | Audio | 21:15 | 25 | 24 |
| 003 | Mi Primera quincena... | 2024-11-06 | Video | 08:58 | 18 | 18 |
| 004 | Me perdí tratando de ser alguien que el internet quería que fuera | 2025-12-14 | Video | 02:50 | 22 | 19 |

⚠️ **Vida corta en las cifras de plays** (son acumuladas y pueden seguir
subiendo un poco). Las fechas y la cadencia son permanentes.

**Lo que dicen los datos:**
- **4 episodios en 19 meses.** Huecos entre episodios: 89 días, 98 días,
  **403 días** (003 → 004). El primero salió 242 días después del último
  episodio de *Café con Absa* (2023-09-04), lo que concuerda con "creado tras
  el cierre".
- **Dormido desde el 2025-12-14:** al 2026-10-05 lleva **295 días** sin
  publicar.
- **112 plays en total; el 001 junta el 42%.** El episodio de estreno es el
  mejor, y ninguno de los siguientes pasa de 25. No hay datos de retención.
- **Nunca tuvo una cadencia propia.** Incluso en su tramo más activo (2024)
  publicó cada ~3 meses, así que la etiqueta "dormido" describe al show
  completo, no sólo a una pausa reciente. Encaja con la fila de *Absa con
  Café* en [[patron-de-terminacion]] (sin testigo, sin cadencia externa y sin
  fecha fija).
- **El 004 salió mientras [[blackicelabs-podcast]] estaba activo**
  (2025-08-21 → 2026-06-08). Durante ese tramo los dos shows coexistieron,
  pero sólo uno tuvo cadencia.
- **El título del 004** (*"Me perdí tratando de ser alguien que el internet
  quería que fuera"*) toca de lleno el posicionamiento de relanzamiento del
  2026-09-17 (minimalismo, angustia existencial; ver abajo). Lo anoto como
  coincidencia temática sin sacar conclusiones: el export no trae el
  contenido del episodio.

#### 2026-10-05 — decisión: Absa con Café regresa

Declaración directa del usuario en conversación: **primer episodio en 2
semanas (objetivo: 2026-10-19), solo "de momento", mínimo un episodio al
mes.** Guion del regreso: [[absa-con-cafe-005-regreso]].

⚠️ **Esto revierte lo decidido el 2026-08-25** en [[patron-de-terminacion]]
(*"Objetivo 13: no ahora"*, condicionado a que [[blackicelabs-podcast]]
llevara tres meses cumpliéndose; esa condición no se cumplía al
2026-10-05). Se deja constancia de las dos decisiones sin borrar la
anterior. El usuario la tomó con la colisión de horas a la vista: dos
podcasts, la boda el 28-nov y la evaluación de ascenso en diciembre.

Lo que cambia respecto al 001-004: ahora hay **fecha fija** y **cadencia
declarada**. Testigo todavía no. El formato video permite que cada episodio
sea también un video del canal relanzado, así que una grabación alimenta
las dos superficies.

### BLACK ICE LABS — el podcast que faltaba (añadido 2026-08-10)

⚠️ **Vacío corregido, no contradicción.** Esta sección se escribió el
2026-07-22 asumiendo que el podcast era un activo del pasado a *revivir*.
El export ingerido el 2026-08-10 muestra que **[[blackicelabs-podcast]]
publicó 23 episodios entre el 2025-08-21 y el 2026-06-08** — es decir,
estuvo activo hasta **seis semanas antes** de esa conversación. La decisión
de "el podcast espera" (abajo) se tomó sin este dato sobre la mesa.
No la invalida — el argumento de sobre-extensión sigue en pie — pero cambia
lo que significa: no es *revivir* algo de 2023, es *reanudar* algo que se
detuvo hace 63 días **en su mejor momento de audiencia**.

### Coffee and Code — dev-side podcast
Separate show, *"se sienta a tomar café con gente destacada del desarrollo
de software"*, published under the user's full legal name. Being
dev-focused, it belongs on the [[absadev]] side of the split, not here —
see that page for why its interview format matters strategically.

## YouTube — datos reales (ventana 28 días, 2026-06-24 → 2026-07-21)

Fuente: export de YouTube Studio, `raw/blackicelabs/absa-garcia-youtube-28d-2026-07-21/`.
⚠️ **Vida corta** — son cifras de una ventana móvil de 28 días; el número
en sí caduca, lo que dura es el patrón que describe más abajo.

| Métrica (28 d) | Valor |
|---|---|
| Vistas | **26,293** |
| Horas de reproducción | 151.8 |
| Suscriptores **netos** | **+3** |
| Ingreso estimado | 73.81 MXN |
| Impresiones | 23,370 |
| CTR de impresiones | 4.66 % |
| Videos del catálogo con ≥1 vista | 220 de 498 |

### El hallazgo principal: tráfico sin conversión

**26,293 vistas → 3 suscriptores netos** (0.011 %). Bruto sumaron +12
suscriptores y el neto quedó en +3, o sea que hubo ~9 bajas en la misma
ventana: el canal no solo no convierte, también pierde a quien ya estaba.

Duración media de visualización: **20.8 s** sobre el total, y **9.1 s** en
los shorts. El público ve un clip y se va.

### De dónde vino todo: el Mundial 2026 en Guadalajara

27 videos publicados entre el 22-jun y el 20-jul acumulan **24,072 de las
26,293 vistas (92 %)**. Casi todo es contenido reactivo de calle sobre el
Mundial:

| Vistas | Video | Publicado |
|---:|---|---|
| 6,639 | Como celebran en México el mundial? | 25-jun |
| 2,297 | Mexico 2-0 Ecuador | 1-jul |
| 1,978 | GANÓ MÉXICO 2-0!!! Pita el claxon o algo | 1-jul |
| 1,901 | La serenata más grande de México | 26-jun |
| 1,709 | Guadalajara en días nublados… | 20-jul |
| 1,629 | Amigo reacciona al gol de México vs Chequia | 25-jun |

La curva diaria muestra el patrón completo: 4,421 vistas el 25-jun,
2,925 el 26-jun, y para el 5-jul el canal ya estaba en **12-20 vistas al
día**. El 20-jul un video nuevo levantó 1,716 y al día siguiente volvió a
18. **No hay cola larga: sin publicar, el canal es plano.**

### Shorts vs. video largo — dos audiencias distintas

| | Videos | Vistas | Horas | Retención media |
|---|---:|---:|---:|---:|
| Shorts (≤180 s) | 120 | 25,021 | 63.3 | 9.1 s |
| Largo (>180 s) | 100 | 1,116 | 88.4 | 285 s (4:45) |

Los shorts traen **22× más vistas**; el video largo genera **más horas de
reproducción con 1/22 del tráfico**. Los formatos largos que funcionan son
un nicho consistente y no-mundialista: fiestas de **San Gabriel, Jalisco**
(2025: 120 vistas / 11.9 h; 2026: 126 vistas / 13.8 h; Faustina 2025:
64 vistas / 5.0 h), con CTR de 7.7-9 %, muy por encima del 4.66 % del
canal. Público chico, real y recurrente.

### Volumen histórico vs. resultado

| Año | Videos | Vistas en esta ventana |
|---|---:|---:|
| 2017-2025 | 446 | 1,845 |
| 2026 | 52 | 24,448 |

**446 videos publicados en 9 años generan hoy en conjunto menos vistas que
un solo short del Mundial.** Es la evidencia numérica del patrón de
inconsistencia ya documentado — no es que el contenido viejo envejezca mal,
es que nunca acumuló audiencia que lo siguiera consultando.

### Lecturas para la estrategia (duraderas)

1. **El Mundial fue prestado, no ganado.** El pico vino del evento, no de
   la marca; terminó el evento y el canal regresó a su línea base. Repetir
   la fórmula requiere otro evento externo.
2. **La métrica correcta para absa.garcia no son las vistas.** Con 26k
   vistas y 3 subs, optimizar vistas ya se demostró inútil. La conversión
   a suscriptor y la retención son el cuello de botella real — el mismo
   diagnóstico de fondo que [[estrategia-contenido-absadev]] hizo para
   [[absadev]], ahora confirmado con datos en el otro canal.
3. **~~Si algo merece continuidad aquí, es San Gabriel.~~ — recomendación
   retirada el mismo día, ver corrección abajo.** El dato sigue siendo
   cierto: es el único formato con retención (4-5 min reales), CTR de
   7.7-9 % y repetición anual demostrada. La *recomendación* que derivé de
   ese dato fue mala.

   > **Corrección del asesor (2026-07-22, misma sesión).** Recomendé
   > reducir absa.garcia a las crónicas de San Gabriel porque era lo único
   > con retención en el CSV. El usuario lo rechazó por dos razones que el
   > export no podía contener: **(a) las fiestas son solo en enero**, así
   > que no es un formato sostenible sino una ventana de un mes al año, y
   > **(b) no quiere ser recordado por hacer videos del pueblo de su papá.**
   > Ambas son válidas y ninguna es discutible con datos.
   >
   > El error de método, y es el que hay que recordar: **los datos solo
   > dicen qué funcionó, no qué quiere el usuario.** Optimicé una métrica
   > sobre un catálogo histórico y le propuse encerrarse en el nicho que
   > esa métrica premiaba, sin preguntar si ese nicho era uno que él
   > hubiera elegido. Es exactamente el sesgo de "punto de vista del
   > compresor" descrito en [[second-brain-epistemic-design]], aplicado a
   > analítica en vez de a texto. Se conserva aquí en lugar de borrarse.

   Sobre el running: la señal es chica pero es **la única no prestada** de
   la ventana — 1,178 vistas en un short (#running, 10-jul) y 402 en el kit
   de carrera (11-jul), ninguno de los dos contenido de Mundial.
4. **No cambia la prioridad de los 90 días.** Confirma la sección de abajo:
   estos datos justifican dejar absa.garcia en mantenimiento, porque el
   canal no está a una publicación de despegar.

### Aún desconocido

Instagram y TikTok siguen bloqueando el acceso automatizado: **sin datos
de seguidores ni cadencia** en esas plataformas. Del canal de YouTube
falta el total absoluto de suscriptores (el export solo trae el delta de
28 días) y las fuentes de tráfico.

## Priority (2026-07-22)

At the user's sustainable budget of 4-6 h/week, running absa.garcia +
Absadev's eight series + a podcast revival in parallel is not feasible —
and that over-extension *is* the documented 9-year pattern. Agreed
sequencing: **[[absadev]] has priority for the next 90 days** (that's
where the 10k goal, the plan, and the newly broken streak live);
absa.garcia stays on no-calendar maintenance; the podcast revival waits
until the Absadev habit is locked, so a top-10% asset gets relaunched
properly rather than half-heartedly.

⚠️ **Riesgo activo, marcado el 2026-07-22:** terminó la maestría y se
liberaron horas. Ese es precisamente el momento en que el patrón de
sobre-extensión de 9 años se rearma. El tiempo libre es real; la
tentación de arrancar Absadev (8 series) + running en absa.garcia + revivir
el podcast **al mismo tiempo** también. El podcast queda fuera de este
periodo por acuerdo explícito.

### Qué significa "mantenimiento" aquí (acordado 2026-07-22)

No es abandono ni congelamiento, y **no** es la reducción a San Gabriel
que se propuso y se retiró. Es:

- **Grabar** running y boda durante los próximos ~60 días, **sin
  calendario y sin mirar analytics.** Sin meta de suscriptores, sin
  cadencia obligatoria. Se publica cuando hay algo.
- La razón es de oportunidad, no de estrategia: es un año irrepetible
  (-10 kg, primer medio maratón, boda) y **ese material solo existe si se
  graba ahora**.
- **Punto de revisión ~2026-10.** Si algo prendió, ahí se decide si se le
  pone estructura. Si no, queda el año documentado — lo cual ya era razón
  suficiente. Encaja bien con la carrera del **06-sep-2026**: se llega a
  esa revisión con el arco ya cerrado y material en mano, no con
  suposiciones.

**Pregunta deliberadamente aplazada:** ¿el running/boda es *apuesta de
retorno* (y entonces lleva meta y medición) o *crónica de vida* (y
entonces se protege explícitamente de las métricas)? El asesor la planteó
como binario a resolver de inmediato; **fue prematuro** — el usuario no
tiene cómo contestarla sin haber grabado en este formato antes. Se
contesta en la revisión de octubre, con material en mano. Lo que sí queda
registrado es que **son dos proyectos distintos y confundirlos lleva a
quedar decepcionado de ambos**: la ventana del Mundial produjo 26,293
vistas y **73.81 MXN**, así que como apuesta de retorno económico el
lifestyle en español es lento y saturado; como crónica de vida no le toca
justificarse con métricas.

## 2026-09-08 — journal: Facebook/Champions, pantalla, y la hora de pareja

Del journal personal del usuario (`raw/reflections/journal-2026-09-08.md`),
tres hilos nuevos para esta página:

**Facebook como tercera red a monetizar.** El objetivo 9 de
[[objetivos-vida-2026-2027]] ("1,000 MXN/mes de YouTube") y el trabajo activo
en TikTok ya estaban registrados; Facebook no. El usuario dice que en
Facebook "me ha ido de la verga" salvo en **contenido deportivo**, y
contempla subir el **resumen de la jornada de Champions** para ver alcance y
dinero. Es una idea sin ejecutar, sin dato de audiencia ni de monetización
en Facebook — el wiki no tenía, hasta hoy, un solo renglón sobre esa
plataforma para ninguna de las dos marcas del usuario.

**Screen time y minimalismo digital, en primera persona.** El usuario
describe el patrón que [[minimalismo-digital]] nombra desde la teoría —
scroll compulsivo nada más despertar, cero tiempo para hobbies que no sean
correr— y se pregunta si borrar las redes del iPhone (dejarlas solo en
iPad) es el primer paso. **No hay decisión tomada ni experimento en curso**;
es la primera vez que el usuario aplica ese libro a sí mismo en vez de
citarlo como fuente para el contenido.

**La hora de pareja, vista desde el calendario ya documentado.** Ver
[[sofi]] (página nueva) — la fricción que él anota entre "vida de calidad en
pareja" y el tiempo que ya le exige el contenido coincide con el
presupuesto de 4-6 h/semana que esta página y
[[estrategia-contenido-absadev]] ya marcaban como insuficiente incluso antes
de sumar esa tercera reclamación.

## Related

- [[sofi]] — su pareja, y la tensión de tiempo anotada el 2026-09-08
- [[absa-con-cafe-005-regreso]] — el guion del regreso del podcast (2026-10-05)
- [[absadev]] — the tech/dev sibling brand
- [[estrategia-contenido-absadev]] — the active strategy (Series 8
  boundary interacts with this page)
- [[bloque-entrenamiento-running-2026]] — los datos que sostienen el arco
- [[medio-maraton-atlas-2026]] — el capítulo del 6-sep (ya no el desenlace)
- [[objetivos-carrera-2026-2027]] — la escalera de metas con fechas hasta feb-2027
- [[composicion-corporal-2026]] — el proceso corporal detrás del arco
- [[de-que-hablo-cuando-hablo-de-correr]] — el marco de "competir con el de ayer"
- [[internal-scorecard]] — la meta escrita y verificada contra uno mismo
- [[objetivos-vida-2026-2027]] — el cuadro completo de metas (2026-08-25)

## 2026-09-17 — poda del catálogo: de ~498 a ~141 videos

El usuario pegó el listado de "Contenido del canal" de YouTube Studio y
declaró: **"borre videos y me quede con esto"**. El paginador del export
muestra **"1–50 de unas 141"** — es decir, el catálogo pasó de los ~498
videos contados en el análisis del 2026-07-22 a **~141**, una reducción de
más del 70%. Fuente:
`raw/blackicelabs/absa-garcia-youtube-catalogo-2026-09-17/`.

⚠️ **Dato incompleto**: el pegado se cortó por límite de caracteres del
cliente; solo se capturaron ~90 de los 141 videos restantes (los de mayor
visualización, por el orden default del filtro). No se sabe qué hay en las
filas 90-141.

**Motivo declarado por el usuario (preguntado directamente, no inferido):
alineación con el rumbo running/vida** acordado el 2026-07-22 — la poda es
la primera ejecución concreta de "quedarse con lo que representa la marca".

⚠️ **Tensión sin resolver entre el motivo declarado y lo que muestra el
listado.** De los ~90 videos capturados, la gran mayoría **no** son
running/lifestyle-actual: son crónicas de **San Gabriel, Jalisco**
(inundaciones 2019, fiestas 2017-2025) y de la vida de estudiante en el
**CETI Colomos** — exactamente el tipo de contenido que esta misma página
registra como *explícitamente descartado* el 2026-07-22 ("no quiere ser
recordado como el que hace videos del pueblo de su papá"). Además, **no
aparece ningún video del Mundial 2026** entre los capturados — el
contenido que generó el 92% de las vistas de la ventana de julio (ver
sección de arriba) no está en lo que se conservó, al menos en las filas
visibles. No se resuelve esta tensión aquí: se registra tal cual, sin
asumir que el usuario se contradice — puede ser que el criterio real de la
poda fue otro (p. ej. calidad/nostalgia/ingresos históricos) distinto al
que se declaró, o que el contenido de running/Mundial simplemente esté en
las filas 90-141 no capturadas. Pendiente de aclarar en una próxima
conversación si hace falta precisión.

**Lo que sí es un hecho verificable sin interpretación:** los videos
sobrevivientes con más ingresos históricos acumulados no son ni San Gabriel
ni running — el top es "Cómo iniciar un podcast" (112k vistas, $4,006.27
USD, la pieza con más ingresos de todo el catálogo conocido) y "SAN GABRIEL
JALISCO EL DIA DESPUES DE LAS INUNDACIONES 2019" (52k vistas, $881.70).

### Corrección del motivo real (2026-09-17, misma sesión)

La tensión de arriba se planteó preguntando al usuario "¿por qué borraste?"
con opciones que asumían que el criterio era temático (rumbo running/vida
vs. limpieza de rendimiento). El usuario eligió la opción temática, pero
al pedirle precisión el motivo real resultó ser otro, y más simple:
**"lo hago para empezar casi desde 0 sin dejar de tener videos que siguen
generando ingresos."** No es una poda por tema — es una **poda por
ingresos**: se conservó lo que sigue monetizando (de ahí que sobrevivan
San Gabriel y CETI, los históricos con más vistas/ingresos acumulados) y
se descartó el resto para poder reiniciar el canal sin cargar 9 años de
contenido disperso. Esto **resuelve** la tensión anotada arriba sin
necesidad de asumir contradicción: los sobrevivientes no representan la
marca nueva, representan el ingreso que no se quería perder al reiniciar.
Se deja la sección original sin borrar (regla de integridad temporal del
wiki) porque documenta con precisión cómo se llegó a la respuesta correcta.

## 2026-09-17 — Nuevo posicionamiento declarado (banner/bio del canal)

El mismo día, el usuario dio el texto que va a usar como presentación del
canal relanzado (bio/banner de YouTube):

> "Hola, me llamo Absa y este es un lugar donde hago vídeos sobre
> minimalismo, felicidad, productividad, la vida, running, cómo esquivar
> la angustia existencial, comer y darle demasiadas vueltas a todo,
> incluido este banner de YouTube."

Esto **amplía**, no reemplaza, el rumbo fijado el 2026-07-22
(running/medio maratón/boda como arco de vida). Temas nuevos que esta bio
introduce y que la página no tenía registrados antes: **minimalismo**
(conecta directo con [[minimalismo-digital]], que hasta el 2026-09-08 solo
se había aplicado a él mismo en el journal, nunca como tema de contenido
declarado), **felicidad**, **productividad**, y explícitamente **la
angustia existencial** como tema tratable con humor — el tono
autoconsciente del cierre ("incluido este banner de YouTube") es en sí
mismo una decisión de voz: reflexivo pero no solemne.

⚠️ **Aún no verificado con datos.** Igual que la apuesta del arco de julio,
esta bio es una declaración de intención el día del relanzamiento, no un
patrón probado — no hay todavía ningún video publicado bajo este
posicionamiento. Se registra como el estado de la apuesta al
2026-09-17, sujeto a la misma revisión de octubre ya acordada.

## 2026-08-25 — *Absa con Café* vuelve a la lista, y choca con lo decidido

[[objetivos-vida-2026-2027]] trae como objetivo 13: **"regresar el podcast de
Absa con Café (lifestyle, cotorreo)"**.

Esta página ya había registrado el 2026-07-22 que las ocho series de
[[absadev]] **más** una resurrección de podcast en paralelo no cabían en un
presupuesto de 4-6 h/semana, y que **el podcast esperaba**. Desde entonces
pasaron dos cosas: el 19-ago se reactivó [[blackicelabs-podcast]] (1
episodio/mes + ~8 clips), y ahora la lista añade **un segundo podcast**.

Serían **dos podcasts, ocho series de shorts, un bloque de running con carrera
el 6-sep, una boda el 28-nov y una evaluación de ascenso en diciembre**, sobre
las mismas 4-6 h/semana. La colisión se anota; la decisión es suya. Lo que
esta página sí sostiene desde julio: *Absa con Café* es lifestyle puro, es
decir, **la superficie donde la boda y el running ya son el contenido** — no
compite con Absadev por tema, compite por horas.

⚠️ La "pregunta deliberadamente aplazada" de julio (¿el running/boda es apuesta
de contenido o vida que se graba?) **sigue aplazada**, y el objetivo 13 la hace
más urgente, no menos.

## 2026-11-10 — el arco de running, con el historial completo

El export completo de Strava ([[historial-running-2024-2026]]) cambia el arco
que esta página planteó en julio ("camino al medio maratón"):

- **El medio maratón no era la meta pendiente del arco: ya lo había corrido.**
  El 2026-02-01 hizo 21.49 km en Anaheim, antes de que empezara el bloque.
- **El 6-sep, el día del Atlas, Strava solo registra 9.23 km a 6:49/km.** El
  "desenlace agendado" del arco quedó sin el dato que esta página esperaba; si
  corrió o no la carrera no consta ([[medio-maraton-atlas-2026]]).
- **El momento con más historia del arco llegó después**: la Adidas Splits 15K
  corrida dos veces (7:39 → 6:58/km en 11 meses) y los Relevos del Maratón de GDL
  el 8-nov a 6:36/km, con su propia frase: *"corría antes de 7:30 a 6:36 el km
  what fuck fue un chingo lo que baje mi ritmo"*. Es el tipo de hecho vivido,
  con un antes y después medido, que pide la regla de guion de
  [[estrategia-contenido-absadev]].

La pregunta aplazada de julio (¿apuesta de contenido o vida que se graba?)
sigue aplazada. Ahora al menos tiene material medido para cualquiera de las dos.

## 2026-12-24 — Snapshot Ask Studio (28 días) y rechazo definitivo a San Gabriel

Fuente: `raw/blackicelabs/absa-garcia-youtube-ask-studio-28d-2026-12-24.md` (YouTube Studio / Ask Studio, canal **Absa Garcia**, ID confirmado: `UCP7nxQxjjEv-X42z_AYNJIw`).

⚠️ **Vida corta** — ventana móvil de 28 días (~26-nov → 23-dic-2026). Las cifras caducan en la siguiente medición; el patrón estratégico y la decisión editorial de abajo son duraderos.

| Métrica (28 d) | Valor | Comparativa / nota |
|---|---|---|
| Visualizaciones | **2,336** | −46.1% vs. periodo anterior; rango habitual 5,100–10,600 |
| Tiempo de visualización | **99.6 h** | +5.6% vs. periodo anterior; rango habitual 120–160 h |
| Suscriptores (cambio neto) | **−2** | Dos ventanas seguidas en negativo (−4 anterior → −2 actual) |
| Contenido publicado | **4** | 1 Short + 3 publicaciones de comunidad; **0 videos largos** (vs. 2 Shorts previos) |
| Duración media | **3m 55s** | +36.3% |
| Visualizaciones interesadas | **1,250** | — |
| Tráfico feed de Shorts | **−83.9%** | Causa principal de la caída de vistas |
| Búsqueda de YouTube | **31.3%** | Primera fuente; +47.5% en tiempo de visualización |
| Usuarios nuevos | **71.2%** | — |
| Peso del catálogo largo de San Gabriel | **73.8% vistas / 98.7% horas** | Destacan `10E8wf89rC8` (Jose Villalvazo), `cKH1KQLo4x8` (Fiestas 2025), `ELnTwOczClA` (Fiestas 2026) |

**Estreno destacado del mes:** Short *"Recién casado y lo que más uso de la mesa de regalos es la cafetera Ninja"* (`7LuwTORMHqA`), **363 visualizaciones**, pieza #1 del canal en el periodo — primera evidencia pública en el canal de la etapa post-boda / recién casado.

### Lectura estratégica (larga duración)

- **Mismo sesgo que el 2026-07-22:** Ask Studio optimiza el catálogo histórico (y el pico estacional de búsqueda previo a las fiestas de enero) y recomienda enlazar Shorts de estilo de vida hacia *Fiestas San Gabriel 2026* (`ELnTwOczClA`), producir contenido previo a las fiestas / Festival de la Faustina y agregar rótulos con nombres locales. Es la misma trampa de "punto de vista del compresor" documentada en julio: optimiza la métrica sin preguntar qué identidad quiere construir el creador.
- **Rechazo explícito reiterado (2026-12-24):** al compartir el reporte, el usuario declara directamente: *"esto es de absa garcia, pero ya no quiero ser reconocido por san gabriel, quiero forjar mi propia historia"*. Queda fijado como regla del canal: **no enlazar Shorts nuevos a videos de San Gabriel** (para no contaminar el grafo de co-visionado) y **no producir nuevos videos de las fiestas de enero 2027** pese a la demanda estacional.
- **Por qué San Gabriel sigue dominando el 98.7% del tiempo de visualización:** con **0 videos largos nuevos** y **1 solo Short** en 28 días, el catálogo heredado (conservado el 2026-09-17 únicamente por sus ingresos pasivos) domina por pura aritmética, no porque la nueva etapa haya fracasado.
- **Huecos aún abiertos:** (1) total absoluto de suscriptores del canal, (2) cuánto ingreso mensual real genera hoy el catálogo de San Gabriel (dato necesario para decidir si mantenerlos públicos sin destacar en la portada o pasarlos a oculto/privado), y (3) si [[absa-con-cafe-005-regreso]] (grabado el 2026-10-06) se publicó efectivamente en YouTube.
