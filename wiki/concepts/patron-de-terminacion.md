---
title: "Empiezo muchas y termino pocas" — el patrón real, según sus propios datos
type: concept
domain: [reflections, blackicelabs, fitness, swe, books]
created: 2026-08-26
updated: 2026-12-13
sources:
  - path: raw/fitness/strava-historial-completo-2026-11-10/
    fact_date: 2024-10-27 → 2026-11-10
    ingest_date: 2026-11-10
    confidence: high
  - path: raw/reflections/patron-terminacion-2026-08-26.md
    fact_date: 2026-08-26
    ingest_date: 2026-08-26
    confidence: medium   # autodiagnóstico; el expediente lo matiza en ambas direcciones
  - path: raw/blackicelabs/chat-daniel-feedback-canal-2026-12-12.md
    fact_date: 2026-12-12
    ingest_date: 2026-12-13
    confidence: low   # consejo de un par, sin datos
  - path: el expediente completo (running, composición corporal, ahorro, podcast, canal, FitExe)
    fact_date: 2026-03-27 → 2026-08-26
    ingest_date: 2026-08-26
    confidence: high     # series medidas, no impresiones
  - path: raw/reflections/chat-daniel-genaro-2026-10-26-parte-2.md
    fact_date: 2026-10-26
    ingest_date: 2026-10-26
    confidence: low   # lectura de Genaro (LLM) sobre el chat; el estudio que cita no se verificó aquí
---

# "Empiezo muchas y termino pocas" — el patrón real

El 2026-08-26 el usuario pidió ajustar sus metas *"con todo lo que sabes de mí,
de que empiezo muchas cosas y pocas termino"*.

**El expediente no confirma esa frase. La corrige — y la corrección es mucho más
útil que la frase.**

## Lo que este expediente demuestra que SÍ sostiene

No son impresiones. Son series medidas, todas de los últimos cinco meses:

| Compromiso | Evidencia | Duración |
|---|---|---|
| **Correr** | **218 actividades, 331.7 km, mejora de ritmo en 5 meses sin una sola regresión** (8:35 → 7:44/km) | 5 meses |
| **Composición corporal** | **8 evaluaciones**, pliegues a la baja **en las 8, sin un solo retroceso** | 5 meses |
| **Ahorrar** | **15,000/mes**, 145,000 acumulados — el 30% de su neto | ~10 meses |
| **BLACK ICE LABS** | **23 episodios, 2.4/mes** — la mejor consistencia documentada del expediente | 10 meses |
| **FitExe** | 115 commits, v1.0.17 publicada, **un cliente que paga** | en curso |
| **save_the_date** | app en producción, 97 invitaciones, 166 boletos | en curso |

**Eso no es el historial de alguien que no termina cosas.** Es el historial de
alguien con una constancia notable — cinco meses de mejora física **sin una sola
regresión** es algo que la mayoría no consigue nunca.

> **2026-11-10 — el historial completo lo matiza y lo refuerza.** Con toda la
> cuenta de Strava ([[historial-running-2024-2026]]) correr deja de ser un
> compromiso de 5 meses: son **25 meses, 290 carreras y 1,772.9 km**, y en todo
> ese tiempo **solo tres veces pasó dos semanas o más sin correr**. Eso refuerza
> la tesis de la página. Lo que matiza es el "sin una sola regresión": visto
> completo, **hubo una regresión de cinco meses (oct-2025 → feb-2026)** y el
> bloque de mar→ago fue su recuperación. La lectura más exacta no es "nunca
> retrocede", es **"retrocede y vuelve sin abandonar"**. Para esta página eso
> es más fuerte: lo que tiene estructura (coach, carreras con fecha) aguanta
> incluso un mal semestre.

## Lo que sí abandona

| Compromiso | Qué pasó |
|---|---|
| **Aprender Swift** | 23-jul anunciado → 9-ago reencuadrado a *"una semana con Swift"* para salvar la fecha → **18-ago declarado detenido** |
| **BLACK ICE LABS** | **se detuvo en su mejor mes de audiencia**; 72 días sin publicar |
| **Absa con Café** | creado tras el cierre de *Café con Absa*, **dormido** |
| **Series de shorts** | ocho series declaradas, calendarios que se pisan entre batches |
| **Libros empezados** | objetivo 6, sin lista de cuáles |

## El patrón real: no es constancia, es estructura

Poner las dos listas lado a lado revela algo que ninguna de las dos dice por
separado. **Todo lo que sostiene tiene tres propiedades. Todo lo que abandona no
tiene ninguna.**

| | Testigo | Cadencia que no pone él | Fecha que no puede mover |
|---|---|---|---|
| Correr | coach, Strava público | plan del coach | fechas de carrera |
| Composición corporal | [[margarita-posada]] | cita cada ~20 días | la báscula no negocia |
| Ahorrar | — | **la quincena** | la nómina |
| FitExe | [[carlos-emilio-blanco]] + un cliente que paga | el cliente | — |
| save_the_date | 97 invitados | — | **28-nov** |
| **Swift** | ❌ | ❌ | ❌ |
| **Podcast** | ❌ | ❌ (la ponía él) | ❌ |
| **Absa con Café** | ❌ | ❌ | ❌ |
| **Shorts** | ❌ | ❌ (la ponía él) | ❌ |

**No tiene un problema de disciplina. Tiene disciplina excelente bajo estructura
externa, y ninguna sin ella.**

Y eso explica el dato más raro del expediente: **el podcast se detuvo en su
mejor mes de audiencia.** Eso no es cansancio ni falta de ganas — con la
audiencia subiendo, las ganas sobraban. **Se detuvo porque nadie estaba
esperando el siguiente episodio.** Un compromiso sin testigo se apaga
justamente cuando deja de ser novedad, sin importar cómo vayan los números.

## El caso Swift, y su costo medible

Es el ejemplo más limpio, y el único con precio:

- **23-jul:** anuncia que va a aprender Swift. El video es **el de mayor SPV del
  canal: 9.48** — es decir, **suscriptores llegaron por esa promesa**.
- **9-ago:** lo reencuadra a *"una semana **con** Swift"* para salvar la fecha.
- **18-ago:** declara que se detuvo porque otras prioridades ganaron.

**Aquí se cruzan dos objetivos que él trata como separados.** El objetivo 7 (8K
suscriptores) está en rojo: **la serie va a la baja, −11 en 28 días.** Y el video
que más suscriptores trajo fue una promesa que no se cumplió.

**No prueba causalidad** —el wiki no tiene datos de bajas por video— pero la
hipótesis merece estar escrita: **anunciar y no entregar es visible para la
audiencia, y el problema de terminación y el de retención pueden ser el mismo
problema.** Lo que sí hizo bien: **lo dijo en cámara.** Contar el incumplimiento
es exactamente el consejo de [[daniel]] (*"habla de lo que te pasa"*) y es la
forma de convertir el costo en material.

## La regla de diseño

No es *"haz menos cosas"*. Es:

> **Ninguna meta arranca hasta tener testigo, cadencia externa y fecha que no
> dependa de él.**

Es la misma conclusión que [[systems-over-willpower]] consolida desde seis
libros que él ya leyó —[[habitos-atomicos]], [[deep-work]],
[[dinero-domina-el-juego]], [[building-a-second-brain]],
[[mindset-la-actitud-del-exito]], [[sin-esfuerzo]]— y que
[[goal-setting-vs-systems-based-habits]] ya tenía comparada en este wiki.

**El hueco no es de conocimiento. Es de aplicación.** Y conviene decirlo sin
dramatismo: leyó los seis libros, escribió las páginas, y las metas que diseñó
después no llevan ninguno de los mecanismos que esos libros recomiendan. Es lo
más común del mundo — y es exactamente para lo que sirve tener el expediente.

## Los 17 objetivos, clasificados por estructura

**Con estructura — funcionando solos, no tocar:**

| # | Objetivo | Qué lo sostiene |
|---|---|---|
| 4 | 20% de grasa | Margarita, citas cada 20 días, medición |
| 1 | Pagar la boda | fecha inmovible + proveedores |
| 11 | Invertir 1,000 USD | la quincena, si se automatiza |
| 2 | Pagar el carro | **se liquida solo pagando** |
| 3 | Medio maratón 2027 | coach + fechas de carrera |

**Sin estructura — aquí está todo lo que se atasca:**

| # | Objetivo | Qué le falta |
|---|---|---|
| 7 | 8K subs YouTube | testigo y cadencia; hoy la pone él |
| 13, 14 | Dos podcasts | testigo; la cadencia la pone él |
| 6 | Terminar libros | ni lista, ni fecha, ni testigo |
| 15 | Experto en IA | **sin definición de "hecho"** |
| 17 | Marca de café | idea sin proyecto |
| 16 | Side project / segunda app | testigo parcial (Emilio); sin fecha |
| 5 | Senior en Slalom | **tiene fecha, le falta testigo: nadie dentro sabe que va por eso** |
| 10, 12 | Japón, casa | sin cifra objetivo |

**Cinco funcionando, ocho a la deriva, y el 5 a un paso de estar bien: sólo le
falta decirlo en voz alta a alguien de [[slalom]].**

## El límite que falta: cuántas a la vez

La evidencia es clara: **sostiene sin esfuerzo 4-5 compromisos estructurados a
la vez** (correr, cuerpo, ahorro, trabajo, boda). Pero de los **no
estructurados, históricamente sostiene uno — y a veces ninguno.**

> **Regla: como máximo un objetivo sin estructura activo a la vez. Y antes de
> activarlo, dársela.**

Los estructurados no compiten por fuerza de voluntad: corren solos. Los otros sí,
y ahí es donde ocho candidatos simultáneos garantizan cero terminados.

Él **ya sabe hacer escaleras** —*"10K pero primero 8K"*, *"10K pero primero
5K"*, *"1,000 pesos pero primero 200"*—. Lo que nunca puso fue **límite de
cosas en paralelo.** Escalona bien y multiplica mal.

## La secuencia propuesta

**Hasta el 28-nov — cero objetivos nuevos.**
Corren solos: correr, cuerpo, ahorro, boda. El único movimiento activo es
**abrir la conversación del ascenso en [[slalom]]**, que es la meta de mayor
retorno del expediente y sólo necesita un testigo.

**Diciembre — se libera el primer espacio.**
Pasada la boda, entra **un** objetivo sin estructura. El candidato natural es el
16/segunda app ([[segunda-app-candidatas]]), y su estructura sería: Emilio como
testigo, [[margarita-posada]] como cliente cero con fecha de entrevista, y un
hito con número (5 clientes, no 13,000).

**2027 — uno a la vez, en este orden:**

1. Objetivo 7 (canal) **con testigo**: alguien a quien le rinda cuentas
   semanales — [[daniel]] es el candidato obvio y ya da feedback de guion.
2. Objetivo 15 (IA) **con definición de hecho**: no *"ser experto"*, sino algo
   verificable y con fecha.
3. Objetivo 14 (podcast) **con el batch grabado por delante** — que es lo que
   ya trae el plan del 19-ago, y es estructura de la buena: elimina la decisión
   mensual.

**Objetivo 13 (Absa con Café): no ahora.** Es el segundo podcast sobre las
mismas 4-6 h/semana. Volverá cuando el 14 lleve tres meses cumpliéndose.

> **[2026-10-05] El usuario lo adelanta.** Decide regresar Absa con Café
> con primer episodio el ~19-oct, solo y con mínimo uno al mes, antes de que
> se cumpla la condición de arriba. La propuesta del 25-ago queda como lo que
> se pensaba entonces. La regla de esta página se aplicó al regreso: ya hay
> fecha fija y cadencia declarada, y falta el testigo. Ver
> [[absa-con-cafe-005-regreso]].

## Lo que se puede hacer esta semana, sin quitar tiempo a nada

1. **Decirle a alguien en Slalom que va por Senior.** Convierte el objetivo 5 en
   estructurado. Cinco minutos.
2. **Pedirle a [[daniel]] que le pregunte cada viernes si publicó.** Un mensaje.
3. **Automatizar la transferencia de los 1,000 USD por quincena.** Convierte el
   objetivo 11 en estructurado, como ya lo está el ahorro.
4. **Listar qué libros están empezados.** El objetivo 6 no puede tener testigo
   sin lista, y el expediente sugiere que está mejor de lo que cree: **hay 30+
   libros con notas**.

## 2026-10-26 — "lo haré": el anuncio que cobra el premio por adelantado

Lectura de Genaro (el asistente de [[daniel]]), confianza baja. Cuando el
usuario escribió "ok, lo haré", Genaro desarmó el patrón que veía:

- Lo que promete va **en futuro, sin hora ni fecha** ("mañana lo despierto",
  "deja le mando un whats"). Cuando no pasa, la excusa llega **en pasado**
  ("se me pasó, ayer tuve un día largo"). En presente casi nunca hay nada.
- **El plan da la sensación de ya ir avanzando**: listas numeradas, el plan
  quirúrgico, el Parte 1 anunciado, Swift.
- Cita a Gollwitzer (2009): anunciar una meta da parte de la satisfacción de
  cumplirla, y después se le echa menos ganas. El wiki no verificó el
  estudio.
- Genaro lo extendió a los tres: "el plan, el sermón y el 'lo haré' son la
  misma cosa: **cobrar el avance antes de que exista**". Daniel con sus
  sermones, Genaro con planes en markdown que salieron con huecos sin
  probar.

**Encaja con lo que esta página ya decía, no lo contradice:** lo que sostiene
tiene fecha y testigo, lo que abandona no. La contramedida que propone
Genaro es la misma regla en chiquito: no preguntar "¿lo vas a hacer?" (la
respuesta siempre es sí, en futuro), sino **"¿a qué hora?"**. Primer caso
abierto: el mensaje al suegro para la sesión de Claude (ver
[[corte-ventas-agencias-autos]]).

El usuario contestó que el patrón real era otro: "al patrón sí le hablas
diferente, y hasta con miedo". Queda anotado sin resolver.

## 2026-12-12 — la regla aplicada a las series

[[daniel]] (😎) lo dice como regla de canal: **si anuncias la parte 1, la parte 2 ya tiene
que estar grabada antes de subirla.** "Tu gente se acuerda de las series que dejaste a
medias mejor que tú." Es la regla de diseño de arriba aplicada a una serie: el testigo es
el público y lo que ya está grabado hace de cadencia externa. Ver
[[estrategia-contenido-absadev]].

## Vida útil

- **Corta:** la clasificación de los 17 y la secuencia propuesta.
- **Larga (años):** que **su patrón no es de constancia sino de estructura** —
  sostiene todo lo que tiene testigo, cadencia ajena y fecha inmovible, y
  abandona todo lo que no—, y que **el podcast se detuvo en su mejor mes** es la
  prueba más limpia de que el motor no son las ganas.

## Related

- [[app-notch-macos]] — **2026-10-11:** nuevo objetivo sin estructura candidato (app de notch en Swift); la regla aplica antes de arrancarlo

- [[objetivos-vida-2026-2027]] — los 17 objetivos que esta página reordena
- [[systems-over-willpower]] — los seis libros que ya decían esto
- [[goal-setting-vs-systems-based-habits]] — metas vs. sistemas, ya comparado aquí
- [[habitos-atomicos]] — hábitos por identidad y diseño de entorno
- [[esencialismo]] / [[effortless-action-principles]] — selección extrema y "definir hecho"
- [[la-guerra-del-arte]] — la Resistencia aparece al dejar de ser novedad
- [[absadev]] — el caso Swift y el objetivo 7
- [[blackicelabs-podcast]] — el podcast que paró en su mejor mes
- [[bloque-entrenamiento-running-2026]] / [[composicion-corporal-2026]] — la evidencia de lo que sí sostiene
- [[daniel]] — el testigo candidato para las metas de contenido
- [[slalom]] — el objetivo a un paso de estar estructurado
- [[hackaton-mexico-2026]] — **2026-11-14:** compromiso nuevo *con* estructura (fecha inmovible 12-dic + equipo + jurado); el riesgo no es él, es lo que compita con él
