---
title: Estrategia de contenido — Absadev
type: concept
domain: [blackicelabs]
created: 2026-07-16
updated: 2026-12-24
sources:
  - path: raw/blackicelabs/youtube-ask-studio-ideas-videos-2026-12-24.md (Ask Studio / Gemini de YouTube Studio, 4 ideas de videos nuevos)
    fact_date: 2026-12-24
    ingest_date: 2026-12-24
    confidence: low   # síntesis e ideas generadas por IA de la plataforma; las referencias a comentarios de audiencia no están verificadas comentario por comentario contra raw
  - path: raw/blackicelabs/youtube-ask-studio-ingresos-nov-2026-2026-12-24.md (Ask Studio ingresos nov-2026 — primer desglose completo de monetización)
    fact_date: 2026-11-30
    ingest_date: 2026-12-24
    confidence: medium
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-24.md (Ask Studio / Gemini de YouTube Studio, "últimos 28 días" al 2026-12-23)
    fact_date: 2026-12-23
    ingest_date: 2026-12-24
    confidence: low   # interpretación y recomendaciones generadas por IA de la plataforma; cifras globales y por pieza de primera parte
  - path: raw/blackicelabs/absadev-youtube-studio-shorts-2026-12-22.md (YouTube Studio: Contenido → Shorts + Estadísticas → Shorts 28d y 90d)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/absadev-yt-report-2026-12-22.txt (yt_report.py + desglose por tipo vía YouTube Analytics API v2, 22-nov → 19-dic)
    fact_date: 2026-12-19
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones — 13 programadas + 37 publicadas — y Estadísticas → Publicaciones 24-nov → 21-dic)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md (Ask Studio / Gemini de YouTube Studio, "últimos 28 días" al 2026-12-21)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: low   # interpretación y recomendaciones generadas por IA de la plataforma; las cifras globales cuadran con la API del 21-dic
  - path: raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt (YouTube Analytics API v2, ventana 2026-11-21 → 2026-12-18)
    fact_date: 2026-12-18
    ingest_date: 2026-12-21
    confidence: high   # API de primera parte; no reporta likes ni comentarios de posts
  - path: conversation (advisor session with the user, 2026-07-16)
    fact_date: 2026-07-16
    ingest_date: 2026-07-16
    confidence: medium   # v1 strategy — a working hypothesis, not proven results
  - path: conversation (user screenshots — week 1 results of batch #1)
    fact_date: 2026-07-28
    ingest_date: 2026-07-28
    confidence: high     # first-party platform data (the reading of it is medium)
  - path: YouTube Analytics API v2 vía skills/youtube-analytics (wa-agent), ventana 2026-07-11 → 2026-08-07
    fact_date: 2026-08-07
    ingest_date: 2026-08-10
    confidence: high     # API de primera parte; n bajo por video, ver límites anotados
  - path: raw/blackicelabs/absadev-tiktok-2026-08-10/ (export nativo de TikTok Analytics, 7 CSV)
    fact_date: 2026-08-09
    ingest_date: 2026-08-10
    confidence: high     # export de primera parte; ventanas distintas por archivo, ver caveats
  - path: raw/blackicelabs/podcast-blackicelabs-2026-08-10/ (export de Spotify for Creators del podcast BLACK ICE LABS)
    fact_date: 2026-08-10
    ingest_date: 2026-08-10
    confidence: high     # export de primera parte; sin duración ni tiempo escuchado
  - path: raw/blackicelabs/youtube-newsletter-shorts-descubrimiento-2026-08-14.md
    fact_date: 2026-08-14
    ingest_date: 2026-08-14
    confidence: medium   # doctrina oficial de YouTube, parte interesada — ver [[youtube-shorts-distribucion]]
  - path: conversation (feedback de un espectador 60+ no-dev + petición de batch #7)
    fact_date: 2026-08-19
    ingest_date: 2026-08-19
    confidence: medium   # testimonio de primera mano, pero n=1 y prueba ruidosa
  - path: raw/blackicelabs/devtalles-catalogo-fernando-herrera-2026-08-25.md (catálogo de DevTalles, pegado por el usuario como banco de ideas)
    fact_date: 2026-08-25
    ingest_date: 2026-08-25
    confidence: low      # informe sintetizado, sin verificar y sin métricas — ver [[devtalles]]
  - path: conversation (usuario reporta resultados de dos TikToks, sin export de plataforma)
    fact_date: 2026-09-08
    ingest_date: 2026-09-08
    confidence: medium   # primera parte pero cifras aproximadas, sin export verificable
  - path: conversation (resumen automático del "asistente" de TikTok, pegado por el usuario)
    fact_date: 2026-09-09
    ingest_date: 2026-09-09
    confidence: medium   # automatizado, sin ventana ni fecha de corte — mismo riesgo anotado el 10-ago
  - path: YouTube Analytics API v2 vía skills/youtube-analytics (wa-agent), ventana 2026-08-10 → 2026-09-06
    fact_date: 2026-09-06
    ingest_date: 2026-09-09
    confidence: high     # API de primera parte
  - path: conversation (usuario pide batch de 7 shorts + 1 podcast sobre patrones agénticos con Claude)
    fact_date: 2026-09-09
    ingest_date: 2026-09-09
    confidence: low      # petición/diseño, no grabado ni publicado todavía
  - path: raw/blackicelabs/devtalles-269-patrones-agenticos-2026-09-10.md
    fact_date: 2026-09-10
    ingest_date: 2026-09-10
    confidence: medium   # transcripción de episodio con timestamps, sin verificar contra el original
  - path: raw/blackicelabs/joel-spolsky-things-you-should-never-do-2026-09-21.md
    fact_date: 2000
    ingest_date: 2026-09-21
    confidence: medium   # ensayo clásico de blog, casos no verificados de primera mano
  - path: raw/blackicelabs/youtube-ask-studio-feedback-2026-10-15.md (Ask Studio, la IA de YouTube Studio: diagnóstico del short /compact + lectura del canal)
    fact_date: 2026-10-15
    ingest_date: 2026-10-15
    confidence: low           # interpretación generada por IA de la plataforma, sin export ni ventana; las cifras sueltas (7,885 subs, 889K vistas, ~54 vistas, 65 s) son de primera parte
  - path: raw/blackicelabs/youtube-ask-studio-shorts-y-largos-2026-10-15.md (Ask Studio: Shorts 15-sep → 12-oct con % eligió verlo, + largos de 90 días con impresiones/CTR)
    fact_date: 2026-10-12
    ingest_date: 2026-10-15
    confidence: high          # cifras de primera parte; las vistas de los clips del 024 cuadran con la API del 07-oct (±1%)
  - path: raw/blackicelabs/youtube-ask-studio-trafico-retencion-audiencia-2026-10-15.md (Ask Studio: CTR por fuente de tráfico, Shorts→largo, retención del arranque, fechas/comentarios de shorts, audiencia 28d)
    fact_date: 2026-10-12
    ingest_date: 2026-10-15
    confidence: high          # cifras de primera parte; la descripción de "No soportarías"/"De paso te casas" es inferencia de la IA (sin transcripción) → baja
  - path: raw/blackicelabs/katie-steckly-5-habitos-contenido-2026-10-26.md
    fact_date: 2026-10-26
    ingest_date: 2026-10-26
    confidence: low   # resumen de un resumen: sin URL, sin fecha del video, comprimido por otra herramienta
  - path: raw/reflections/chat-daniel-genaro-2026-10-26-parte-2.md
    fact_date: 2026-10-26
    ingest_date: 2026-10-26
    confidence: low   # consejo de un par vía su asistente
  - path: raw/reflections/chat-daniel-genaro-export-completo-2026-10-29.md
    fact_date: 2026-10-29
    ingest_date: 2026-10-29
    confidence: low   # ensayo de un LLM "desde afuera" + opinión de Daniel; las cifras que cita (2h15/día en redes, 70 likes > un amigo, encuesta de niños) no se verificaron
  - path: raw/blackicelabs/chat-daniel-feedback-canal-2026-12-12.md
    fact_date: 2026-12-12
    ingest_date: 2026-12-13
    confidence: low   # consejo de un par (probablemente vía uno de sus asistentes, ver abajo), sin datos del canal detrás
---

# Estrategia de contenido — Absadev

Working content strategy (v1) for [[absadev]]. **Long-lived** relative to
the stats snapshot on the entity page, but still a _hypothesis to be
tested_, not a proven playbook. Confidence is `medium` on purpose: revisit
and update as real results come in.

## Constraints locked with the user (2026-07-16)

- **Language:** Spanish (LatAm).
- **Real objective:** community / enjoying it + eventual monetization
  (the 10k subs is the scoreboard, not the prize).
- **Home platform:** YouTube, with repurpose to TikTok/Reels.
- **Sustainable time:** 4-6 h/week.

## The core diagnosis (what actually held him back)

Not talent, not the algorithm. Two things, in his own words:

1. **"Nunca he sido consistente" (9 years).** This is the #1 lever.
   Consistency is the single common denominator of creators who break out.
   Everything below is designed to be _small enough to actually sustain_
   rather than impressive-but-abandoned.
2. **Conversation, not reach.** 1 comment in 60 days on TikTok despite
   34.5K views. The content doesn't invite reply. His own instinct
   (preguntas, anécdotas) is the correct cure — it just needs disciplined
   execution.

> **Two book lenses from the 2026-07-23 ingest** (outside frames, not claims
> the user has adopted them):
>
> - **[[la-guerra-del-arte]]** gives the cleanest name for lever #1: the
>   9-year "nunca he sido consistente" _is_ Pressfield's **Resistencia**, and
>   his prescription is exactly the strategy's — the professional shows up and
>   keeps working regardless of mood. Reinforces framing consistency as
>   identity ([[four-laws-of-behavior-change]]), not motivation.
> - **[[career-capital-craftsman-mindset]]** (Cal Newport) is the frame the
>   positioning already uses implicitly: "Camino a AI Engineer" / "sobrevivir
>   la chamba gringa" is career-capital content, and the craftsman mindset —
>   _get so good they can't ignore you_ — restates the strategy's own
>   retention-not-reach conclusion (from [[aarrr-growth-metrics]]).

## The monetization/community tension (named, not hidden)

Spanish + LatAm = low ad CPM (hence ~$33/mo at 7.8k subs). Honest framing:
**build community first; monetization arrives from a different door**
(own product / mini-course, dev-tool sponsorships, or converting audience
into freelance clients / mentoring), not primarily from ads. This ordering
also removes the burnout of chasing a number he can't control.

## Positioning (the lane nobody else occupies)

> A **Latino dev working in a "gringo" environment** (English,
> presentations, cultural adaptation), **documenting the Dev → AI Engineer
> path**, with **mobile apps (Flutter/Swift) as his happy place** — and
> **comparisons as his signature format.**

Flutter tutorials are a commodity. _"How it really is to work in English
as a Latino dev — the anecdotes, impostor moments, the real tiredness"_ is
rare and community-generating. His bio already says "Documentando mi camino
de Dev a AI Engineer" — the strategy is to actually exploit it.

## Content pillars

1. **🇺🇸 Anécdotas del trabajo gringo** — English at work, presenting,
   culture clash, negotiating. _The differentiator; where community lives._
2. **⚖️ Comparaciones** — his zone of genius AND a proven performer
   (Flutter vs React Native was top-3 by views and the video that felt
   most _him_). "¿Swift vale la pena en 2026?", stack showdowns, etc.
   (Fits this wiki's own `comparisons/` instinct — comparison is his form.)
3. **📱 Apps móviles / aprendiendo Swift en público** — learning-in-public,
   showing the process, not posing as an expert.
4. **⚙️ TypeScript real de trabajo** — what he actually uses (Node,
   Postgres, full-stack), not generic tutorials. His credibility base.

## Three immediate corrections

1. **Kill off-niche content** on the dev channel (e.g. the soccer/Argentina
   video). It breaks the topic signal and costs reach on _everything_ else.
2. **Engineer for comments.** Every short ends with a direct question or a
   mild hot-take that demands a reply. Then **answer every comment.**
3. **Change the metric watched.** Stop tracking views (frustrating,
   uncontrollable). Track **real conversations per video** — the only thing
   that builds community and the only thing that makes this enjoyable again.

## Cadence (built for 4-6 h/week, and for a chronic-inconsistency risk)

- **1 batch day** (e.g. Sunday): record ~3 shorts in one sitting.
- **3 shorts/week + 1 medium video (5-8 min) every 1-2 weeks.**
- Recut shorts → TikTok + Reels (one effort, three platforms).
- ⚠️ Given the 9-year inconsistency, **the real success metric for the
  first stretch is streak-kept, not views.** Better to start smaller and
  never miss than to launch big and abandon.

## First batch — week of 2026-07-16 (3 videos to start the streak)

Portfolio logic: one proven/safe, one personal/journey, one
differentiator/growth. Recorded in one batch day, published dom/mié/vie.
**Success metric for this week = shipped, not views** (habit first, given
the 9-year inconsistency).

1. **"Flutter vs React Native en 2026"** (proven anchor — was top-3 by
   views). Postura: RN gana en conseguir chamba, Flutter gana en disfrutar
   programando. Cierre: _"¿Tú por cuál te vas: chamba o gusto?"_
2. **"Amo Flutter y aun así voy a aprender Swift"** (personal / learning in
   public). Postura: Flutter resuelve el 90% multiplataforma pero no
   entiendes iOS de verdad sin tocar nativo. Cierre pide consejo a la
   comunidad (comment magnet): _"¿Ya sabes Swift? Dime UNA cosa que ojalá
   te hubieran dicho antes."_
3. **"Lo que aprendí presentando en inglés con gringos"** (differentiator —
   his unique lane). Anécdota real, en sus palabras: _"el mexicano le pone
   mucha salsa a sus tacos"_ — los latinos le ponen choro/rodeo/"con
   permiso" formal; con gringos eso se lee como inseguridad. El shift que
   hizo: ir directo (resultado primero, sin choro), no pedir permiso de
   más, y entender que **valoran que ENTREGUES, no que calientes la silla
   10 horas.** Cierre: _"¿cuál fue su choque cultural más fuerte?"_ This
   anecdote is a reusable content seed for the "trabajo gringo" pillar,
   not just this one video.

## Milestone — streak broken (2026-07-20)

After 9 years of self-described inconsistency, the user recorded the full
first batch of 3 and scheduled them (Tue 2026-07-21 / Thu 07-23 / Sat
07-25). Per [[four-laws-of-behavior-change]] (identity-based habits:
behavior → belief, proven by small repeated wins), this is the actual
milestone — not whatever these 3 videos score. **The thing to protect is
the next batch, not this one's numbers.**

## Growth diagnosis — it's a RETENTION problem, not reach (2026-07-21)

Mapping [[aarrr-growth-metrics]] onto the channel using the [[absadev]]
2026-07-16 baseline:

| Stage       | Channel                     | State                         |
| ----------- | --------------------------- | ----------------------------- |
| Acquisition | 34.5K TikTok views, 3.9K YT | ✅ not the problem            |
| Activation  | 1 comment / 60 days         | ⚠️ leaking                    |
| Retention   | +7 subs on 34.5K views      | 🔴 **where it all falls out** |
| Referral    | 147 shares                  | ✅ healthy                    |
| Revenue     | $33/mo                      | later                         |

**Conclusion: 10k subs is a retention problem.** 9 years of feeding the top
of the funnel while losing everyone at stage 3. Nobody subscribes to a
video — they subscribe to _there being a next one_. Hence named, numbered
series as the core mechanism. Math check: 7,856 → 10,000 needs ~2,144 subs;
at +7/28 days that's 25 years, so this requires a step change, not
optimization. Realistic horizon with sustained consistency: 6-12 months.

## Reference creators analyzed (2026-07-21)

Verified via web search (TikTok blocks direct fetch — profile pages return
only "Please wait…"):

- **@devcaress** — 184K followers, 3.1M likes. Mexican Senior Frontend Dev,
  Spanish. Confirmed captions show: **numbered series** ("guía para
  entrevistas… **parte 3**"), the **"Replying to @user"** comment→content
  loop, **question-titles** ("¿Qué es el event loop????"), and an
  **employability-over-tutorials** topic strategy (LinkedIn, interviews,
  remote work).
- **@pikacodes** — _(first pass 2026-07-21 was thin; expanded below on
  2026-07-21 with a second search round)_ **Ale Thomas** — 197K TikTok /
  5.7M likes, 332K Instagram, 20K Threads. **Mexican, grew up in Mexico,
  now based in NYC.** Industrial Engineer → self-taught developer, **no CS
  degree**. Developer Advocate + Web Developer at Kubeshop. Pillars:
  tech, **"coding for fun"** (known for CSS art), and **"AI for
  productivity"**. Confirmed videos: _"how I became a software engineer
  🤍🍵"_, _"Empowering Women in Tech: Journey of a Software Engineer"_.
  Identity-themed podcast appearances (_"I didn't know what I was outside
  of my job"_ on DEV; _"Diversity Dialogues in Tech"_ on CodeNewbie).
  Runs a **separate Spanish account @pikacodea**.

### The devcaress ↔ pikacodes contrast (the key insight)

The two references are **opposites, and that's why both are needed**:

|           | @devcaress                    | @pikacodes                        |
| --------- | ----------------------------- | --------------------------------- |
| Sells     | **Utility** (get the job)     | **Identity** (who you are)        |
| Format    | Tips, guides, numbered series | Journey, vulnerability, aesthetic |
| Earns you | **Saves and follows**         | **Comments and connection**       |

Absadev's existing plan (Series 1-4) is almost entirely devcaress-shaped
(utility/tips). But the diagnosed leak is **Activation/comments (1 in 60
days)** — and **people comment on feelings, not on tips.** So the
pikacodes patterns are arguably the _more urgent_ fix for this specific
funnel, and they're what serve the user's stated goal of
"comunidad / disfrutarlo". Also note pikacodes is direct proof of the
path: a Mexican who made it into the US tech scene.

**Strategic read:** do NOT compete head-on with devcaress on "how to GET
the remote job" (184K + years of head start; per
[[monopoly-vs-competition-zero-to-one]], undifferentiated competition =
no returns). The open gap: **devcaress teaches how to GET the gringo remote
job; nobody teaches how to SURVIVE it.** Same audience, next moment of
their life. That layer is Absadev's monopoly and it's lived daily.

## The four series (2026-07-21)

1. **"Sobrevivir la chamba gringa"** 🇺🇸 — the monopoly bet, 8 numbered
   episodes (frases que te hacen ver inseguro / pedir ayuda sin parecer
   incompetente / la daily en 30 seg / avisar que vas retrasado / code
   review / presentar a no-técnicos / negociar zona horaria / cuando no
   entendiste y ya preguntaste dos veces).
2. **"Camino a AI Engineer"** 🤖 — journey/retention series (Swift ep.1
   recorded; then week-1-with-Swift, AI Engineer vs ML Engineer, stack hoy
   vs necesario, la tesis, el error que costó una semana).
3. **"Comparaciones sin choro"** ⚖️ — his zone of genius (Flutter vs RN
   recorded; then maestría vs experiencia, Postgres vs Mongo, TS vs JS,
   remoto vs presencial, startup vs corporativo).
4. **"Respondiendo comentarios"** 💬 — **a mechanic, not a topic series.**
   Adopted from devcaress. Every good comment becomes the next video:
   solves the idea pipeline AND attacks the Activation leak, because people
   comment when they know they can be featured.

## Series 5-8 — the pikacodes half (identity/joy), added 2026-07-21

5. **"Cómo llegué aquí"** 🌱 — journey/identity (her signature format).
   Cómo empecé a programar / primer trabajo / cómo conseguí chamba en
   inglés / el momento en que pensé en rendirme / lo que le diría al
   Absalón de hace 5 años / **9 años haciendo contenido** (see below).
6. **"Código por gusto"** 🎨 — _coding for fun_, her joy pillar. She has
   CSS art; he has Flutter ("me mama"). App inútil pero hermosa /
   recrear una UI famosa / animaciones que se ven caras / lo que construyo
   cuando nadie me paga / mi proyecto favorito que nadie usó. **This is
   the series that delivers on the "disfrutarlo" goal**, and it's the
   opposite of the saturated employability content.
7. **"IA en mi chamba real"** 🤖 — her _AI for productivity_ pillar,
   bridges into [[absadev]]'s "Camino a AI Engineer" positioning. Cómo la
   uso de verdad / qué sí y qué nunca le delego / IA en code review / mi
   setup / el error que cometí confiándome.
8. **"Fuera del código"** 🏃 — identity beyond work (from her "I didn't
   know what I was outside of my job" theme). **Catches a neglected
   asset: the user said in the very first session that he runs (correr),
   and it had gone completely unused.** Por qué correr me hizo mejor
   programador / qué hago cuando no programo / burnout real / rutina sin
   filtro de LinkedIn.

**Weekly mix recommended from 2026-08-08 onward:** 1 utility (Series 1) +
1 identity (Series 5/8) + 1 joy or comparison (Series 6/3). Tips bring
followers; identity brings community — and community was the stated goal.

## Flagship video — "Llevo desde 2017 haciendo contenido y no lo he logrado"

Series 5, ep. 6. Scripted 2026-07-21. Judged the single most important
video for him to record this year. Slotted to replace the Sat 2026-08-08
"Replying to" slot if no strong comment arrives.

**Core arc** (all material self-reported by the user in session, nothing
invented): 9 years since 2017, still under 10k subs → for years he blamed
the algorithm/saturation → sitting with the real numbers, the answer was
that he was **never consistent** (3 videos, bad results, frustration,
disappear two months, repeat) → _"no fracasé porque el contenido fuera
malo; fracasé porque nunca le di tiempo suficiente a nada como para saber
si funcionaba"_ → this month he restarted, recording even without the
desire → closes by turning it on the viewer: _"¿de verdad fallaste, o
nunca fuiste constante el tiempo suficiente como para saberlo?"_

**Craft rules that make it work:** vulnerability **with agency**, never
complaint (a pity-party version would repel). Low energy, no viral-hook
delivery. **No subscribe CTA at all** — it would break the honesty. The
close is about the viewer, not about him, which is what makes it
shareable: every dev who abandoned a project feels named.

Directly instantiates [[four-laws-of-behavior-change]]'s identity-based
habits — he is publicly narrating the identity shift from "no soy
consistente" to someone who ships, which is exactly the mechanism Clear
describes (behavior → belief, via small repeated wins).

## Content calendar — 2026-07-28 → 2026-08-08

Batch-recorded Sunday 2026-07-26 (~2.5h, 5 videos; the 6th is deliberately
left live).

| Date      | Video                                                   | Series     |
| --------- | ------------------------------------------------------- | ---------- |
| Tue 07-28 | S1E1 — Las 3 frases que te hacen ver inseguro en inglés | 1 (launch) |
| Thu 07-30 | S2E2 — Una semana con Swift                             | 2          |
| Sat 08-01 | S3E2 — ¿Maestría o experiencia?                         | 3          |
| Tue 08-04 | S1E2 — Cómo pedir ayuda sin parecer incompetente        | 1          |
| Thu 08-06 | S1E3 — La daily: qué decir en 30 segundos               | 1          |
| Sat 08-08 | "Replying to @…" — best comment of the two weeks        | 4 (motor)  |

⚠️ **Hard date:** the Swift follow-up must land Thu 07-30. Ep.1 publishes
Thu 07-23 and the follow-up's premise is "una semana después" — slipping it
kills the promise and the retention effect. Everything else can shift.

Format rules adopted: numbered titles, per-series CTA (S1 "voy por los 8
episodios", S2 "suscríbete para ver si lo logro o me rindo", S3 "dime tu
veredicto"), one question-title per week.

**Long-form:** a single 8-12 min "Sobrevivir la chamba gringa" video,
published ~week of 2026-08-11, after the three S1 shorts have warmed the
audience and can funnel into it.

## What actually got scheduled — batch #2 (2026-07-24)

Reported by the user with a screenshot of the YouTube scheduler. **Second
week programmed** — the streak now spans two consecutive batches, which is
the real win (per the "protect the next batch" milestone above, this _is_
the next batch). His own framing: _"no son las mejores ediciones pero
quiero ir mejorando la disciplina"_ — exactly the strategy's ordering
(consistency/identity before polish; see [[four-laws-of-behavior-change]]
and [[la-guerra-del-arte]]).

Actual scheduled videos:

| Date       | Title (as published)                                                        | Series                  |
| ---------- | --------------------------------------------------------------------------- | ----------------------- |
| Mon 27 jul | "Estoy en la maestría y no sé si te la recomendaría"                        | 2 (la tesis / maestría) |
| Wed 29 jul | "Sobrevivir la Chamba Gringa #1: Deja de sonar [inseguro]" — 3 frases       | 1 (launch)              |
| Fri 31 jul | "Cómo Sobrevivir la Chamba Gringa #2: Pedir ayuda sin parecer incompetente" | 1                       |

**Deviations from the planned calendar (2026-07-28 → 08-08) — recorded, not
corrected** (temporal integrity: the plan above stays as it was written):

- **Dates shifted** to 27/29/31 jul (plan was 28/30 jul + 01 ago).
- **Order changed:** the maestría video leads instead of S1E1, and the two
  S1 episodes run back-to-back (Wed+Fri) rather than being spaced with
  other series. The launch of Series 1 ("Sobrevivir la chamba gringa" — the
  monopoly bet) went ahead as planned.
- ⚠️ **The Swift "una semana después" follow-up (S2E2) is not in this
  batch**, so the hard-date flag from the calendar section did NOT hold.
  Whether dropped on purpose or slipped is TBD with the user; the temporal
  promise of that video is now stale and would need re-framing if revived.

### Schedule note — what published vs what was scheduled

The three videos live as of 2026-07-28 are **batch #1's three** (Flutter vs RN,
Swift, and the inglés/"salsa" anecdote — the last published as _"El error de los
desarrolladores latinos al hablar inglés"_, **not** branded as "Sobrevivir la
Chamba Gringa #1"). So the batch #2 slate reported on 2026-07-24 (maestría Mon
27 jul, then S1E1 Wed 29 / S1E2 Fri 31) had **not** started publishing on the
27th as scheduled — that slot carried a batch #1 video instead. Recorded as
observed, not corrected; whether batch #2 shifted by a few days or was
re-ordered again is TBD with the user. Note also that the numbered-series
branding — the actual retention mechanic — has therefore **not been tested yet**.

## Week 1 results — batch #1 published (2026-07-28)

Full numbers on [[absadev]]'s 2026-07-28 snapshot. What they do to this
strategy:

**The diagnosis was right, and the first lever moved.** The strategy's core
claim was that the problem is **Activation/conversation, not reach** (1 comment
/ 60 days). Week 1: **~19 comments** across both platforms, 9 of them on a
single TikTok. That is the intended mechanism working — the CTA-per-video rule
plus topics people have an opinion about. Updated funnel read:

| Stage       | 2026-07-16          | 2026-07-28 (week 1)                         |
| ----------- | ------------------- | ------------------------------------------- |
| Acquisition | 34.5K TT / 3.9K YT  | 4K TT / 4.8K YT — unchanged in kind         |
| Activation  | 1 comment / 60 days | **~19 comments / 7 days** 🟢 first movement |
| Retention   | +7 subs             | +8 subs — 🔴 **still the wall**             |
| Referral    | 147 shares          | 3 shares (+50% w/w)                         |
| Revenue     | $33/mo              | $28.53/mo — ignore, as planned              |

**Retention is untouched, and that is the honest headline.** 7,861 → 10,000 needs
~2,139 subs; at +8/28 days that is **~20 years**. Unchanged conclusion: this
requires a step change (the numbered series doing their job over months), not
optimization. One week cannot show it — the series mechanic hadn't even launched
yet in this batch.

**The monopoly bet got its first evidence.** _"El error de los devs latinos al
hablar inglés"_ did **686 views vs 183/200** for the two tech videos — 3.4x, and
YouTube itself flagged it ("more views and likes than usual", ranking 4 of 10).
The differentiator pillar (🇺🇸 chamba gringa) outperformed the "proven anchor"
comparison. **Caveat before over-steering:** it published most recently and had
the strongest title/hook, so recency and craft are confounded with topic. Treat
as one supporting data point for Series 1, not as proof — and note it argues for
_more_ of Series 1, which is already what's scheduled.

> ⚠️ **Corrección registrada el 2026-08-10 — la lectura de arriba se conserva
> tal como se escribió.** Con la ventana de 14 días cumplida y medida por API,
> ese video quedó en **732 vistas y 0.00 subs netos por cada 1.000 vistas**, con
> 1 comentario. **Ganó alcance y no convirtió a nadie.**
>
> Lo que estaba mal no era el dato (las 686 vistas eran ciertas) sino **la
> métrica elegida para juzgarlo**: se leyó el 3.4x en _vistas_, que es
> _Acquisition_ — la etapa que esta misma página venía diciendo desde el 21-jul
> que **no es el problema**. El cuello de botella diagnosticado es _Retention_, y
> medido en Retention ese video es el peor de la ventana.
>
> En la misma ventana, los que sí convirtieron son los personales/journey: _"Amo
> Flutter… voy a aprender Swift"_ (211 vistas, **9.48 SPV**) y _"Ya estoy
> haciendo la tesis"_ (182 vistas, **5.49 SPV**) — un orden de magnitud menos de
> alcance y un orden de magnitud más de conversión.
>
> **Consecuencia para el batch #4** (guionizado el 29-jul, publica 11→17 ago):
> su lógica de selección _"pondera el ganador probado (chamba gringa, 3.4x en
> YouTube)"_ descansa sobre esta lectura. El batch ya está grabado y la regla del
> buffer dice no reabrir una tanda agendada — pero **la premisa quedó
> debilitada**, y conviene decidirlo explícitamente antes del batch #5 en vez de
> heredarla.
>
> ⚠️ **Límites de esta corrección:** n = 1-2 videos por categoría, por debajo del
> umbral de ~5; las ventanas se traslapan con la del 28-jul, así que no es
> medición independiente; y el video de inglés sigue teniendo el confound de
> recencia y craft ya anotado arriba. Es evidencia que **contradice** la lectura
> previa, no que la refute. Datos completos en el snapshot 2026-08-10 de
> [[absadev]].

**New: the TikTok audience appears not to be a dev audience** (co-viewed
creators are general-interest/English-learning/fintech, zero devs — see
[[absadev]]). If that holds, TikTok reach is a poor topic signal for this
channel, and the _dev × inglés_ overlap is the only place the inherited audience
and the target audience intersect. This is a **hypothesis from one screenshot**,
worth one deliberate test rather than a strategy rewrite.

**Cadence ran hotter than planned.** Actual publishing was **every 2 days**
(TikTok 21/23/25 jul, YouTube 23/25/27 — YouTube lagging TikTok by 2 days), i.e.
~3.5/week against a planned 3/week within a 4–6 h/week budget. The user
described it as "cada 3 días." Small, but the constraint that matters here is
sustainability, and per [[stress-rest-growth-equation]] the dose that produces
growth is the one that gets recovered — with a 9-year inconsistency history, the
failure mode is overshooting week 1 and vanishing in week 5. **Recommend
locking 3/week and protecting one day fully off**, rather than raising cadence
on the back of a good video.

### Cadence decided by the user — every 2 days (2026-07-28)

**Supersedes the 3/week cadence written in 2026-07-16 and my
"lock 3/week" recommendation below. Both are kept as written, not deleted.**

The user confirmed the same day: this week's videos are **already scheduled**,
and he intends to record next week's to keep publishing **~every 2 days**. So
the week-1 pace was deliberate, not drift — the earlier note that "he described
it as cada 3 días" describes his phrasing, not his intent. Target is therefore
**~3.5 videos/week**, above the 3/week the v1 strategy assumed, inside the same
4–6 h/week budget.

**What this actually changes (the arithmetic, not the philosophy):**

- A week at 2-day spacing needs **4 videos per batch day**, not 3. At 3 per
  sitting he runs dry mid-week — which is the exact shape of every past streak
  break. The batch size is the thing to raise, not the recording frequency.
- **The real protection here is that he schedules ahead**, and that is why this
  cadence is defensible for him where it wouldn't be for someone publishing
  same-day. His streak metric should be **"days of scheduled buffer"**, not
  "did I publish today." Rule of thumb: **never let the buffer drop below 3
  scheduled videos** — one bad week then costs nothing.
  ✅ **Adopted by the user, 2026-07-28** — not just recommended. This is now the
  channel's streak rule: _mínimo 3 videos programados por delante, siempre._
  It replaces "publiqué hoy" as the thing he watches, and it is the concrete
  countermeasure to the 9-year inconsistency named in the core diagnosis.
- The load that breaks this is the **batch day**, not the publishing. Per
  [[stress-rest-growth-equation]], the dose to watch is the recording session
  (a 2.5h, 5-video sitting is already near the 2-hour block ceiling that book
  gives); the risk is a missed batch cascading into a missed week, not fatigue
  from publishing.
- ⚠️ **Concern already raised and answered — recorded, not re-litigated:** I
  flagged that raising cadence after one good video is how week-5 collapses
  happen. He chose the faster pace knowingly. The mitigation above (batch of 4 +
  buffer floor of 3) is the version of his decision most likely to survive.

### What to do with this (recommendation, pending the user)

1. ~~**Keep the cadence flat, don't raise it.**~~ → **Overridden 2026-07-28** by
   the user's decision above; superseded by the batch-of-4 + buffer-floor rule.
2. **Weight Series 1 (chamba gringa)** for the next batch — the data and the
   positioning point the same way for once.
3. **Feed the comment motor:** there are now real comments to mine. Series 4
   ("Respondiendo comentarios") was blocked on having any; it isn't anymore.
   The 9-comment Swift video is the obvious first source.
4. **Track comments per video as the headline metric**, as already decided —
   this week is the first time that metric had anything in it.

## Batch #3 scheduled — the buffer rule held (2026-07-29)

Screenshot of the YouTube scheduler. **Four videos, spaced every 2 days**, which
is exactly the batch-of-4 + 2-day cadence adopted the day before — the rule was
followed on its first cycle, not a week later.

| Date  | Title (as scheduled)                                             | Len  | Series                |
| ----- | ---------------------------------------------------------------- | ---- | --------------------- |
| 3 ago | Sobrevivir la Chamba Gringa **#3**: Cómo NO alargar la daily     | 0:59 | 1                     |
| 5 ago | Aprender Swift: ¿ruta gratis o comprar un curso?                 | 1:16 | 2 (comparison-shaped) |
| 7 ago | **9 años, 0 consistencia: por qué de verdad no [lo he logrado]** | 1:03 | 5 — **flagship**      |
| 9 ago | Una semana con Swift: Hello World, Xcode, y lo que se odia       | 1:28 | 2                     |

**Four things worth recording:**

1. **Buffer at ~5 videos** (the 31 jul S1E2 plus these four), against a floor of 3. First time in the channel's recorded history that the streak is protected
   _ahead_ of itself rather than defended day-to-day.
2. **The flagship is actually scheduled.** _"9 años, 0 consistencia"_ — the video
   judged the single most important one for him to record this year (Series 5,
   ep. 6) — lands **7 ago**, close to its planned 08-08 slot. It stopped being a
   script and became a date. Its craft rules (vulnerability with agency, low
   energy, **no subscribe CTA**) are written above and should be checked against
   the final cut, since a pity-party version repels rather than connects.
3. **The stale Swift promise was re-framed, not dropped.** The 2026-07-24 entry
   flagged that the "una semana después" premise had gone stale when S2E2 missed
   its hard date. It returns as _"Una semana con Swift: Hello World, Xcode…"_ —
   a week **of using** Swift rather than a week **after** the announcement, which
   is exactly the re-framing that flag called for. Ep. 1 published 25 jul and
   this lands 9 ago (15 days), so the literal-week reading would have broken; the
   new title doesn't depend on it. Resolved.
4. **The numbered-series mechanic is now live** — "#3" in the title, with #1/#2
   publishing 29/31 jul. The retention hypothesis finally gets its first real
   test, which week 1 could not provide.

**Mix:** 1 utility (S1) + 2 journey/Swift (S2) + 1 identity (S5). Heavier on the
**pikacodes half** (journey/identity) than on utility — which is the correct
weighting for the stated goal of _comunidad_, and matches the diagnosis that
people comment on feelings, not tips.

⚠️ **The one gap: Series 4 ("Respondiendo comentarios") is still not in the
slate.** It was blocked on having comments; after week 1 it isn't — there are 9
on the Swift TikTok alone. Since _Activation_ is the only funnel stage that has
actually moved, the comment→content loop is the highest-leverage thing missing
from this batch. Candidate for batch #4 rather than a change to this one (the
buffer is the asset; don't reopen a scheduled slate).

## Batch #4 — scripted 2026-07-29, to publish 11→17 ago

Designed on request ("con todo lo que sabes de mí"), recorded in one sitting.
Selection logic: **weight the proven winner** (chamba gringa, 3.4x on YouTube),
**close the Series 4 gap** (the comment motor, unblocked by week 1's comments),
and **finally test the two series that serve the stated goal of _disfrutarlo_
and have never been tried** (8 correr, 6 código por gusto).

| Date   | Video                                                         | Series            |
| ------ | ------------------------------------------------------------- | ----------------- |
| 11 ago | Respondiendo tu comentario sobre Swift                        | **4 — the motor** |
| 13 ago | Chamba Gringa #4: avisar que vas retrasado sin sonar a excusa | 1 — the winner    |
| 15 ago | Por qué correr me hizo mejor programador                      | **8 — untested**  |
| 17 ago | Lo que construyo cuando nadie me paga (Flutter)               | **6 — untested**  |

**1 · Serie 4** — source is the **9 comments on the Swift TikTok**; pick a real
doubt or disagreement, not a compliment. Read it aloud on camera with the
handle on screen; concede the point if they're right (concession generates more
comments than being right). Close: _"si dejas un comentario así, el próximo
video es el tuyo."_ Cheapest to record, single take — its value is teaching the
audience that commenting has consequences. Directly targets the only funnel
stage that has moved.

**2 · Serie 1 #4** — same axis that already worked: latinos contextualize and
ask permission, which reads as looking for an exit; the version that works is
**estado → fecha nueva → qué necesitas, sin el porqué**, plus his proven line
_"valoran que entregues, no que calientes la silla."_ ⚠️ **Needs his real
anecdote** of a time he flagged a delay and how they reacted — deliberately
left blank rather than invented.

**3 · Serie 8 (correr)** — the asset neglected since session 1, and now it has
substance instead of vibes: it draws on [[stress-rest-growth-equation]] from the
same-day [[maximo-rendimiento]] ingest — muscle grows in recovery not in the
session, **~40% of creative ideas arrive during breaks**, a **6-minute walk**
counts, and **sleep hours 7–9 are the most potent** and the ones devs cut. Hook
is a bug solved on a run, not a health lecture. Two side benefits: it's the
**[[absa-garcia]] × dev crossover** (he's mid-training for the 6 sep medio
maratón, so the material is real and already being lived), and it's the one
video in this batch the **non-dev TikTok audience** (see [[absadev]]'s 2026-07-28
audience finding) can actually watch.

**4 · Serie 6 (código por gusto)** — screen-share something built for pleasure,
unfinished or unused, no productivity moral. The only video in the batch that
exists purely to serve the _disfrutarlo_ goal. Noted as a **diagnostic**: if
this is the one he doesn't feel like recording, that itself is data about the
goal.

**Recording notes:** 4 in one sitting, ≤2.5 h; if energy drops at 2 h, record 3
and draw on the buffer (5 scheduled). Order: Flutter first (the enjoyable one,
warms up), correr last.

⚠️ **Timing note:** the flagship _"9 años, 0 consistencia"_ publishes **7 ago**,
after this batch is recorded. It is expected to generate the most conversation of
anything on the channel, so **its best comment belongs to batch #5's Series 4
video**, not this one. Don't reopen batch #4 for it.

## New content asset — FitExe (2026-07-29)

[[fitexe]] entered the wiki as its own domain: a **real, shipping Flutter app**
(v1.0.17, 115 commits over a year, Supabase/Riverpod/AutoRoute, Firebase App
Distribution, Stripe and smartwatch work documented). This changes what the
Flutter/mobile pillars can be made of.

**Why it matters strategically:** pillars 2 and 3 (comparaciones, apps móviles)
have so far been fed by **opinion** — Flutter vs RN, ¿vale la pena Swift?
Opinions are cheap to produce and cheap to dismiss; **a production codebase is
not.** It is the closest thing he has to [[hazlo-tan-bien-que-no-puedan-ignorarte]]'s
career-capital proof: not _"creo que Flutter es mejor"_ but _"así está armada una
app que llevo un año sosteniendo."_ Same signature format (comparisons), harder
to argue with, and impossible for a tutorial channel to copy.

Angle list lives on [[fitexe]]. Best fits for this channel, in order: the
**feature-first vs. layer-first architecture tour** (comparison-shaped, his
format), **Supabase as the whole backend — qué resolvió y qué costó**, **Riverpod
vs. otras opciones** grounded in real code, **the Stripe bug** (there's a
`stripe_bug_context_export.md` in the repo — specific beats generic), the
**Strava-bridge-for-Garmin decision** (which also crosses into the running
audience of [[absa-garcia]]), and **`agents.md` — escribir docs para que los
agentes trabajen en tu repo**, which rides the _Camino a AI Engineer_ positioning
with something he actually does.

**Resolved 2026-07-29 — and it got better.** FitExe is a **partnership** with
[[carlos-emilio-blanco]], and **a gym already pays
for it** (MX$600/month, split 300/300). That adds the strongest angle of all:

> **"Tenemos un gimnasio pagándonos por nuestra app."**

This is the **pikacodes half** (identity/journey — the half the diagnosis says
generates comments) attached to a claim almost no dev channel can make. Most dev
creators teach how to code; very few can say _alguien nos paga por lo que
construimos_. And note the contrast that makes it honest rather than boastful:
MX$300/month from FitExe against **MX$28.53/month** from 9 years of YouTube —
the same person, two bets, wildly different returns. That pairs with the flagship
_"9 años, 0 consistencia"_ (7 ago) in the same register of honesty, pointing the
opposite way emotionally. Strong batch #5 candidate.

⚠️ **Constraint, narrowed:** publishing FitExe _business_ detail is a **joint
decision with Emilio**, and it involves a real customer. Architecture and stack
talk is clearly his to share. **Get Emilio's OK before naming revenue or pricing
on camera, and don't identify the gym.** The safe version keeps the whole story:
_"ya tenemos un cliente que paga"_ — no amount, no client name. And never show
`.env`, Supabase keys, or `firebase_options.dart` on screen.

Not scheduled into batch #4 — that slate is set. Candidate material for batch #5
onward, pending the ownership answer.

## Primera medición por API — ventana 11 jul → 7 ago (2026-08-10)

Primer reporte de `skills/youtube-analytics` (wa-agent) sobre la YouTube
Analytics API. Cifras completas en el snapshot 2026-08-10 de [[absadev]].

### El embudo, tercera lectura

| Etapa       | 2026-07-16         | 2026-07-28 (sem. 1)  | 2026-08-10 (28 d, API)                  |
| ----------- | ------------------ | -------------------- | --------------------------------------- |
| Acquisition | 34.5K TT / 3.9K YT | 4K TT / 4.8K YT      | 4,670 YT (+39%)                         |
| Activation  | 1 coment. / 60 d   | ~19 coment. / 7 d 🟢 | **8 coment. / 28 d** (0.4 por video) 🟡 |
| Retention   | +7 subs            | +8 subs 🔴           | **+1 neto** (17 altas, 16 bajas) 🔴🔴   |
| Referral    | 147 shares         | 3 shares             | 10 shares                               |
| Revenue     | $33/mo             | $28.53/mo            | — (se ignora, según lo acordado)        |

**Retention empeoró.** No es que no se mueva: 16 bajas contra 17 altas, y el
total del canal cayó de 7,861 a 7,850. El SPV pasó de 1.67-1.78 a **0.21**, que
ya no está cerca de las referencias de este canal sino de la de [[absa-garcia]]
(0.11). La conclusión de que esto pide **cambio de escalón, no optimización**
sigue en pie, y ahora con más margen: al ritmo de esta ventana los 2,150 subs
que faltan tardarían más de un siglo.

**Activation no consolidó.** El repunte de la semana 1 no se sostuvo al
ampliar la ventana. Sigue siendo la única etapa influenciable directamente, y
[[aarrr-growth-metrics]] la sitúa antes de Retention — así que el orden de
ataque no cambia. Refuerza que **la Serie 4 (el motor de comentarios) es lo más
urgente que falta**, ya agendada para el 11 ago en el batch #4.

### Tres cosas que la medición agrega a la estrategia

1. **El ritmo se salió del plan: 20 videos en 28 días (~5/semana)** contra los
   ~3.5/semana de la cadencia adoptada — 43% por encima, con presupuesto de 4-6
   h/semana. Es el riesgo de sobre-extensión marcado el 22-jul, ahora medido. Por
   [[stress-rest-growth-equation]], la dosis que produce crecimiento es la que se
   recupera. **Recomendación: bajar a la cadencia acordada**, que es la
   recomendación con más palanca y la que menos lo parece.
2. **La corrección del video de inglés** (arriba, junto a la lectura original):
   alcance y conversión están invertidos en esta ventana, y los videos de
   identidad/journey son los que convierten. Empuja el mix hacia la **mitad
   pikacodes** (Series 5, 8, 6, 2), que además es la que sirve al objetivo
   declarado de _comunidad / disfrutarlo_.
3. **La corrección #1 del 16-jul sigue sin aplicarse.** El contenido fuera de
   nicho continúa publicándose (Argentina-Inglaterra, dos de Xiaomi) y el de la
   garantía de Xiaomi fue **el más visto de la ventana** con 1.12 SPV: confirma
   el costo que esa corrección anticipaba — trae público que no es el del canal.

**Tráfico:** Sugeridos + Browse apenas **8.8%** (el algoritmo casi no distribuye
el canal) contra **33.4% de Búsqueda**, que es el único tráfico que se acumula y
el mejor dato del reporte. Shorts es el 46%.

⚠️ **Sigue sin responderse la pregunta de empaquetado.** Impresiones y CTR no las
expone la API; hacen falta exports de Studio. Sin ellas no se puede decir si los
videos de identidad rinden poco alcance por empaquetado o por distribución.

## El embudo, ahora en dos plataformas (export nativo de TikTok, 2026-08-10)

Mismo día, segunda fuente: los CSV de TikTok Analytics
(`raw/blackicelabs/absadev-tiktok-2026-08-10/`). Cifras completas en el snapshot
TikTok de [[absadev]]. **La tabla AARRR de arriba se conserva tal como se
escribió** — pero medía sólo YouTube, y esa era su limitación, no su error:

| Etapa       | YouTube (28 d, API)        | TikTok (export nativo)                | Lectura                      |
| ----------- | -------------------------- | ------------------------------------- | ---------------------------- |
| Acquisition | 4,670 vistas (+39%)        | **32,349 vistas** / 681 al día (+72%) | TikTok es 7× el alcance      |
| Activation  | 8 coment. / 28 d 🟡        | **39 coment. / 30 d** 🟢              | **sí consolidó — en TikTok** |
| Retention   | **+1 neto**, SPV 0.21 🔴🔴 | **+11 en 7 d**, 1.60 por 1.000 🟢     | ~7.6× mejor en TikTok        |
| Referral    | 10 shares                  | **0.69 shares/1.000 (−87%)** 🔴       | **regresión nueva**          |
| Revenue     | —                          | —                                     | se ignora, según lo acordado |

**Lo que esto cambia de verdad — el muro de _Retention_ es un muro de YouTube, no
del creador.** Misma persona, mismos videos recortados, y una plataforma sí
retiene. La lectura del 21-jul ("10k subs es un problema de retención") sigue en
pie para YouTube; lo que ya no se sostiene es leerla como un problema _del
contenido_. ⚠️ Un follow de TikTok no equivale a una suscripción de YouTube (mucha
menos fricción), así que la comparación es de dirección, no de equivalencia — pero
la diferencia es de un orden de magnitud, y **la estrategia tiene a YouTube como
plataforma casa por una decisión del 16-jul que nunca se re-examinó con datos.**
No es razón para mudarse; es razón para decidirlo explícitamente.

**Lo que corrige la lectura de _Activation_.** La conclusión de esta misma página
esta mañana fue "Activation no consolidó". Con TikTok medido: **sí consolidó, y se
quedó en TikTok** (39 comentarios en 30 días, sostenidos, contra 1 en 60 días como
línea base). Ambas lecturas son ciertas y ninguna se borra. La Serie 4 (el motor de
comentarios, agendada 11 ago) sigue siendo lo más urgente que falta, y ahora se
sabe **de dónde sacar el material**: la conversación vive en TikTok.

**Golpe directo a la apuesta de monopolio.** Los tres videos de _Chamba Gringa_
son **lo que menos alcance tiene en TikTok** (553 / 565 / 348 vistas) contra
6,601–10,072 de café/home-office/gadgets. Esto convierte el hallazgo del 28-jul
(audiencia de TikTok ≠ audiencia dev), que era hipótesis de una captura, en
**confirmación numérica**. Sumado a la corrección de esta mañana en YouTube (el
video de inglés: alcance sí, conversión 0.00), la Serie 1 lleva ya **dos
mediciones independientes que no la respaldan** — una por plataforma. La premisa
de selección del batch #4 ("pondera el ganador probado") queda más debilitada que
esta mañana. Sigue en pie no reabrir un batch grabado; **decidirlo antes del #5**
pasó de conveniente a necesario.

**La inversión alcance↔engagement se repite.** Videos nuevos y pequeños: 5–10% de
engagement; los grandes: 0.59–3%. Es el mismo patrón que la API de YouTube
encontró entre alcance y SPV, en otra plataforma y con otra métrica. Deja de ser
casualidad de n bajo, y empuja el mix hacia la **mitad pikacodes** (identidad,
Series 5/8/6) por segunda vez el mismo día.

**Regresión nueva que nadie había detectado: _Referral_.** Estaba ✅ sano con 147
shares el 16-jul; ahora **0.69 por 1.000 vistas (−87%)**, y los tres videos de
Chamba Gringa tienen **0, 0 y 0 shares**. En TikTok el share _es_ el vector de
distribución, así que esto explica parte del techo de alcance del contenido nuevo.
La regla del CTA ("termina con pregunta") produce comentarios pero no reenvíos —
son dos mecanismos distintos y sólo uno está diseñado.

**Dos cosas accionables y de vida larga** (contra las cifras, que son de vida
corta):

1. **Franja de publicación: 19:00–22:00 h** (pico ~21 h), meseta 11:00–17:00,
   valle 02:00–05:00. Dato nuevo y gratis — no cuesta ni un minuto de grabación.
2. **El motor de alcance de la cuenta es no-dev** (café, home office, gadgets).
   Tensiona la corrección #1 del 16-jul ("matar el contenido fuera de nicho"):
   en YouTube ese contenido contamina la señal, pero en TikTok **es lo único que
   trae público**. Posible resolución sin contradicción: nichos distintos por
   plataforma, o usar el catálogo no-dev como puerta de entrada al perfil — donde
   el cuello real es la conversión a perfil (**8.4 vistas de perfil por 1.000**).
   Abierto; requiere decisión del usuario, no la tomo aquí.

⚠️ **Límites:** `Content.csv` trae 15 videos seleccionados por TikTok (no el
catálogo) y con conteos de por vida; las ventanas difieren por archivo; y el pico
del 03-ago es atribuido a catálogo viejo por **inferencia**, no por dato. Ver los
caveats completos en el snapshot de [[absadev]].

## El podcast que la estrategia no sabía que existía (2026-08-10)

Tercer export del mismo día: [[blackicelabs-podcast]], **23 episodios dev entre
el 2025-08-21 y el 2026-06-08**. Esta estrategia se escribió entera sin saberlo.
Tres cosas se mueven.

**1 · El diagnóstico central necesita un matiz, no una retirada.** El pilar de
esta página es _"nunca he sido consistente" (9 años)_, tratado como identidad. Los
datos muestran **2.4 episodios/mes durante 9.5 meses sin fallar** — la mejor
consistencia documentada del usuario, y ocurrió mientras esta página lo describía
como crónicamente inconsistente. **Lo que sigue en pie:** la observación original
era sobre **YouTube**, y ahí es cierta. **Lo que se cae:** la generalización a la
persona. Importa porque el arco del flagship (_"9 años, 0 consistencia"_, publicado
el 7 ago) descansa sobre la versión generalizada. No es motivo para retirar el
video — la historia de YouTube es real y ya está publicada — pero **sí lo es para
no repetir esa frase como identidad en futuros guiones**, que es justo lo que
[[four-laws-of-behavior-change]] advierte: las identidades declaradas se cumplen,
incluidas las negativas. La lectura honesta es más útil y más vendible:
_no es que no sea constante; es que fue constante en el formato equivocado._

**2 · Existe un banco de guiones de 23 piezas, con datos de qué tema jaló.** Los
episodios cubren los mismos pilares del canal (Flutter, IA, mercado laboral, side
projects, impostor) y ya fueron pensados y dichos en voz alta. Los que mejor
rindieron confirman el pilar 2: _Flutter vs React Native_ (top-6 del podcast,
top-3 en YouTube) y _monetizar apps Flutter_ (#2). **La comparación gana en los
tres formatos que ha probado** — es la señal más transferible de todo lo ingerido
hoy. Candidatos directos a short, ya validados en otro medio:
_"La mentira del works on my phone"_ (el episodio #1, 40 plays),
_"La carrera de la rata del programador moderno"_, _"Me cansé de tomar cursos de
programación"_, _"5 ideas de side projects para pagar la renta"_.

**3 · El flagship ya se grabó una vez.** _"Yo tenía la ilusión de vivir de
YouTube"_ (28 abr 2026) es el mismo tema que _"9 años, 0 consistencia"_. Hizo
**7 plays**. No predice nada sobre el video — otro formato, otra plataforma, otro
empaquetado — pero convierte una apuesta en una **comparación medible**: cuando
el video cumpla sus 14 días, se puede contrastar la misma historia en dos medios.

### La decisión que esto abre (no la tomo aquí)

El podcast **se detuvo subiendo**: feb 66, abr 60, may 62 plays/mes — sus tres
mejores meses son los tres últimos con publicación. Cayó a 17 en junio y a **1
play en los primeros 10 días de agosto**. La causa es el paro, no un revés de
audiencia. Y el paro (8 jun) precede al arranque de la racha de shorts (16 jul):
**fue un cambio de apuesta.**

Eso choca con el acuerdo del 2026-07-22 en [[absa-garcia]] (_"el podcast espera
hasta que el hábito de Absadev esté fijo"_), que se tomó creyendo que se hablaba
de revivir algo de 2023. **El argumento de sobre-extensión sigue siendo válido** —
4-6 h/semana no dan para shorts + podcast + absa.garcia, y ese es literalmente el
patrón de 9 años. Pero el costo de esperar ya no es cero: un catálogo enfriándose
y una racha real desperdiciada.

⚠️ **Antes de decidir hace falta un dato que el export no trae:** duración de
episodio y tiempo escuchado. Sin eso no se puede comparar 469 plays de podcast
contra las vistas de un short — no son la misma unidad de atención (ver
[[blackicelabs-podcast]]). Decidir sin ese número sería repetir el error del
video de inglés: juzgar con la métrica equivocada.

## La doctrina de la plataforma entra al expediente (2026-08-14)

Newsletter oficial de YouTube sobre distribución de Shorts, ingerida como
[[youtube-shorts-distribucion]] (ahí están la advertencia epistémica y el detalle;
aquí sólo lo que le mueve a esta estrategia). Primera fuente que no es medición
del canal sino **doctrina de la plataforma** — se usa para interpretar, y donde
choque con una medición, gana la medición.

**1 · Las métricas de esta página no son las de distribución, y eso está bien
siempre que se sepa.** YouTube nombra cuatro señales de ranking — % que eligió
verlo, duración media, % promedio visto, likes/encuestas — y **no menciona
comentarios, suscriptores ni shares.** Esta estrategia decidió el 16-jul vigilar
_conversaciones por video_, y esa decisión sigue siendo correcta: el objetivo
declarado es **comunidad**, no alcance. Lo que se corrige es una expectativa
implícita que se coló en las tres lecturas del embudo — que arreglar _Activation_
acabaría empujando el alcance. Son dos circuitos distintos. **Alimentar el motor
de comentarios (Serie 4) sigue siendo lo más urgente; ya no se le puede pedir que
además destape la distribución.**

**2 · La cadencia: tercer apoyo independiente para bajarla.** _"No hay una
cadencia mínima… identifica qué es lo mejor para tu audiencia y tu bienestar."_
Es la plataforma desmintiendo la premisa que llevó el ritmo a 5/semana (43% sobre
lo acordado). Con [[stress-rest-growth-equation]] y la medición del 10-ago, son
tres fuentes independientes apuntando a **volver a ~3.5/semana**. Es la
recomendación con más palanca del expediente y la que menos lo parece.

**3 · La corrección #1 gana un mecanismo, no sólo un argumento.** "No me interesa"
e ignorar son señales negativas nombradas, y la personalización va por _temas que
ve el usuario_. Publicar Xiaomi/fútbol entrena a YouTube a mandar ese público al
canal, y ese público **salta** los Shorts de Flutter — lo que según la doctrina
degrada el posicionamiento de los Shorts de Flutter. La corrección lleva un mes
sin aplicarse; ahora tiene causa declarada por la plataforma, no sólo criterio
editorial.

**4 · El techo de la Serie 1 es de tamaño de mercado, no de ejecución.** _Interés
en el tema_ y _competencia_ son factores externos declarados. El pool mundial de
"cómo sobrevivir la chamba gringa" es pequeño — que es literalmente la apuesta de
monopolio, con su costo conocido ([[monopoly-vs-competition-zero-to-one]]). **No
se rompe con mejor empaquetado.** La decisión pendiente antes del batch #5 (¿seguir
ponderando la Serie 1?) debe tomarse con esto encima: es la tercera señal en cinco
días que no la respalda, y ahora se sabe _por qué_ el techo está donde está.

**5 · Cambio concreto de títulos — el único accionable gratis.** El canal es de
**Búsqueda (33.4%)**, no de Exploración (8.8%), y en Búsqueda YouTube posiciona
por coincidencia de metadatos. _"Sobrevivir la Chamba Gringa #3: Cómo NO alargar
la daily"_ no coincide con ninguna búsqueda real; el número de serie sirve a la
retención, no al 33.4%. **Propuesta: consulta buscable al principio, número de
serie al final** — _"¿Cómo acortar la daily sin sonar grosero? | Chamba Gringa
#3"_. Conserva el mecanismo de serie y recupera el tráfico que sí se acumula.
Cuesta cero minutos de grabación, como la franja horaria de TikTok.

**6 · Un miedo menos para el largo, pero la decisión del podcast no cambia.**
_"Los Shorts no perjudican las recomendaciones de videos largos."_ Despeja el
video largo de 8-12 min y quita un obstáculo imaginario a [[blackicelabs-podcast]]
— pero el argumento real contra reanudarlo era de **horas**, no de algoritmo, y
ese sigue intacto.

⚠️ **Y sube la urgencia del export de Studio.** Que el _% que eligió verlo_ sea
señal de ranking confirmada convierte impresiones/CTR en el dato que separa
"falla por empaquetado" de "falla por distribución" — la pregunta abierta desde
el 10-ago.

### La variante para vídeos largos, el mismo día

El usuario aportó después el **texto equivalente para vídeos largos**, ingerido
como [[shorts-vs-video-largo-doctrina-youtube]] (los seis puntos de arriba salen
del texto de **Shorts**, que es lo que el canal publica hoy). Tres ajustes:

**a · La corrección #1 gana un segundo mecanismo, y más caro de deshacer.** En
largos, YouTube nombra como señal de personalización _"los vídeos que suelen
verse seguidos"_ — **el grafo de co-visionado**. El wiki ya sabe en qué
vecindario está el canal, y es el equivocado: la captura del 28-jul de creadores
co-vistos en TikTok no tiene **un solo dev**. El punto 3 de arriba decía que el
contenido fuera de nicho trae público ajeno; esto agrega que además **coloca al
canal en un vecindario del que después hay que salir**, y eso aplica al catálogo
de 898 vídeos ya publicado, no sólo a lo que venga. **Nueva petición de dato,
gratis:** Studio → _Audiencia_ → "otros vídeos y canales que ve tu público" es el
análogo de esa captura de TikTok, y convierte la inferencia en medición propia.

**b · El techo de la Serie 1 no se esquiva pasando a largo.** _Interés en el
tema_, _competencia_ y _estacionalidad_ están **idénticos** en los dos textos. El
largo de 8-12 min de _Sobrevivir la chamba gringa_ enfrenta el mismo pool
pequeño; cambiar de formato no cambia el tamaño del mercado.

**c · Alcance más estrecho del punto 2 (cadencia).** _"No hay cadencia mínima"_
aparece **sólo** en el texto de Shorts; el de largos no trae esa sección. Como el
100% de lo que publica hoy son shorts, la recomendación de volver a ~3.5/semana
**se sostiene igual** — pero su base es un texto, no dos, y así queda anotado.

⚠️ Y una **hipótesis registrada sin adoptar**: el tiempo dedicado _a un canal_ es
señal de personalización en largos y desaparece de la lista de Shorts, lo que
sugeriría que los shorts construyen afinidad de **tema** y el largo afinidad de
**canal** — una explicación mecánica del SPV 0.21. Es inferencia mía sobre una
diferencia de redacción entre dos textos ya demostradamente descuidados, y tiene
una rival más simple (TikTok retiene 7.6× mejor con los **mismos** vídeos, lo que
apunta a la plataforma y no al formato). Razonamiento completo y razones para
desconfiar en [[shorts-vs-video-largo-doctrina-youtube]]. **No cambia ninguna
decisión hoy**; si sobreviviera, ascendería el vídeo largo y
[[blackicelabs-podcast]] de "otro formato" a "el único vehículo de afinidad de
canal" — sin tocar el problema real, que son las 4-6 h/semana.

## Batch #5 — el primer batch que no eligió el usuario (2026-08-16)

**Programado y confirmado por el usuario el 2026-08-16.** Siete shorts, 18 ago →
1 sep, mar/jue/sáb. Es el batch más grande de la historia registrada del canal, y
el único cuyo origen no es una sesión de estrategia.

**De dónde salió:** _"un seguidor de Insta me mandó estos videos"_ — siete
preguntas sobre cómo conseguir trabajo como dev, llegadas por DM sin que el
usuario las pidiera. **Desplazó al batch planificado, que no llegó a grabarse.**

| Fecha      | Video (pregunta del seguidor)                        | Hora  |
| ---------- | ---------------------------------------------------- | ----- |
| mar 18 ago | ¿Qué debe tener un CV para que un reclutador lo lea? | 21:00 |
| jue 20 ago | ¿En qué plataformas se consigue chamba de dev?       | 21:00 |
| sáb 22 ago | Aplico y nadie me responde: qué cambiar              | 20:00 |
| mar 25 ago | ¿Qué proyectos poner en el portafolio?               | 21:00 |
| jue 27 ago | ¿Directo a la empresa o al recruiter por LinkedIn?   | 21:00 |
| sáb 29 ago | ¿Cómo saber si una vacante vale la pena?             | 20:00 |
| mar 01 sep | ¿Qué habilidades están pidiendo las empresas?        | 21:00 |

Serie: _"Conseguir Chamba Dev #1–7"_, CTA de serie _"voy por las 7"_.

> **Primer resultado, 2026-09-09 (resumen automático de TikTok, sin fecha de
> ventana):** el ep. 7 (_"¿Qué habilidades están pidiendo las empresas?"_, 01-sep)
> hizo 18,267 vistas, **1,171 likes (6.4%, la tasa más alta medida en esta página
> hasta hoy)**, 12 comentarios, 17 shares. Es el primer número real de todo el
> batch #5 — hasta ahora esta sección solo tenía la hipótesis y el origen (el DM).
> Detalle y caveats en [[absadev]].

**Lo que de verdad cambia, en orden de importancia:**

1. **La Serie 4 disparó sola, y por el lado correcto.** La página lleva marcando
   desde el 29-jul que el motor de comentarios (comentario → siguiente video) es
   _lo más urgente que falta_, y desde el 10-ago que es la única etapa del embudo
   influenciable. Aquí no se ejecutó el mecanismo: **el mecanismo ocurrió sin que
   lo ejecutaran**. La audiencia mandó la agenda. Es la primera evidencia de que
   la corrección #2 (_engineer for comments_) produce algo más que comentarios —
   produce entrada de temas.

2. **Ocurrió en Instagram, la plataforma de la que el wiki no tiene un solo
   dato.** [[absadev]] no menciona Instagram ni una vez en 430 líneas: hay
   snapshot de YouTube por API y export nativo de TikTok, y cero de Reels. La
   plataforma sin medición es la que produjo el primer inbound real. **Hueco de
   medición nuevo y nombrado**, no resuelto.

3. **Sale del techo de la Serie 1 sin tener que decidir nada.** La Serie 1
   (chamba gringa) acumula tres señales independientes en contra: conversión 0.00
   del video de inglés (10-ago), audiencia no-dev en TikTok (10-ago), e _interés
   en el tema / competencia_ como techo declarado por YouTube (14-ago). Este
   batch **no la incluye**. "Cómo conseguir trabajo como dev" tiene un pool de
   búsqueda mucho mayor dentro del mismo nicho. La decisión que la página venía
   aplazando (_¿reponderar la Serie 1?_) quedó tomada por accidente, en la
   dirección que los datos ya apuntaban.

4. **La cadencia vuelve a la acordada.** mar/jue/sáb = 3/semana, contra los ~3.5
   medidos por API (43% por encima). Primera vez que la recomendación del 10-ago
   se aplica a un slate real.

5. **Los títulos aplican la corrección de búsqueda del 14-ago** — consulta
   buscable delante, número de serie detrás. Con una ventaja que no se había
   dado antes: las preguntas venían **ya redactadas por un humano que busca**,
   no inventadas por el creador.

**⚠️ Regla rota a propósito, con prueba falsable.** El formato adoptado el
28-jul dice _"un título-pregunta por semana"_; aquí los siete lo son. Se rompe
porque la corrección del 14-ago (canal de Búsqueda 33.4% vs Exploración 8.8%) es
posterior y de mecanismo más fuerte. **Condición de refutación registrada:** si
el CTR de estos siete no supera la línea base del canal, la regla vieja tenía
razón y hay que reescribir títulos — no dejarlo a interpretación después.

**Cambio de diseño: dos CTA por video, no uno.** El hallazgo del 10-ago fue que
la regla del CTA-pregunta produce comentarios pero **no** reenvíos (Referral
−87%, tres videos de Chamba Gringa con 0 shares), y que son dos mecanismos
distintos con sólo uno diseñado. Cada descripción de este batch lleva un cierre
de comentario **y** un cierre de share explícito (_"mándaselo a quien lleva meses
aplicando sin respuesta"_). Primer intento deliberado de atacar Referral.

**⚠️ Franja de publicación: extrapolada, no medida.** 19:00–22:00 con pico ~21 h
sale del export nativo de **TikTok**. Se aplicó a YouTube e Instagram porque es
el único dato de horario que existe; no hay medición propia de ninguna de las
dos. Sábados a las 20:00 por la meseta de fin de semana — también inferencia.

**Lo que este batch no toca:** el muro de retención de YouTube (SPV 0.21) sigue
intacto — esto ataca _Activation_ y _Referral_, no _Retention_. Y el export de
Studio con impresiones/CTR sigue **abierto desde el 10-ago**; sin él, cuando
estos siete den resultado no se podrá separar "falla por empaquetado" de "falla
por distribución" — y con siete títulos nuevos de búsqueda, es justo la ventana
en la que ese dato más valía.

## Batch grabado 2026-08-18 — 5 shorts, y la promesa de Swift se declara detenida

**Hecho reportado por el usuario el 2026-08-18:** grabó cinco videos
(`el trabajo que no queria`, `medio maraton`, `presentar en chamba grina`,
`PYTHON VS NODE`, `un mes con swift`) y pidió títulos, descripciones, tags y
captions. **El copy vive fuera del wiki**; aquí queda el hecho y sus
consecuencias.

| Video                      | Serie                          | Nota                                          |
| -------------------------- | ------------------------------ | --------------------------------------------- |
| El trabajo que no quería   | 5 — Cómo llegué aquí           | mitad pikacodes (identidad)                   |
| Medio maratón              | 8 — correr                     | crossover con [[absa-garcia]] (carrera 6 sep) |
| Presentar en chamba gringa | 1 #6 — presentar a no-técnicos | el episodio ya listado el 21-jul              |
| Python vs Node             | 3 — Comparaciones sin choro    | su formato de mayor afinidad                  |
| Un mes con Swift           | 2 — Camino a AI Engineer       | **guion cambiado, ver abajo**                 |

**Mix:** 3 de la mitad pikacodes (identidad/journey/correr) contra 2 de utilidad.
Es la primera vez que se ejecuta la recomendación #2 del 10-ago (empujar el mix
hacia identidad/journey, que es lo que convierte en esta ventana).

⚠️ **Este batch no es el batch #5.** El batch #5 (7 shorts de "Conseguir Chamba
Dev", 18 ago → 1 sep) sigue programado y arranca hoy. Quedan **dos slates vivos
a la vez** sobre una cadencia acordada de 3/semana: 12 videos entre el 18-ago y
principios de septiembre son ~4.3/semana, **por encima de la cadencia que el
10-ago se recomendó bajar y que el batch #5 acababa de respetar**. Decisión
pendiente del usuario: intercalar y estirar el calendario, o publicar los dos
en paralelo aceptando la sobre-extensión medida.

### El cambio de guion de "Un mes con Swift" (lo más importante del batch)

El video iba a ser el avance del mes. **El usuario cambió el guion entero: no
estudió Swift como quería porque otras prioridades ganaron, y decidió decirlo en
cámara.** Tres lecturas, en orden:

1. **La promesa de Swift ya se había re-enmarcado una vez, y ahora se declara
   detenida.** El registro completo, sin reescribir el pasado: 23-jul se anuncia
   _"voy a aprender Swift"_; el 24-jul se marca la fecha dura del seguimiento
   (30-jul) y **no se cumple**; el 9-ago se salva convirtiéndolo en _"una semana
   **con** Swift"_; el 18-ago se dice que no avanzó. **Es el mismo compromiso
   fallando tres veces por el mismo mecanismo** — el que
   [[estrategia-contenido-absadev]] ya nombró como el problema #1 del canal
   (consistencia, no algoritmo) y [[la-guerra-del-arte]] llama la Resistencia.
   La lección de [[four-laws-of-behavior-change]] y [[effortless-action-principles]]
   aplica literal: _"aprender Swift"_ nunca tuvo un "hecho" definido. El propio
   usuario ya llegó ahí — plantea el siguiente intento **más chico y con fecha**.

2. **Decirlo en cámara es la jugada correcta según el propio diagnóstico.** Es el
   mismo registro que _"9 años, 0 consistencia"_, y el embudo dice que la mitad
   pikacodes (vulnerabilidad) es la que produce comentarios, la única etapa
   influenciable. Desaparecer y volver en tres meses habría sido la opción que
   más cuesta.

3. **⚠️ El costo, nombrado y no minimizado.** El video que anunció Swift es el de
   **mayor SPV del canal (9.48 vs 0.21 de la ventana)**: hay suscriptores que
   llegaron por esa promesa y este video les dice que el arco se detuvo. Con
   Retention ya en negativo (−16 bajas contra 17 altas), es el peor momento del
   canal para incumplirle a la cohorte que sí convirtió.
   **Prueba falsable registrada:** si este video supera los 0.4 comentarios/video
   de la línea base y sus bajas no exceden la media, la apuesta de honestidad se
   sostiene y el registro de vulnerabilidad se puede repetir; si pierde subs por
   encima de la media, la lección no es "no ser honesto" sino **no anunciar arcos
   que no se han empezado**.

> **Primer resultado del batch, 2026-09-09 (resumen automático de TikTok, sin
> fecha de ventana):** _"El trabajo que no quería"_ (publicado como _"Acepté el
> trabajo que no quería…"_) hizo 10,315 vistas, 602 likes, **24 comentarios (la
> mejor tasa de comentarios medida en esta página, 0.23%)**, 13 shares. Es la
> pieza más vulnerable del batch y la que más conversación generó — otra vez el
> patrón identidad > utilidad. Detalle en [[absadev]].
>
> ⚠️ **2026-10-07:** el usuario reveló que pagó promoción por seguidores en 2 TikToks, sin
> decir cuáles. Los picos del export de 60 días coinciden con este video y con "¿Qué
> habilidades…?". Si son esos, las cifras de arriba incluyen alcance comprado y el _"otra vez
> identidad > utilidad"_ deja de ser evidencia limpia. Pendiente de confirmar; ver [[absadev]].
>
> ✅ **Confirmado el mismo día:** los promocionados fueron este video y "¿Qué habilidades…?". Las
> cifras de esta cita incluyen alcance pagado. La regla _identidad > utilidad_ queda como
> **hipótesis abierta**, sostenida solo por datos orgánicos chicos. Ver [[absadev]].

**Regla que sale de aquí, y que vale más allá de Swift:** no anunciar en video un
arco de aprendizaje hasta tener la primera sesión hecha; anunciar el hito, no la
intención. El canal ya tiene dos arcos vivos que sí cumplen ese criterio — el
medio maratón de [[absa-garcia]] (entrenamiento en curso, fecha 6 sep) y FitExe
(app en producción, un gimnasio pagando).

⚠️ **Sigue abierto desde el 10-ago** el export de Studio con impresiones/CTR.
Con doce títulos nuevos entrando en tres semanas, es la ventana en la que más
valía — y sin él no se podrá separar empaquetado de distribución en ninguno de
los dos slates.

## Measurement — track results before batch #2

Next batch's topics should be chosen from **what actually performed** here
(views + especially comments/conversation, per the diagnosis). To be
reviewed with the user before picking the next 3. Baseline stats live on
[[absadev]] (2026-07-16 snapshot).

## Open / to refine

- Exact minimum-viable cadence he can _guarantee_ (habit before volume).
- ~~Which specific comparison topics to batch first.~~ → resolved above
  (first batch defined 2026-07-16).
- When/whether to introduce the first monetization surface (product vs
  sponsorship vs client funnel).

## Related

- [[absadev]] — the brand/channel + current stats baseline

## Batch #7 — 14 → 30 sep, día sí día no, y el primer test deliberado de "nivel de entrada" (2026-08-19)

**Pedido por el usuario el 2026-08-19.** Tiene calendario cubierto hasta el
**12 sep** (batch #5 + el batch grabado el 18-ago). Este slate cubre del **14 al
30 sep publicando en días alternos**: 9 shorts.

| Fecha      | Video                                                                                               | Serie                       | Función                                        |
| ---------- | --------------------------------------------------------------------------------------------------- | --------------------------- | ---------------------------------------------- |
| dom 14 sep | _"Un señor de 60 me dijo que no entiende nada de lo que subo"_ — qué es un modelo de IA, sin código | **9 — IA sin jerga #1**     | apertura del test + registro (mitad pikacodes) |
| mar 16 sep | ¿IA, machine learning y ChatGPT son lo mismo?                                                       | 9 — IA sin jerga #2         | pool de búsqueda alto                          |
| jue 18 sep | El proyecto que sí me está dando dinero (FitExe) ⚠️ ver nota                                        | 5 — Cómo llegué aquí        | arco **cumplido**, sustituye al medio maratón  |
| sáb 20 sep | Qué IA uso para programar y cuál dejé de usar                                                       | 3 — Comparaciones           | formato de mayor afinidad                      |
| lun 22 sep | ¿Por qué ChatGPT inventa cosas? (y cuándo no creerle)                                               | 9 — IA sin jerga #3         | el más útil a un profesional no-dev            |
| mié 24 sep | **7 días de Swift — día 1** (sólo si la sesión 1 ya está hecha)                                     | 2 — Camino a AI Engineer    | reintento bajo la regla del 18-ago             |
| vie 26 sep | Qué de la maestría sí uso en la chamba                                                              | 2 — Camino a AI Engineer    | utilidad, arco vivo                            |
| dom 28 sep | Conseguir Chamba Dev #8 — las preguntas nuevas que me dejaron                                       | 6 — respuesta a comentarios | motor comentario→video, esta vez **ejecutado** |
| mar 30 sep | El error que cometí en mis primeros años como dev                                                   | 5 — Cómo llegué aquí        | vulnerabilidad + búsqueda evergreen            |

**Mix:** 3 de nivel de entrada (test), 3 de identidad/arco, 2 de utilidad dev,
1 de bucle de comentarios. Mantiene la ponderación hacia la mitad _pikacodes_
adoptada el 10-ago.

### Revisión del mismo día: dos videos cambiados y una frontera de marca declarada

El usuario revisó el slate el **2026-08-19** y descartó dos: _"Medio maratón: qué
pasó de verdad"_ y _"3 meses publicando: los números reales"_. Los otros siete
quedan **sin cambios**. Se sustituyeron por dos de la Serie 5 para no perder la
ponderación hacia identidad (sin ellos el batch quedaba 5 de utilidad contra 2 de
identidad, al revés de la recomendación del 10-ago).

**1. El running sale de [[absadev]] y se declara de [[absa-garcia]].** Razón del
usuario: _"el del medio maratón lo veo más para Absa Garcia, mi otra red social"_.
Es la primera vez que la frontera entre las dos marcas se declara de forma
explícita en vez de decidirse caso por caso.

> ⚠️ **Discrepancia con el registro previo, sin reescribirlo.** El 29-jul esta
> página programó el crossover de running en Absadev _a propósito_, con el
> argumento de que la audiencia no-dev de TikTok lo recibiría bien, y el **batch
> grabado el 18-ago incluye un video de "medio maratón" en Absadev** — ya grabado,
> publicando antes del 12 sep. O sea: el criterio cambió **después** de grabar,
> no antes. Ambas cosas quedan en pie: el crossover del 18-ago existe y se
> publica; de aquí en adelante el running va a [[absa-garcia]]. Si ese video del
> 18-ago rinde por encima de la media en Absadev, esta frontera merece
> reabrirse — es el dato que la decidiría, y llega justo antes del batch #7.

**2. El video de números no se pierde, cambia de sitio.** _"3 meses publicando"_
era transparencia de métricas y el usuario lo siente fuera de lugar aquí. Lectura
honesta: **el canal no tiene todavía un buen número que contar** — SPV 0.21,
Retention en negativo, y el export de Studio sigue sin jalarse desde el 10-ago.
Un video de resultados sin el dato central es prematuro, no sólo incómodo.
Candidato natural para cuando exista el export de Studio o una racha real.

⚠️ **Restricción de socio en el video del 18 sep.** El video de FitExe toca
revenue de un producto con **socio 50/50** ([[carlos-emilio-blanco]]), y esa
página registra que precios, revenue y **comunicación pública** son decisión
conjunta. **Requiere ok de Emilio antes de grabar.** Si no lo hay, la versión sin
cifras (_"cómo conseguí que un gimnasio usara mi app"_, producto y proceso, sin
MX$) no toca la restricción y sirve igual — o se cae a una comparación de la
Serie 3, el formato de menor fricción.

⚠️ **Cadencia:** 9 videos en 17 días = **3.7/semana**, por encima de los 3/semana
acordados el 10-ago. Es decisión explícita del usuario (día sí, día no), no un
descuido — se registra como tal. Y **9 shorts no caben en un solo día de
grabación**: el máximo ejecutado de la historia registrada es 7 (batch #5,
guionizado) / 5 (grabados el 18-ago). Recomendación: dos sesiones (5 + 4).

⚠️ **El 24 sep es condicional.** Por la regla que salió del batch del 18-ago
(_no anunciar un arco de aprendizaje hasta tener la primera sesión hecha_), ese
video **no se graba** si la sesión 1 de Swift no ocurrió. Sustituto de reserva:
una comparación más (Serie 3), que es el formato de menor fricción.

### El dato nuevo: un espectador de 60+ años, no-dev, que no entiende nada

**Reportado por el usuario el 2026-08-19:** un amigo de su padre, médico, 60+
años, **ve los shorts** pero _"se siente perdido"_ porque no sabe de IA.
Es el primer feedback cualitativo de un espectador no-dev registrado en el wiki.

**Qué confirma y qué no:**

1. **Confirma, desde fuera, lo que el export de TikTok ya decía:** el motor de
   alcance de la cuenta es **no-dev** ([[absadev]], 10-ago). Antes era una
   inferencia sobre datos agregados; ahora hay una persona con nombre detrás.
2. **No confirma que haya que bajar el nivel del canal entero.** El precedente
   que manda es el **video de inglés**: ganó alcance y **convirtió 0.00**
   (10-ago). Contenido ancho ya se probó una vez en este canal y produjo vistas
   sin comunidad. Un pivote completo a "IA para todos" es la misma apuesta con
   otro tema.
3. **Pero _no_ es contenido fuera de nicho.** La corrección #1 del 16-jul
   (matar lo off-niche) se refería al video de fútbol, que rompía la señal de
   tema. _"Qué es un modelo de IA"_ está dentro del posicionamiento declarado
   (_"Documentando mi camino de Dev a AI Engineer"_): cambia la **profundidad**,
   no el tema. Y la doctrina del 14-ago dice que el techo de alcance lo pone el
   _interés en el tema_ — el pool de búsqueda de "qué es la IA" es órdenes de
   magnitud mayor que el de "Flutter vs React Native".

⚠️ **Sesgo de la fuente, nombrado (regla de [[falacia-narrativa-y-pruebas-silenciosas]]):**
esto es **n = 1**, y es prueba **ruidosa** en el sentido de Taleb: sabemos de la
persona que se molestó en decirlo porque tiene acceso directo al creador. Los que
no entendieron y simplemente siguieron scrolleando **no dejan rastro** —
exactamente el sesgo del superviviente al revés. Un solo testimonio audible no
mide cuántos hay detrás.

**Decisión tomada: test acotado, no pivote.** Los 3 videos de "IA sin jerga" del
batch son un experimento con condición de refutación registrada:

> Si los tres superan la línea base del canal **en SPV y comentarios**, la Serie 9
> se queda y se amplía. Si repiten el patrón del video de inglés — alcance por
> encima de la media y conversión por debajo — **se cierra la serie**, y la
> lectura correcta es que este canal atrae no-devs pero no los convierte, sea cual
> sea el tema.

### La pregunta de la edad: el wiki no tiene el dato

El usuario pregunta si esto aplica también a otras edades. **No se puede
responder con lo que hay.** El export nativo de TikTok
(`raw/blackicelabs/absadev-tiktok-2026-08-10/`) trae género y territorios —
`FollowerGender.csv`, `FollowerTopTerritories.csv` — y **ningún archivo de edad**;
el snapshot de la YouTube Analytics API del 10-ago tampoco incluyó demografía.
**Hueco de medición nuevo**, al lado del export de Studio que sigue abierto desde
el 10-ago.

Lo que sí se puede separar sin datos nuevos es que **"no-dev" no es un público,
son dos**, y el canal ya tocó los dos por accidente:

- **Dev aspirante / junior** — el DM de Instagram que originó el batch #5. Le
  falta experiencia, no vocabulario. El batch #5 ya lo atiende.
- **Profesional de otro campo (el médico)** — le falta el vocabulario entero.
  Es el público de la Serie 9, y **no es el mismo embudo**: lo más probable es
  que dé vistas y likes y no suscripciones a un canal de dev.

Confundir los dos es el error que haría parecer al test un éxito o un fracaso por
la razón equivocada. **Próximo dato a jalar:** demografía por edad en YouTube
Studio y TikTok — barato, y es lo único que convierte esta pregunta en algo
decidible.

---

## [2026-08-19] Decisión: se reactiva el podcast como fábrica de contenido

El usuario decide **volver a publicar [[blackicelabs-podcast]]**, detenido desde
el 8 de junio (72 días), con un diseño distinto al de las 23 entregas anteriores:
**1 episodio/mes, 4 grabados por adelantado, y 6–12 clips por episodio** hacia
shorts. Propuesta suya; lo que sigue es el diseño acordado en sesión.

### Por qué se aprueba, y cuál es el argumento real

El argumento **no** es "el podcast crece" — no crece: **16.1 oyentes únicos por
episodio**, 371 oyentes-episodio de por vida. Eso no mueve los 2,142 subs que
faltan y decirlo de otra forma sería vender humo.

El argumento es de **producción**:

> 4 episodios × 8 clips = **32 clips** ≈ **11 semanas de shorts a 3/semana**,
> salidos de **4 sesiones de grabación**.

Es el primer cambio estructural que ataca la restricción real (4-6 h/semana) en
vez de la métrica. La aritmética del §objetivo dice que esto pide un cambio de
escalón; éste lo es **en horas de grabación por video publicado**, no en subs.

Se apoya en tres hechos ya registrados en [[blackicelabs-podcast]]: la cadencia
quincenal **está demostrada** (23 eps / 9.5 meses, la mejor consistencia
documentada del usuario), el show **se detuvo en su pico** (feb 66 / abr 60 /
may 62 plays) y no por revés, y el **formato comparación gana en los tres
medios**.

Y sirve al objetivo bloqueado que no es medible: **disfrutarlo**. El usuario
quiere volver. Eso pesa por diseño (ver la trampa #1 de la doctrina: el dato dice
qué funcionó, nunca qué quiere hacer el creador).

### ⚠️ Las tres condiciones sin las cuales esto falla

1. **Los clips REEMPLAZAN el calendario de shorts, no se apilan encima.** El
   usuario venía en **4.3 videos/semana** con dos slates colisionando contra un
   presupuesto de 4-6 h. Si los clips se publican _además_, esto es el patrón de
   sobre-extensión —el mecanismo con el que abandonó nueve veces— disfrazado de
   apalancamiento. **Condición de refutación: si la cadencia total supera 3.5
   videos/semana durante dos semanas seguidas, el plan está fallando aunque los
   números suban.**
2. **Los clips se cortan en el momento de confesión u opinión, no en el de
   tip.** Dato duro: _Chamba Gringa_ #1/#2/#3 hicieron 47 / 23 / 93 vistas con
   **0.00 SPV y 0 comentarios los tres** — y eso es exactamente lo que sale por
   default de cortar a alguien hablando a cámara. Lo que convierte es la mitad
   pikacodes: Swift **9.48 SPV**, tesis **5.49**.
3. **Sólo se batchean temas evergreen.** La mitad del catálogo del show es de
   noticia (_Gemini 3.0_, _OpenAI acaba de cambiar…_, _Copilot vs Gemini_,
   _industria tech 2025_). A 1/mes, el episodio #4 sale con material de hace
   4 meses. Las noticias se graban sueltas o no se graban.

### El slate de 4 (evergreen, 8-10 min)

Duración deliberadamente corta: el catálogo se alargó **+18% de 2025 a 2026**
(12:55 → 15:16) mientras la audiencia se encogía (r = −0.38 en 2026). Está
registrado como **hipótesis, no hallazgo** — reiniciar es la ocasión de probarla
en condiciones limpias. Beneficio secundario: episodios cortos dan clips más
limpios.

| #   | Tema                                                | Serie                       | Formato                                | Material previo validado                                |
| --- | --------------------------------------------------- | --------------------------- | -------------------------------------- | ------------------------------------------------------- |
| 1   | La carrera de la rata del programador moderno       | 8 (Fuera del código)        | solo                                   | **ep. 010 — 25 oyentes únicos, #1 real del show**       |
| 2   | Maestría vs experiencia: cuál te consigue la chamba | 3 (Comparaciones) + 5       | solo                                   | ep. 022 (10 oyentes) + short de la tesis (**5.49 SPV**) |
| 3   | Sobrevivir la chamba gringa                         | 1 (la apuesta de monopolio) | **invitado**                           | Serie 1 completa en shorts                              |
| 4   | Nuestro side project por fin cobra                  | 6 (Código por gusto)        | **invitado: [[carlos-emilio-blanco]]** | ep. 021 (16 oyentes) + short FitExe 11-ago              |

**Los dos solos se graban ya; los dos con invitado dependen de agenda.**

**Por qué invitados en 2 de 4:** el podcast solo **no adquiere público** — sólo
recircula el que ya existe. El invitado es la única pieza del plan que trae
audiencia nueva, ya estaba listado como palanca de los 90 días, y **no es una
habilidad por adquirir sino dormida**: _Café con Absa_ llegó a **Listen Score 29
(top 10% mundial)** con ese formato (ver [[absa-garcia]]).

**El #4 es el más fuerte del slate y es nuevo:** [[fitexe]] ya cobra MX$600/mes
de un gimnasio real, con socio 50/50. _"5 ideas de side projects para pagar la
renta"_ (ep. 021) era hipotético; ahora hay una cifra y un segundo protagonista
que no cuesta agenda externa. ⚠️ **Requiere el visto bueno de Emilio antes de
grabarse** — es decisor conjunto en comunicación pública, no invitado a secas.

### Doctrina nueva: dos títulos por episodio (YouTube ≠ Spotify)

Observación del usuario, adoptada: **la misma grabación sale con títulos
distintos en cada plataforma, porque el consumidor está en un estado distinto.**
El wiki no tenía esto escrito en ningún lado.

|                        | **Spotify**                                 | **YouTube (largo)**                |
| ---------------------- | ------------------------------------------- | ---------------------------------- |
| Quién lo ve            | ya suscrito, hojeando un feed               | frío, llegando por búsqueda        |
| Qué necesita el título | continuidad de marca, ubicación en la serie | la consulta buscable y la tensión  |
| Forma                  | `0NN. Tema declarativo`                     | pregunta/promesa, consulta delante |

Se apoya en dato propio, no en costumbre: **35.0% del tráfico del canal es
Búsqueda de YouTube** contra **9.9% de Sugeridos+Browse**, y la corrección del
14-ago ya obliga a poner la consulta buscable delante del número de serie. En
Spotify esa corrección **no aplica** — ahí el número de episodio sí ordena, y el
histórico del show lo usó durante 23 entregas.

Ejemplos del slate:

| Spotify                                               | YouTube                                                           |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| `024. La carrera de la rata del programador moderno`  | Burnout de programador: por qué subir de sueldo no lo arregla     |
| `025. Maestría vs experiencia`                        | ¿Vale la pena una maestría en IA para programar?                  |
| `026. Sobrevivir la chamba gringa — con [invitado]`   | Trabajar remoto para EE.UU. desde LatAm: lo que nadie te advierte |
| `027. El side project que por fin cobra — con Emilio` | Nuestro side project ya genera dinero: cuánto y cómo              |

⚠️ **Esto es hipótesis, no hallazgo.** Nace de un mecanismo plausible + el dato
de reparto de tráfico, no de una prueba. **Condición de refutación:** si los
títulos de YouTube no superan la línea base de CTR del canal cuando por fin
exista el export de Studio, la doctrina se reescribe.

> ⚠️ **2026-10-15: condición de refutación cumplida.** Los 4 largos quedan por debajo del 3.86%, y el
> único con título al estilo Spotify (la rata, 2.83%) supera a los 3 de búsqueda. Ver la sección
> "El embudo, sexta lectura".

### Y sube otra vez la prioridad del export de Studio

Abierto desde el 10-ago. Con **7 títulos de búsqueda del batch #5 + 4 títulos
largos nuevos** entrando, es la ventana en la que más ha valido: es el único dato
capaz de separar _falla por empaquetado_ de _falla por distribución_, y ahora
también el único que puede validar o tumbar la doctrina de dos títulos.

**Petición de dato secundaria, nueva:** el **% de escucha real** del podcast.
Es el único número que falta para cerrar el techo de atención del show (acotado
en 104.8 h el 19-ago) y decidir si los 8-10 min son la duración correcta.

**Vida de esta sección:** el slate y las cifras son **de vida corta**. De vida
larga son tres cosas: que **los clips deben reemplazar y no apilar**, que **el
podcast es fábrica y no motor de crecimiento**, y la **doctrina de dos títulos**
(si sobrevive a su prueba).

## [2026-08-20] Consejo de Daniel: "habla de lo que te pasa, no de aprender"

**Reportado por el usuario en sesión.** [[daniel]] —colega dev, no audiencia del
canal— le dice que **hable de lo que le pasa en vez de hablar sobre aprender**.
Es feedback cualitativo de un par, `confidence: medium`: no viene de un
espectador, no viene de un dato, y es una sola opinión. Se registra porque
**converge con lo que la medición ya venía diciendo por otro camino**.

### Con qué converge (dato ya registrado, no nuevo)

| Video                                         | Qué es                 |                              SPV |
| --------------------------------------------- | ---------------------- | -------------------------------: |
| Amo Flutter… y aun así voy a aprender Swift   | confesión personal     |                         **9.48** |
| Ya estoy haciendo la tesis                    | lo que le está pasando |                         **5.49** |
| El error de los devs latinos al hablar inglés | enseñanza/tip          |                         **0.00** |
| Chamba Gringa #1 / #2 / #3                    | enseñanza/tip          | **0.00 los tres**, 0 comentarios |

Y ya estaba escrito en dos sitios independientes: _"la gente comenta
sentimientos, no tips"_ (§contraste devcaress↔pikacodes, 21-jul) y la condición
#2 de la reactivación del podcast (_"los clips se cortan en el momento de
confesión u opinión, no en el de tip"_, 19-ago). Daniel llega a lo mismo **sin
haber visto ninguno de esos números**. Eso es lo que le da peso: es evidencia
independiente, no un eco.

### Dónde el consejo, tomado al pie de la letra, se rompe

**El video que más convierte en la historia del canal es un anuncio de
aprendizaje.** 9.48 SPV, y era literalmente _"voy a aprender Swift"_. Aplicar
"no hables de aprender" como regla habría borrado la mejor pieza del expediente.

El eje que de verdad separa las dos columnas de la tabla **no es aprender vs. no
aprender**, son otros dos:

1. **Contar vs. enseñar.** Los que convierten narran; los que no, instruyen.
2. **Hecho vivido vs. promesa futura.** _"Ya estoy haciendo la tesis"_ es un
   hecho. _"Voy a aprender Swift"_ es una promesa — y **esa promesa se incumplió
   dos veces** (23-jul anunciada, 9-ago re-enmarcada, 18-ago declarada detenida;
   ver [[absadev]]). Convirtió altísimo _y_ dejó una deuda con los suscriptores
   que llegaron por ella.

Leído así, el consejo de Daniel es la **generalización de la regla que este wiki
ya adoptó el 18-ago** (_no anunciar un arco de aprendizaje hasta tener la primera
sesión hecha_). Lo que él aporta es el motivo estructural, no la táctica:
**"lo que me pasa" tiene suministro ilimitado y coste de investigación cero, y
no lo puede incumplir un calendario.** Eso ataca directamente la restricción real
—4-6 h/semana— y el modo de fallo histórico del creador, que es abandonar por
sobre-extensión, no por mal contenido.

### Regla operativa que se adopta

> Antes de grabar cualquier short, la primera frase tiene que ser **algo que le
> pasó**, no algo que va a explicar. La enseñanza puede venir después, dentro del
> mismo video; el punto de entrada no.

No cambia ningún slate ya programado. Es una regla de **guion**, no de tema — la
mayoría de los videos pendientes la cumplen con reescribir la apertura.

### Colisión con el batch #7, declarada y no resuelta

La **Serie 9 (IA sin jerga)** es explicación pura para un espectador no-dev: es
lo más lejos de este consejo que hay en el calendario. **No se cancela** — es un
test acotado con condición de refutación propia, aprobado el 19-ago con su propio
argumento (el médico de 60+). Pero los tres videos entran ahora con una tensión
explícita entre dos señales cualitativas, ambas n = 1:

- el espectador no-dev pide **menos jerga y más explicación**,
- el par dev pide **menos explicación y más vida**.

Recomendación mínima que satisface a las dos: el #1 del batch ya está envuelto en
un hecho vivido (_"un señor de 60 me dijo que no entiende nada"_). **Que los otros
dos de la Serie 9 abran igual** — incidente primero, explicación después. Así el
test de nivel de entrada sigue siendo un test, sin regalar la apertura.

⚠️ **Condición de refutación del consejo de Daniel:** si los videos de la Serie 9
que sí abren con explicación pura superan el SPV base del canal, el consejo no
aplica como regla general y hay que reescribir esta sección.

**Vida de esta sección:** **larga**. Es una regla de guion, no una cifra. Lo de
vida corta son los SPV de la tabla, que ya viven en [[absadev]].

---

## [2026-08-20] Rediseño: batch #7 y slate del podcast se reescriben en clave "lo que me pasa"

**Pedido por el usuario el mismo día**, después del consejo de [[daniel]]: en vez
de dejar la regla como corrección de aperturas, **rehacer los dos slates
pendientes** (los 9 shorts del 14→30 sep y los 4 episodios del podcast) como una
serie de piezas nacidas de experiencias vividas.

⚠️ **Lo que se sustituye y lo que no se borra.** El slate del batch #7 del 19-ago
y el slate de podcast del 19-ago quedan **arriba, intactos**, con su argumento
original. Esto los **supersede como plan de grabación**, no los corrige: fueron
decisiones legítimas con la información de ese día. Si el rediseño falla, el
slate anterior sigue siendo recuperable palabra por palabra.

### El criterio de selección (y desde qué ángulo comprimí)

Cada pieza tiene que salir de **un hecho ya registrado en este wiki**, con fecha,
que le pasó al usuario. No inventé experiencias: barrí [[absadev]],
[[estrategia-contenido-absadev]], [[fitexe]] y [[blackicelabs-podcast]] buscando
incidentes fechados y esos son los que entran. **Ángulo aplicado:** prioricé los
hechos con _deuda o fricción_ (promesa incumplida, cosa que no entendió, cosa que
abandonó) por encima de los hechos con logro, porque la tabla de SPV dice que lo
que convierte es la confesión, no el trofeo. Si al usuario le interesa más el
ángulo de logro, esto se rebaraja.

### Batch #7 reescrito — "Serie 10: Lo que me está pasando" (14 → 30 sep)

| Fecha      | Apertura (primera frase = el hecho)                                                    | De dónde sale el hecho                              | Qué se cuenta después                                                  |
| ---------- | -------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------- |
| dom 14 sep | _"Un señor de 60 me dijo que no entiende nada de lo que subo."_                        | feedback del médico, 19-ago                         | qué es un modelo de IA, sin código — **sobrevive de la Serie 9**       |
| mar 16 sep | _"Hace un mes dije en este canal que iba a aprender Swift. No lo hice."_               | promesa detenida, 18-ago                            | por qué se cayó, qué ganó la prioridad, y el reintento chico con fecha |
| jue 18 sep | _"Un desconocido me mandó siete preguntas por DM y con eso hice un mes de contenido."_ | inbound de Instagram, 16-ago                        | la que más se repitió y qué le contestó                                |
| sáb 20 sep | _"Un gimnasio de verdad nos está pagando por la app."_ ⚠️ ok de Emilio                 | [[fitexe]], MX$600/mes                              | cómo llegó ahí — sin cifras si no hay ok                               |
| lun 22 sep | _"Le pregunté a la IA algo de mi propia chamba y me inventó la respuesta."_            | Serie 9 #3 reencuadrada                             | por qué alucina, y cuándo no creerle                                   |
| mié 24 sep | _"Voy a la mitad de la tesis y nadie me avisó de esta parte."_                         | tesis en curso, [[absadev]]                         | lo que la maestría no te dice; hereda el 5.49 SPV del short original   |
| vie 26 sep | _"Llevo desde 2017 haciendo contenido y lo he dejado nueve veces."_                    | flagship, ya escrito 21-jul                         | por qué esta vez está grabando por lotes                               |
| dom 28 sep | _"Me tocó una junta en inglés en la que no entendí ni la mitad."_                      | trabajo en entorno gringo, perfil del creador       | lo que hace ahora en esas juntas                                       |
| mar 30 sep | _"Llevo un mes metiendo todo lo que aprendo en un cerebro de archivos de texto."_      | este wiki, en construcción desde 14-jul; [[daniel]] | qué es, por qué no Notion, para qué le sirve                           |

**Qué cambió respecto al slate del 19-ago, en una línea cada uno:**

- **Sobrevive 1 de los 3 de Serie 9** (el del señor de 60, que ya abría por un
  hecho) y **uno se reencuadra** (la alucinación, ahora contada como algo que le
  pasó a él). **Sale** _"¿IA, machine learning y ChatGPT son lo mismo?"_: es
  explicación pura sin incidente que la sostenga, y era el más lejos de la regla.
- **Sale** _"Qué IA uso para programar y cuál dejé de usar"_ (Serie 3,
  comparación) y _"Qué de la maestría sí uso en la chamba"_: los dos son buenos y
  los dos son enseñanza. Vuelven al pool, no se pierden.
- **Sale** _"Conseguir Chamba Dev #8"_: la Serie 1 completa hizo **0.00 SPV y 0
  comentarios**; el bucle comentario→video se conserva, pero ahora entra por el
  DM de Instagram, que es el que sí produjo algo.
- **Entra el video de Swift incumplido**, que es la pieza que este expediente
  venía pidiendo desde el 18-ago: hay suscriptores que llegaron por esa promesa
  (9.48 SPV) y **nadie les ha contado qué pasó**. Es la deuda más vieja del canal
  y es, literalmente, "lo que me pasa".

⚠️ **La Serie 9 pierde su test limpio, y hay que decirlo.** Con 1.5 videos en vez
de 3, la condición de refutación del 19-ago (_"si los tres superan la línea base
en SPV y comentarios…"_) **ya no es evaluable como estaba escrita**. El costo es
real: se cambió un experimento diseñado por una regla de guion respaldada por una
sola opinión. Se acepta a propósito, y queda anotado que el dato del médico de
60+ sigue **sin poner a prueba**.

⚠️ **La cadencia no cambia y sigue por encima de lo acordado:** 9 videos / 17
días = **3.7 por semana** contra los 3 pactados el 10-ago. Recomendación intacta:
**dos sesiones de grabación (5 + 4)**, porque el máximo histórico ejecutado en un
día es 5.

### Slate del podcast reescrito — misma regla, mismos 4 episodios

Los cuatro temas del 19-ago **se mantienen**: estaban elegidos por dato (oyentes
por episodio, formato comparación, evergreen). Lo que cambia es **por dónde
entra cada uno**.

| #   | Abre por                                                                          | Tema que desarrolla                                  | Título Spotify                                        | Título YouTube                                                    |
| --- | --------------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------- |
| 1   | _"Subí de sueldo y a los tres meses estaba peor que antes."_                      | la carrera de la rata del programador                | `024. La carrera de la rata del programador moderno`  | Burnout de programador: por qué subir de sueldo no lo arregla     |
| 2   | _"Estoy pagando una maestría mientras la chamba me pide otra cosa."_              | maestría vs experiencia                              | `025. Maestría vs experiencia`                        | ¿Vale la pena una maestría en IA para programar?                  |
| 3   | _"El primer año trabajando para gringos entendí como la mitad de lo que decían."_ | sobrevivir la chamba gringa (invitado)               | `026. Sobrevivir la chamba gringa — con [invitado]`   | Trabajar remoto para EE.UU. desde LatAm: lo que nadie te advierte |
| 4   | _"Nos llegó el primer pago de un gimnasio y no sabíamos ni cómo facturarlo."_     | el side project que cobra ([[carlos-emilio-blanco]]) | `027. El side project que por fin cobra — con Emilio` | Nuestro side project ya genera dinero: cuánto y cómo              |

⚠️ **La apertura del #1 y la del #4 son plantillas, no citas.** Salen del perfil
del creador y del hecho de FitExe registrados en el wiki, pero **el wiki no tiene
la anécdota concreta** — el usuario tiene que rellenarlas con lo que de verdad
pasó antes de grabar. Si no hay anécdota real detrás, la apertura se cae: una
confesión inventada es exactamente lo que la regla intenta evitar.

**Esto refuerza la condición #2 de la reactivación** (los clips se cortan en
confesión, no en tip): si cada episodio _abre_ por un incidente, el clip de mayor
valor ya está grabado en el primer minuto, en vez de haber que buscarlo.

⚠️ **La condición #1 sigue siendo la que puede tumbar todo:** los clips
**reemplazan** el calendario de shorts. Con el batch #7 ya en 3.7/semana, los
clips del episodio 1 **no pueden empezar a publicarse antes del 30 sep** sin
romper el techo de 3.5/semana que se fijó como condición de refutación el 19-ago.

**Vida de esta sección:** el par de slates es de **vida corta** (se agota el 30
sep). De vida larga es una sola cosa: **el punto de entrada de una pieza es un
incidente fechado y verificable, y si no existe el incidente, la pieza no se
graba así.**

### ⚠️ Rechazo del mismo día: la Serie 10 no pasa el filtro "esto no es de dev"

**El usuario rechaza 8 de los 9 shorts el 2026-08-20**, horas después de
escribirlos. Salva sólo el del **30 sep** (el segundo cerebro en archivos de
texto). Razón textual: _"lo demás no lo sentí como dev"_.

**Qué falló, nombrado como error de compresión y no como cambio de opinión del
usuario.** El ángulo declarado arriba —priorizar hechos con _deuda o fricción_—
se cumplió, pero la fricción que fui a buscar fue **la del creador de contenido**:
la promesa incumplida, la racha rota nueve veces, el DM, la tesis, la junta en
inglés. Ocho de nueve piezas hablaban de _alguien que hace contenido y estudia_,
no de _alguien que programa_. El único que sobrevive es el único donde hay
**artefacto técnico** (archivos de texto, git, sin Notion). Es la trampa #2 del
propio `CLAUDE.md` en vivo: el compresor eligió qué importaba desde su punto de
vista, y no era el del usuario.

**Corrección al criterio, de vida larga:** _"lo que me pasa"_ en este canal
significa **lo que me pasa programando**, no lo que me pasa como creador. La
biografía del canal no es el contenido del canal.

#### Lista de rechazo — no volver a proponer esto (petición explícita del usuario)

Se guarda pieza por pieza, con el motivo, para que la próxima propuesta no
repita el mismo molde. **Esto es un filtro permanente, no una nota de sesión.**

| Propuesta rechazada                                                                | Por qué se cayó                                                                                                               |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| _"Hace un mes dije que iba a aprender Swift. No lo hice."_                         | meta-canal: le habla a los suscriptores sobre una promesa del canal, no al dev                                                |
| _"Un desconocido me mandó 7 preguntas por DM y con eso hice un mes de contenido."_ | el hecho es de producción de contenido; el dev no aparece                                                                     |
| _"Llevo desde 2017 haciendo contenido y lo he dejado nueve veces."_                | biografía de creador — el tema es la constancia, no el oficio                                                                 |
| _"Voy a la mitad de la tesis y nadie me avisó de esta parte."_                     | académico, no técnico: no hay artefacto ni decisión de código                                                                 |
| _"Me tocó una junta en inglés en la que no entendí ni la mitad."_                  | idioma y ambiente, no código; la chamba gringa sirve **en code review y PRs**, no en la junta                                 |
| _"Un señor de 60 me dijo que no entiende nada de lo que subo."_                    | el incidente es sobre la audiencia del canal; explicación de nivel de entrada disfrazada                                      |
| _"Le pregunté a la IA algo de mi chamba y me inventó la respuesta."_               | iba en la dirección correcta pero quedó genérico: sin el caso concreto de código, es opinión sobre IA, no anécdota            |
| _"Un gimnasio de verdad nos está pagando por la app."_                             | no rechazado por tema —[[fitexe]] sigue en pie— sino porque se contó como hito de negocio y no como problema técnico resuelto |

**Regla que sale de la lista:** si la anécdota se puede contar sin mencionar
código, arquitectura, una herramienta o una decisión técnica, **no es de este
canal**. Y el corolario que el usuario ya validó al salvar sólo un video: la
pieza necesita un **artefacto** — algo que se pueda enseñar en pantalla.

**Registro adicional (2026-08-20), tono elegido por el usuario:** de los cuatro
registros posibles prefiere **opinión contra corriente**, por encima de la
confesión de error. No contradice nada: la condición #2 de la reactivación del
podcast ya nombraba _"confesión **u opinión**"_ como el punto de corte que
convierte. Sí desplaza el énfasis de la tabla de SPV, que hasta hoy sólo tenía
evidencia del lado confesión. **Las cuatro venas quedan abiertas** —bugs y
producción, herramientas que se construye, la chamba gringa en código, IA en el
flujo real—: el usuario dice tener anécdotas en las cuatro.

**Estado:** batch #7 **sin slate vigente**. El del 19-ago sigue siendo el último
plan aprobado; la Serie 10 queda como intento fallido, documentado, no borrado.

### Instrumento validado: qué forma de pregunta sí produce material (2026-08-20)

Tras el rechazo de la Serie 10, el usuario pidió preguntas en vez de propuestas.
**La primera tanda no prendió** (preguntas abstractas y superlativas: _"el bug que
más te ha costado"_, _"qué has roto en producción"_). La segunda sí: cambió el
método a **lo último en vez de lo mejor**, **anclaje en repos propios** y
**afirmaciones para reaccionar**. El usuario marcó ocho como buenas.

⚠️ **Estado exacto: eligió las preguntas, todavía no las contestó.** Esto valida
la _forma_, no produce todavía el contenido.

**Las ocho que funcionaron:**

1. ¿Cuál fue el último PR tuyo que tardó más de lo esperado, y por qué se atoró?
2. ¿Qué parte de [[fitexe]] ya reescribiste dos veces o más?
3. ¿Qué decisión técnica tomaste en FitExe que en la chamba no te dejarían tomar?
4. Reacciona: _"escribir tests en un side project es perder el tiempo"_
5. Reacciona: _"TypeScript en modo estricto estorba más de lo que ayuda"_
6. Reacciona: _"clean architecture en una app móvil es sobreingeniería"_
7. Reacciona: _"un junior hoy no necesita aprender a programar sin IA"_
8. ¿Qué tienes en tu setup que ningún otro dev que conozcas tenga?

**Por qué esta forma funciona y la otra no:** la pregunta superlativa obliga a
buscar en toda la memoria y devuelve lo genérico; la pregunta anclada
(_el último_, _en tu repo_, _sí o no a esta frase_) devuelve un caso con detalle.
Es un hallazgo de **vida larga** y aplica a todo batch futuro, no sólo a éste.

#### Lo que descartó también dice algo

De 18 preguntas dejó fuera bloques enteros y el patrón es limpio:

- **Nada de "lo último / lo mundano"** (qué commiteaste, qué tienes abierto, en
  qué se te fue la tarde).
- **Nada de romper cosas** — ni el bug caro, ni lo que tiró producción, ni _"qué
  está feo por dentro y funciona igual"_, ni _"qué se te cayó con un usuario real
  enfrente"_, ni el archivo que daría pena enseñar.
- **Sí** decisiones con criterio detrás (PR atorado, reescrituras, libertad
  técnica del proyecto propio) y **sí** las cuatro afirmaciones de opinión.

**Lectura:** quiere aparecer como alguien **con criterio**, no como alguien
confesando desorden. Es coherente con el tono que ya había elegido —opinión
contra corriente— y es la primera vez que el expediente ve el límite marcado por
el propio creador.

⚠️ **Tensión con el dato, sin resolver.** La tabla de SPV que respalda toda esta
línea (Swift 9.48, tesis 5.49) es de **confesión de vulnerabilidad**, no de
opinión técnica: _"voy a aprender Swift porque no sé"_ y _"estoy en medio de la
tesis"_ son admisiones. La evidencia del canal a favor de la opinión pura es
**cero** — no en contra, simplemente inexistente. **Condición de refutación:** si
los shorts de opinión técnica quedan por debajo de la línea base de SPV mientras
los de confesión la superan, el eje que convierte es vulnerabilidad y no criterio,
y esta preferencia hay que renegociarla con el usuario en esos términos.

## [2026-08-25] DevTalles como banco de temas — qué se toma y qué no

El usuario ingiere un catálogo de ~270 episodios de [[devtalles]] (Fernando
Herrera, creador que declara admirar) **explícitamente como fuente de ideas para
episodios de [[blackicelabs-podcast]]**. Lo que sigue es lo que ese catálogo
cambia en esta estrategia, y un **pool de candidatos** — no un slate aprobado.

### Lo primero: no es una fuente de demanda

**El catálogo no trae una sola métrica.** Ni plays, ni oyentes, ni retención.
Dice qué se publicó, nunca qué se escuchó, y además su procedencia no está
verificada (ver §Fiabilidad en [[devtalles]]). Tomar un tema "porque a él le
funciona" es un enunciado que esta fuente **no puede sostener**: no vemos sus
fracasos ([[falacia-narrativa-y-pruebas-silenciosas]]). Sirve como **banco de
temas y de formatos**, no como evidencia.

### El hallazgo incómodo: el temario ya no diferencia

Los **cuatro episodios con más oyentes únicos** del show del usuario (rata 25,
Flutter 4.0 24, monetizar Flutter 23, Node vs Python 22) **tienen los cuatro una
contraparte en DevTalles**. Y dos de los cuatro temas del slate aprobado el
19-ago también la tienen:

| Slate aprobado 19-ago                | Contraparte en DevTalles                                                               |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| #1 La carrera de la rata             | _Cuando programar deja de ser divertido_ + _Ansiedad como desarrollador_               |
| #2 Maestría vs experiencia           | _Educación formal vs informal_                                                         |
| #3 Sobrevivir la chamba gringa       | _Programar en otro país — experiencia personal_                                        |
| #4 El side project que por fin cobra | _Cómo cobrar por proyectos_ (parcial: **el suyo es hipotético, el del usuario cobra**) |

**Esto no tumba el slate** —sigue elegido por dato propio (oyentes por episodio)—
pero sí **sube el listón del ángulo**: el tema está ocupado por alguien con más
alcance, así que la pieza sólo existe por lo que trae el usuario y él no.
El #4 es el único con ventaja estructural: [[fitexe]] cobra **MX$600/mes de un
gimnasio real**, con [[carlos-emilio-blanco]] de socio. Un caso propio no se
puede copiar.

Converge exactamente con la corrección del 2026-08-20: **lo escaso es el
incidente con artefacto, no el tema.**

### Convergencia real: 3 de las 8 preguntas validadas ya son episodios suyos

El instrumento validado del 20-ago produjo ocho preguntas. **Tres tienen
contraparte directa en el catálogo de DevTalles**, generadas por caminos
independientes:

| Pregunta validada (20-ago)                                            | Tema equivalente en DevTalles                                              |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Reacciona: _"clean architecture en una app móvil es sobreingeniería"_ | _¿Qué arquitectura elijo para mi proyecto nuevo?_ (evitar sobreingeniería) |
| Reacciona: _"escribir tests en un side project es perder el tiempo"_  | _Refactorización y Testing_                                                |
| Reacciona: _"un junior hoy no necesita aprender a programar sin IA"_  | _Juniors en la era del AI_                                                 |

Que dos fuentes independientes aterricen en los mismos tres debates es la señal
más fuerte del ingest: **son debates vivos del nicho, no invenciones del
compresor.** Y las tres son ya de forma "reacciona a una afirmación", que es el
tono que el usuario eligió — **opinión contra corriente**.

### Pool de candidatos para episodios futuros (NO es un slate)

⚠️ **Estado y advertencia honesta:** el slate vigente sigue siendo el del 19-ago
(4 episodios). Esto es **pool**, para cuando esos cuatro estén grabados o alguno
se caiga. Y va con una advertencia que el expediente se ganó: **la última tanda
de propuestas que escribí fue rechazada 8 de 9** por no sentirse "de dev". Cada
candidato de abajo declara **su artefacto** — si no hay artefacto que enseñar en
pantalla, no pasa el filtro y no se graba.

| #   | Semilla DevTalles                             | Ángulo propio (el diferenciador)                                                   | Artefacto que se enseña                                                          | Evergreen |
| --- | --------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | --------- |
| A   | _Clean architecture / evitar sobreingeniería_ | "Clean architecture en móvil **es** sobreingeniería — menos en estas dos cosas"    | el árbol feature-first real de [[fitexe]] ([[clean-architecture-feature-first]]) | sí        |
| B   | _Vibecoding / Spec Driven Design_             | Qué partes de mi app **no podría explicar línea por línea** y qué hago al respecto | diffs generados por Claude Code en su repo                                       | sí        |
| C   | _Refactorización y Testing_                   | "Tests en un side project es perder el tiempo" — y dónde eso se cae                | lo que **reescribió dos veces** en FitExe (pregunta 2 del instrumento)           | sí        |
| D   | _Juniors en la era del AI_                    | Contra la cifra: por qué **no** repito el 50% que todo el mundo cita               | el propio razonamiento; [[limites-de-la-prediccion-experta]]                     | sí        |
| E   | _Monorepos / migrar de framework_             | La decisión técnica que en FitExe pudo tomar y **en la chamba no lo dejarían**     | commit/PR concreto (pregunta 3 del instrumento)                                  | sí        |
| F   | _10 puntos que un senior da por hecho_        | Formato lista, con **su** código: lo que da por hecho hoy y no hace tres años      | PR propio que tardó más de lo esperado (pregunta 1)                              | sí        |

**Por qué el formato-lista (F) merece una prueba, y es lo más transferible del
catálogo:** DevTalles usa el episodio-lista (_40 conceptos_, _10 puntos_,
_17 placeres culposos_) y **ninguno de los 23 episodios del usuario tiene esa
forma**. El argumento no es de tema sino de producción: **una lista de N ítems
trae los puntos de corte marcados de antemano**, que es literalmente lo que pide
la condición #2 de la reactivación (cortar en confesión u opinión, no en tip).
Un episodio-lista de 8-10 min con 8 ítems ≈ 8 clips sin tener que buscarlos.

### Lo que se descarta del catálogo, y por qué

- **Todo lo de noticia** (Angular 21, Deno 2.0, Vite 6, Estado de JS, JSConf,
  DeepSeek, filtraciones) — la condición #3 ya lo prohibía; el catálogo la
  **refuerza con un argumento nuevo**: a 4 episodios/mes la noticia se sostiene,
  a 1/mes es estructuralmente imposible. No es riesgo, es aritmética.
- **Los caídos del sistema** (AWS, CrowdStrike) — buen tema, pero es noticia
  ajena sin artefacto propio: cae por el filtro del 20-ago.
- **La psico-sociología suelta** (ansiedad, depresión, burnout) sin incidente
  técnico detrás — el slate #1 ya cubre esa vena, y la lista de rechazo dice que
  sin código no es de este canal.
- **La cadencia**. ~270 episodios en 5.5 años ≈ 4/mes es la profesión de
  Herrera, con una infraestructura educativa detrás. Compararse con eso es el
  mecanismo de sobre-extensión que ya rompió nueve rachas ([[absadev]]).

### Ángulo desde el que comprimí (regla 2)

Filtré ~270 episodios contra **las reglas que este expediente ya tenía**
—evergreen, artefacto técnico, opinión contra corriente, clips que reemplazan—
y descarté todo lo que no las pasara. **Consecuencia declarada:** dejé fuera
casi todo el contenido técnico de frameworks (Angular, Vue, Deno, Bun, Astro,
n8n, Supabase, shadcn/ui) que sería perfectamente buen material para _otro_
canal. Si el usuario quiere abrir la vena "novedades de framework", esta
compresión **no la evaluó** y habría que rehacerla.

**Vida de esta sección:** el pool es de **vida corta**. De vida larga son dos
cosas: que **el temario del nicho está ocupado y sólo diferencia el caso
propio**, y que **el episodio-lista es la forma que más clips produce por hora
de grabación**.

## El embudo, cuarta lectura — el muro se convierte en retroceso (2026-08-26)

Corrido de `yt_report.py` sobre la ventana 2026-07-27 → 2026-08-23 (28 días,
cierra 3 días antes de correrlo). Cifras completas en el snapshot de
[[absadev]] de la misma fecha.

| Etapa       | 2026-07-16    | 2026-08-10 (API) | 2026-08-26 (API)                        |
| ----------- | ------------- | ---------------- | --------------------------------------- |
| Acquisition | 3.9K YT       | 4.670 (+39%)     | **3.589 (−26%)**                        |
| Activation  | 1 coment./60d | 8 coment./28d 🟡 | **5 coment./28d (−62%)** 🔴             |
| Retention   | +7 subs       | +1 neto 🔴🔴     | **−4 neto** (17 altas, 21 bajas) 🔴🔴🔴 |
| Referral    | 147 shares    | 10 shares        | 13 shares                               |

**Primera lectura con Retention en negativo.** Las tres mediciones anteriores
tenían el muro sin moverse o debilitándose; esta es la primera vez que el
canal pierde más suscriptores de los que gana en la ventana. SPV cae a
**−1.11**, por debajo incluso de la referencia catastrófica de
[[absa-garcia]] (0.11).

**Activation, que era la única etapa que se había movido, retrocedió con
ella.** 5 comentarios sobre 20 videos — la Serie 4 (el motor de comentarios)
se queda sin material nuevo que minar en esta ventana.

**Sugeridos al 0.0%.** El algoritmo no está distribuyendo un solo video del
canal fuera de quien ya lo busca por nombre (Búsqueda 42.2%, el único tráfico
sano). Coincide con el ritmo de publicación seguir en ~5/semana (20 videos),
la misma sobre-extensión marcada el 10-ago y reforzada el 14-ago por la
doctrina de la plataforma — sin corregir en dos ventanas seguidas.

⚠️ **No se toma como refutación de la estrategia.** Los §7 traps aplican: 20 de
los 20 videos del batch más reciente aún no cumplen 14 días (edad
insuficiente), la ventana se traslapa parcialmente con la anterior, y no hay
dato de CTR/impresiones para separar empaquetado de distribución. Pero es la
tercera fuente independiente (medición 10-ago, doctrina 14-ago, medición
26-ago) que apunta al mismo lugar: **bajar el ritmo a lo acordado es la
recomendación con más palanca y la que menos se ha aplicado.**

## 2026-08-26 — qué episodio grabar primero: el #4, con Emilio

El usuario pregunta cuál del slate trabajar. **La respuesta cambia respecto a lo
escrito el 19-ago**, y la razón no es de contenido sino de
[[patron-de-terminacion]].

### El dato que decide: los "fáciles" son los que no se grabaron

El 19-ago esta página escribió _"los dos solos se graban ya; los dos con
invitado dependen de agenda"_. **Siete días después, ninguno de los dos solos
está grabado**, y el show sigue sin publicar desde junio.

Eso no es pereza: es exactamente el patrón documentado. **Lo que sólo depende de
él se aplaza; lo que involucra a otra persona ocurre.** Los episodios 1 y 2 no
tienen testigo, ni fecha, ni cadencia ajena — las tres cosas que su historial
dice que hacen falta. **El #4 las trae de fábrica: hay que agendar con
[[carlos-emilio-blanco]], y una vez agendado, no se cancela solo.**

**El criterio de selección cambia:** no "cuál es más fácil de grabar", sino
**cuál tiene estructura**. Con ese criterio gana el #4, y de calle.

### Y su material mejoró en 24 horas

El 19-ago el #4 era _"FitExe cobra MX$600/mes"_. Tras la sesión del 25-ago hay
un episodio entero de aritmética real:

- **43 gimnasios a MX$600 vs. 11 a MX$2,500** para la misma meta.
- **~US$32/mes por gestionar un gimnasio entero** — el número que hace evidente
  el error.
- El **50/50** y por qué duplica el objetivo.
- Y la confesión que sostiene el episodio: **cobramos de menos, y tardamos en
  darnos cuenta.**

Eso resuelve además la advertencia que esta página dejó el 20-ago: la apertura
del #4 era **plantilla, no anécdota**. Ahora hay incidente real y fechado — el
momento de ver el número al lado del objetivo.

Y refuerza lo que [[devtalles]] ya había mostrado: en el catálogo de referencia
el equivalente (_"Cómo cobrar por proyectos"_) es **hipotético**; el suyo
**cobra**. El tema no diferencia; el caso propio sí.

### ⚠️ El conflicto que hay que resolver ANTES de grabar

**El título de YouTube del #4 es _"Nuestro side project ya genera dinero: cuánto
y cómo"_. Y [[fitexe]] tiene escrito, desde el 2026-07-29, que el default seguro
es _"ya tenemos un cliente que paga"_ — sin revelar monto ni cliente**, y que
cifras de ingreso, precios e identidad del gimnasio **requieren el visto bueno
de Emilio**, que es decisor conjunto en comunicación pública.

**El título promete exactamente lo que la regla de la página pide no dar.** No
se había cruzado hasta hoy.

Tres salidas, en orden de preferencia:

1. **Contar la lección sin la cifra.** _"Cobrábamos de menos y así lo
   descubrimos"_ es mejor contenido que un número: es transferible a quien
   escucha, no expone la posición de negociación frente a futuros gimnasios, y
   no necesita permiso de nadie más que de Emilio para el relato.
2. **Rangos y proporciones.** _"Menos de 50 dólares al mes por un gimnasio
   completo"_ dice lo mismo sin ser el precio.
3. **Cifra exacta, con permiso explícito de Emilio.** Es la opción con más
   tracción y la que más compromete a un tercero.

Y una consideración de negocio que pesa más que la de contenido: **publicar el
precio actual antes de subirlo complica subirlo.** Si la conversación de precios
([[ruta-a-13k-side-project]]) va a ocurrir, conviene que ocurra **antes** de que
el número sea público.

### Por qué esto también resuelve algo que no es contenido

El wiki ya recomendó dos veces hablar con Emilio: por el precio de FitExe
([[ruta-a-13k-side-project]]) y por la segunda app
([[segunda-app-candidatas]]). **Agendar la grabación es agendar esa
conversación.** El episodio y la reunión de socios son el mismo evento, y ése
es el argumento más fuerte de todos para empezar por el #4.

### Restricción de calendario que sigue vigente

**Grabar ahora, publicar clips desde el 30 de septiembre.** La condición #1 de la
reactivación (los clips **reemplazan** el calendario de shorts) no se puede
romper: con el batch #7 en 3.7/semana, los clips no pueden entrar antes sin
pasar el techo de 3.5/semana fijado como condición de refutación.

⚠️ **Y esto no abre un objetivo nuevo.** El objetivo 14 ya estaba activo desde
el 19-ago; lo que hace esta sección es **darle la estructura que le faltaba**,
que es justo lo que [[patron-de-terminacion]] pide antes de activar cualquier
cosa.

## [2026-09-01] Primer resultado publicado del registro "opinión" — 4 a 1, y a favor del descartado

Se publicaron **dos shorts en TikTok**, ambos escritos en el registro _opinión
contra corriente_ elegido el 20-ago. **+5 seguidores en el día: 4 para el de la
pregunta en inglés, 1 para el de los defaults de OpenClaw 2.** Sin vistas, o sea
**sin tasa** — señal, no medida. El detalle completo y las advertencias están en
[[absadev]].

**Lo que obliga a anotar aquí:** el ganador es la variante de una pieza de la
**lista de rechazo permanente** de esta misma página (_"junta en inglés"_,
tumbada por _idioma y ambiente, no código_). Se salvó nombrando la herramienta
en cámara, pero su ángulo sigue siendo de dinámica de trabajo, no de código.

**No se cambia la lista de rechazo con un día de datos.** Lo que sí queda
escrito es la pregunta que este dato abre y que la lista no contemplaba:

> El filtro _"esto es de dev"_ fue diseñado para proteger **la identidad del
> canal**. En TikTok, donde el export del 10-ago dejó confirmado que **la
> audiencia es no-dev**, ese filtro puede estar cobrando **alcance**. No son
> objetivos incompatibles, pero tampoco son el mismo objetivo, y hasta hoy esta
> página los trataba como uno solo.

**Condición para tocar el filtro:** que se repita con denominador — tres o más
pares donde la pieza de ángulo no-técnico supere a la técnica **por 1.000
vistas**, no por conteo bruto. Con eso se renegocia la frontera _por
plataforma_ (filtro estricto en YouTube, más ancho en TikTok), no se borra.

⚠️ **Lo que este par no prueba:** ambos eran de opinión, así que **no dice nada**
sobre confesión vs. opinión. Esa condición de refutación sigue abierta.

## [2026-09-02] El usuario recorta el slate del podcast a un solo episodio

Presentado el slate reescrito del 20-ago (4 episodios, cada uno abriendo por un
hecho vivido), el usuario responde: **solo le gustó el #1** ("Subí de sueldo y a
los tres meses estaba peor que antes" → _La carrera de la rata del programador
moderno_ → `024.` en Spotify / _Burnout de programador: por qué subir de sueldo
no lo arregla_ en YouTube). Preguntado qué hacer con #2-4, elige explícitamente:
**grabar solo #1 por ahora; #2-4 quedan en pausa**, no reemplazados ni forzados.

**Esto no es una corrección del slate — es una preferencia del creador que pesa
más que el dato.** Los cuatro temas estaban elegidos por evidencia (oyentes por
episodio, formato comparación, evergreen — ver arriba, 19-ago y 25-ago); nada de
esa evidencia cambió. Lo que cambió es que, puesto a elegir, **al usuario solo le
provoca grabar uno.** Es exactamente la trampa #1 de la doctrina de esta skill:
el dato dice qué funcionó, nunca qué quiere hacer el creador — y aquí gana el
creador.

**Qué queda pendiente, sin decidir todavía:** #2 (maestría vs experiencia, solo,
grabable ya), #3 (chamba gringa, con invitado) y #4 (side project que cobra, con
Emilio) no se cancelan ni se reemplazan — quedan **en pausa**, disponibles si el
usuario cambia de ánimo o si hace falta completar el batch de 4 antes de
publicar. El pool de candidatos del 25-ago (DevTalles: clean architecture,
vibecoding, testing, juniors-en-IA, monorepos, formato-lista) sigue como
reemplazo candidato si se decide sustituir en vez de pausar.

⚠️ **Nota abierta:** grabar un solo episodio rompe la lógica de "batch de 4
grabados por adelantado" de la reactivación del 19-ago (pensada para sostener
1/mes sin depender del ánimo del día). Si esto se repite episodio a episodio, la
cadencia de 1/mes deja de estar protegida por buffer y vuelve a depender de que
el usuario tenga ganas cada vez — el mismo riesgo que la reactivación quería
evitar. No se marca como error, solo como algo a vigilar en el próximo batch.

## Batch grabado 2026-09-04 — 5 reels de Absadev

**Grabados y editados, entregados el 2026-09-07** para captions. Fuente:
`raw/blackicelabs/absadev-reels-2026-09-04-*.csv` (5 CSVs con timecode). El
copy (captions TikTok/IG/YouTube + tags) vive fuera del wiki, mismo criterio
que los batches anteriores — aquí quedan el hecho y sus consecuencias.

| Video                                 | Serie / tema                          | Nota                                                                                                                                                                                                                                                                                                                                                |
| ------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cómo vender mis automatizaciones      | proyecto real (`save_the_date`)       | primer contenido sobre la boda propia como side project: landing (Canva+Claude), validación de boletos, automatizaciones en Python/WhatsApp, agente propio de WhatsApp que reporta confirmaciones. **Cierra sin resolver cómo monetizarlo** — coincide en el tiempo con [[segunda-app-candidatas]] (save_the_date sale al mercado antes del 28-nov) |
| Open Spec                             | Serie 6 — Código por gusto            | ver actualización 2026-09-07 en [[fitexe]]: se grabó **antes** del ciclo propose→apply→archive que la propia página recomendaba esperar — brecha anotada, no corregida                                                                                                                                                                              |
| Sobre ingeniería / Clean Architecture | opinión contra corriente              | formato encuesta directo ("¿qué opinan ustedes?"), el registro que el 20-ago se identificó como el de mejor conversión histórica en este canal                                                                                                                                                                                                      |
| Todavía lees código                   | opinión contra corriente              | responde a un post de X que dice que leer/revisar código ya es obsoleto; ancla en testing (Playwright e2e) y equipo grande; cierra con pregunta                                                                                                                                                                                                     |
| Usa "screen", no "watch"              | Serie 1 — Sobrevivir la chamba gringa | primer material grabado de esta serie desde que quedó en pausa el 2-sep junto al resto del slate #3; error de inglés real en el trabajo, pide otros errores en comentarios                                                                                                                                                                          |

**Tres de los cinco (Clean Architecture, Todavía lees código, en menor medida
Open Spec) son opinión/pregunta directa a la audiencia** — el registro que
domina el batch, consistente con la preferencia declarada el 20-ago. Ninguno
es tip puro sin anécdota, así que ninguno cae en el patrón de _Chamba Gringa_
#1-3 (0.00 SPV, 0 comentarios).

## [2026-09-08] Dos resultados que confirman el registro identidad/journey — y uno que no estaba en ningún batch

Reportado en conversación, **sin export de plataforma** (cifras aproximadas):
el TikTok de **Open Spec** (del batch del 04-sep, arriba) hizo **más de 2,000
vistas, más de 8 seguidores nuevos** (≥4.0/1.000) y "muchos comentarios"; un
segundo TikTok sobre **"mi trabajo ideal"** hizo **más de 1,500 vistas
orgánicas, ≈12 seguidores** (≈8.0/1.000) y, en palabras del usuario, "ayudó
mucho ese tráfico" — sin precisar hacia dónde. Detalle completo y caveats en
[[absadev]].

**Encaja con el patrón, no lo cambia.** Ambos son identidad/journey (FitExe
como historia de cliente pagando; un tema de vocación/carrera), no
comparación técnica ni tip puro — el mismo eje que desde el 10-ago viene
ganando en conversión por encima de alcance. Open Spec, en particular, es la
primera medición real del ángulo #6 de [[fitexe]] en cualquiera de sus dos
versiones.

**Lo que sí es nuevo:** _"mi trabajo ideal"_ no aparece en ningún batch, slate
o script registrado en esta página hasta hoy — es contenido publicado sin
guion previo documentado en el wiki. No cambia la lista de rechazo ni el
mix recomendado (mitad pikacodes por delante), pero deja abierta una pregunta
de proceso: si se van a seguir publicando piezas fuera del ciclo
batch→guion→calendario que esta página documenta, esa página deja de ser el
registro completo de qué se publica.

⚠️ **Sigue sin denominador auditable ni fecha exacta.** Se suma como segunda
señal fuerte (después del par del 01-sep) hacia la condición de refutación de
opinión vs. confesión, pero **ninguno de los dos días de datos separa
registro** todavía — falta el denominador y falta comparar piezas de
confesión con el mismo rigor.

## [2026-09-09] Ángulo nuevo propuesto — "patrones agénticos con Claude" para Flutter

El usuario propone en conversación: _"como dev de Flutter estaría chido que
hagamos videos hablando de patrones agénticos de IA con Claude para trabajar
en apps"_. Es una intención declarada, no un guion ni un batch — se registra
como tal.

**No es un ángulo nuevo, es el que ya ganó.** Encaja en dos series existentes
sin forzarlas: **Serie 2 — "Camino a AI Engineer"** (journey/aprendizaje) y
**Serie 7 — "IA en mi chamba real"** (cómo usa la IA de verdad, qué le
delega). Y ya tiene su primera prueba con número real: el video de **Open
Spec en FitExe** (grabado 04-sep, resultado 08-sep) — spec-driven development
con Claude sobre una app Flutter real — hizo **2,000+ vistas y 8+ seguidores
nuevos, la mejor tasa de conversión medida en TikTok** hasta ahora (≥4.0/1.000
contra la referencia de 1.60/1.000 del 10-ago). Ver [[fitexe]].

**Lo que esto añade, no repite:** hasta hoy el ángulo #6 de [[fitexe]] era
_"escribo docs para que los agentes trabajen en mi repo"_ — una pieza aislada,
condicionada a que existiera un ciclo `propose→apply→archive` completo (lo que
no se cumplió: se grabó igual el 04-sep). Lo que el usuario pide ahora es
distinto en alcance: **convertirlo en línea de contenido recurrente** —
"patrones agénticos" en plural, no un solo video sobre una herramienta. Eso
sí es nuevo, y no tiene todavía ni lista de temas ni batch asignado.

**Por qué el material ya existe, sin grabar nada nuevo desde cero:**
[[fitexe]] es una app Flutter real y en producción donde el usuario ya usa
Claude/OpenSpec a diario — es el mismo argumento de
[[hazlo-tan-bien-que-no-puedan-ignorarte]] que ya se usó para los ángulos de
FitExe: _"así está armada"_, no _"creo que"_. Candidatos concretos, todos
grounded en el repo real:

- Cómo escribir un `openspec/config.yaml` y specs para que Claude las siga.
- Un ciclo `propose → apply → archive` real, de principio a fin, cuando por
  fin ocurra uno (la brecha que el 02-sep ya recomendaba esperar).
- Cuándo Claude se equivoca de arquitectura en Flutter y cómo se corrige
  (hay un caso ya vivido: "corrigió errores de arquitectura existentes",
  09-04).
- Riverpod/Clean Architecture vistos como el contexto que un agente necesita
  para no romper el patrón del proyecto — cruce directo con
  [[clean-architecture-feature-first]].

⚠️ **Un solo dato no es una línea de contenido.** El resultado de Open Spec es
n=1, igual que "mi trabajo ideal" arriba. Antes de comprometer un batch entero
a esto, la condición razonable es la misma que ya rige otras decisiones de
esta página: **un segundo video del mismo ángulo que repita o supere la tasa**
antes de tratarlo como pilar y no como buen resultado suelto. Mientras tanto,
sí califica como candidato fuerte para el próximo batch — más fuerte que
cualquier entrada nueva del pool de comparaciones puras, dado el patrón
identidad/proyecto-real > tutorial genérico que domina esta página desde el
10-ago.

## El embudo, quinta lectura — el retroceso se revierte, con una variable nueva (2026-09-09)

Corrido de `yt_report.py` sobre la ventana 2026-08-10 → 2026-09-06 (28 días, cierra 3 días antes de
correrlo). Cifras completas en el snapshot de [[absadev]] de la misma fecha. Se pidió expresamente
para verificar los cinco puntos que ya sostenía esta página sobre cómo revertir la tendencia.

| Etapa       | 2026-08-26                | 2026-09-02             | 2026-09-06                    |
| ----------- | ------------------------- | ---------------------- | ----------------------------- |
| Acquisition | 3.589 (−26%)              | 4.716 (−9%)            | **5.815 (+27%)**              |
| Activation  | 5 coment./28d 🔴          | 9 coment./28d 🟡       | **12 coment./28d** 🟢         |
| Retention   | −4 neto, SPV −1.11 🔴🔴🔴 | −2 neto, SPV −0.42 🔴  | **+8 neto, SPV 1.38** 🟢      |
| Referral    | 13 shares                 | 11 shares              | 11 shares                     |
| Ritmo       | 20 videos/28d (~5/sem)    | 20 videos/28d (~5/sem) | **13 videos/28d (~3.25/sem)** |

**Primera ventana con Retention positiva desde el 26-ago, y la primera vez que el ritmo cae por
debajo del acuerdo de 3.5/semana en vez de por encima.** Las tres lecturas anteriores (26-ago, 02-sep)
marcaban el mismo diagnóstico sin corrección aplicada — bajar el ritmo era "la recomendación con más
palanca y la menos aplicada" (§ 26-ago). Esta ventana es la primera donde el dato de ritmo se mueve
en la dirección pedida.

⚠️ **Coincidencia, no causalidad confirmada — el mismo aviso del 26-ago se repite aquí en reversa.**
Ritmo bajo y SPV alto se mueven juntos por primera vez; con n=1 no se puede afirmar que bajar el
ritmo _causó_ la recuperación del SPV, sólo que ambos datos, que llevaban meses correlacionados en
la dirección mala, ahora están correlacionados en la buena. Se necesita una segunda ventana para
tratarlo como confirmado.

**Sugeridos sigue exactamente en 0.0%**, sin moverse pese a la mejora en Retention y Activation —
la distribución algorítmica sigue sin depender de lo que mejoró aquí. Búsqueda (35.0%) sigue siendo
el único tráfico que se acumula, tercera ventana seguida sin cambio de fondo.

**El hueco de impresiones/CTR cumple un mes exacto sin cerrarse** (pedido el 10-ago, sigue pendiente
el 09-sep). Se confirmó otra vez que no hay export de Studio en `raw/` y que la API de Analytics no
expone el dato — la pregunta de empaquetado vs. distribución sigue sin poder responderse, y la mejora
de SPV no la resuelve porque mide conversión, no alcance.

**No hay verificación nueva del patrón identidad>comparación con datos de YouTube de esta ventana**:
los videos del batch del 04-sep (Open Spec, RSVP boda, clean architecture, etc.) no cumplen 14 días
hasta el 23–25 de septiembre. La evidencia más reciente de ese patrón sigue siendo la de TikTok
(§ 2026-09-08), no esta corrida.

## Batch propuesto (no grabado) — "Patrones agénticos", 7 shorts + 1 episodio de podcast (2026-09-09)

A petición del usuario, se diseñó un batch de **7 shorts** sobre patrones agénticos de IA con Claude
en FitExe (escala mayor del ángulo #6 de [[fitexe]], ver la sección de arriba del mismo día) más
**1 episodio de podcast**. El guion completo vive fuera del wiki (mismo criterio que los batches
anteriores); aquí quedan los títulos, el ángulo y la decisión pendiente.

| #   | Título                                                                            | Registro                                                                           |
| --- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1   | Le doy specs a Claude antes que código                                            | utilidad/proceso                                                                   |
| 2   | El día que Claude corrigió mi arquitectura sin que se lo pidiera                  | confesión — mayor potencial del lote                                               |
| 3   | Cómo escribo un `openspec/changes/` para que no invente alcance                   | utilidad, ejemplo real                                                             |
| 4   | Riverpod visto por un agente: el contexto que necesita para no romperme el patrón | comparación                                                                        |
| 5   | Lo que NO le confío a Claude en una app con usuarios reales                       | identidad, pone límite                                                             |
| 6   | Vibecoding vs. spec-driven: la diferencia que viví en un día                      | comparación, cruza con [[vibecoding-y-spec-driven-design]]                         |
| 7   | El primer ciclo propose→apply→archive completo                                    | el artefacto pendiente desde el 02-sep en [[fitexe]] — solo grabable cuando ocurra |

**Podcast:** _"Cómo trabajo de verdad con un agente de IA (no en una demo)"_ — candidato para
reemplazar uno de los slots en pausa (#2-4) del slate actual del podcast (ver sección del 02-sep).
Cold open con el mismo incidente del short #2, cierre sin CTA de suscripción (misma regla que
"9 años, 0 consistencia").

> **Actualización 2026-09-10 — guion corregido con terminología real.** El primer borrador del
> podcast (en conversación, antes de esta ingesta) nombraba 4 arquitecturas de forma libre. Con
> [[patrones-diseno-agenticos]] ya en el wiki (fuente de la taxonomía: episodio 269 de [[devtalles]]),
> el guion se reescribió sobre las categorías reales: **ReAct** y **Plan and Execute** (patrones de
> agente único), **Orchestrator/Worker** (multiagente), y **Context Offloading vía RAG sobre el
> repo** (memoria/optimización, la respuesta más directa a la alucinación de las cuatro). El guion
> completo vive fuera del wiki, mismo criterio que los shorts.
>
> **Corrección del mismo día — atribución en cámara.** El usuario pidió explícitamente **no
> mencionar a DevTalles en el episodio**: quiere el contenido de su propia autoría, y el origen real
> de haber aprendido esto es **un curso que tomó en el trabajo** ([[slalom]]), no el podcast de
> referencia. DevTalles se usó únicamente como **referencia de investigación interna** para
> estructurar y nombrar correctamente los patrones — no aparece ni debe aparecer citado en el guion
> ni en redes. El cold open y el cierre se reescribieron para anclar el origen en el curso de
> Slalom, no en un podcast ajeno.
>
> Candidatos para una segunda temporada del mismo episodio o para los shorts #1-7: **Approval Gates**
> y **Rails** (ya instanciados por OpenSpec en [[fitexe]], sin video propio todavía) y **Circuit
> Breaker** (la respuesta estructural al riesgo de ReAct sin límite de pasos, mencionado en el
> podcast pero sin ejemplo real todavía).
>
> **Segunda corrección, mismo día — OpenSpec necesita su propio momento explícito.** La primera
> versión reescrita lo mencionaba solo entre paréntesis dentro de "Approval Gates + Rails" y el
> usuario lo notó. OpenSpec **no es una fuente externa** (no aplica la regla de no citar
> referencias) — es la herramienta real que el usuario ya usa, y de hecho instancia varios patrones
> a la vez: **Plan and Execute** (specs completas antes de generar), **Approval Gates + Rails**
> (el ciclo propose→apply→archive) y parte de **gestión de memoria** (specs archivadas quedan como
> contexto para la próxima sesión). El guion final la nombra explícitamente en al menos tres
> momentos, no una sola vez de pasada — coherente con que es justo el ángulo que ya dio el mejor
> resultado medido (2,000+ vistas, 8+ seguidores, 08-sep).

⚠️ **Colisión de calendario, marcada y no resuelta.** El batch #7 (9 shorts, 14→30-sep) y los 7
clips del episodio 024 (24-sep→6-oct, 3 redes) **ya ocupan el calendario de shorts hasta principios
de octubre**. Añadir este batch en paralelo repite el patrón de sobre-extensión ya señalado varias
veces en esta página (dos slates vivos a la vez, batches del 18-ago y del DM de Instagram
compitiendo por semana). **Recomendación dada, no decisión tomada:** grabar ahora para tener el
guion listo, pero publicar después del 30-sep — o, si el usuario prefiere adelantarlo, decidir
explícitamente qué sale del calendario actual para hacerle espacio.

⚠️ **Sigue siendo n=1.** El resultado de OpenSpec (2,000+ vistas, 8+ seguidores, 08-sep) es el único
dato real de este ángulo. Se sugirió grabar primero los shorts #2 y #6 (mayor potencial de
identidad/conversación) y decidir el resto según respuesta, en vez de comprometer las 7 piezas de
una — condición ya anotada arriba, no nueva.

## [2026-10-07] Serie de noviembre — "FitExe con IA" (8 shorts) + calendario del 2 al 27-nov

> ⚠️ **2026-10-15: reemplazada por completo, sin haberse grabado.** Lo decidió el usuario. Noviembre ahora es el
> [[batch-noviembre-2026-shorts]]: 12 shorts en tres ramas (humor, identidad y utilidad), todos con material de
> los episodios 026–028, y sin clips en el calendario. Esta sección queda como estaba, como registro y como banco.

**Pedido del usuario (2026-10-07):** hacer la siguiente serie partiendo del video de OpenSpec en
FitExe (_"a este video le fue muy bien"_), y dejar noviembre programado desde octubre porque en
noviembre _"solo tengo boda"_.

### Por qué este ángulo, con datos (no solo con la impresión)

- **TikTok, 100% orgánico** (no es de los dos promocionados, ver [[absadev]]): 2,437 vistas, 94 likes,
  **9 comentarios** y 9 shares (`raw/blackicelabs/absadev-tiktok-2026-10-07/Content.csv`). Su tasa de
  comentarios (**0.37%**) es **la más alta medida sin pago**, por encima incluso del promocionado
  "Acepté el trabajo que no quería" (0.24%).
- **YouTube:** "Probe open spec en un side project" da **8.85 subs por cada 1,000 vistas** en sus
  primeros 14 días. Es el mejor de los videos con volumen real del reporte del 2026-10-07
  (`raw/blackicelabs/absadev-yt-report-2026-10-07.txt`). n chico (148 vistas, +1).
- Con la regla _identidad > utilidad_ de vuelta a hipótesis, este video es el mejor dato orgánico
  que queda, y **mezcla los dos registros**: caso propio + algo que se puede copiar.

⚠️ **La segunda prueba del ángulo ya está programada.** El 2026-09-09 se pidió _"un segundo video del
mismo ángulo que repita o supere la tasa"_ antes de tratarlo como pilar. Los 4 shorts de OpenSpec/IA
que salen del **12 al 18-oct** (los del batch de patrones agénticos, ver arriba) son esa prueba.
**Leerlos hacia el 25-oct, antes de la segunda sesión de grabación.** Si no repiten, se cambian los
episodios 5–8.

### La serie: Serie 7 aplicada a FitExe, numerada

No es una serie nueva. Es **Serie 7 "IA en mi chamba real"** sobre el material de [[fitexe]], con
nombre y número para que funcione el mecanismo de retención. Formato de título (regla del 14-ago):
**búsqueda primero, serie al final**, p. ej. _"¿Por qué mis usuarios no podían recuperar su
contraseña? | FitExe con IA #1"_.

Cada episodio sale de un **artefacto real del repo** `app_fitexe` (revisado el 2026-10-07), no de
una idea. Van alternados por registro, **4 de identidad (I) y 4 de utilidad (U)**, para medir en
noviembre qué convierte en cada red, ahora que la regla anterior quedó contaminada por la promoción.

| #   | Reg. | Título de trabajo                                                             | Artefacto real                                                                                                                                                                                                                                                                                                                                                                                                  |
| --- | ---- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | I    | Mis usuarios no podían recuperar su contraseña (por una línea de un tutorial) | `openspec/changes/fix-password-reset-redirect-url/`: el reset mandaba el redirect del quickstart de Supabase (`io.supabase.flutterquickstart://`), Supabase lo descartaba y **el atleta bloqueado no tenía forma de volver** (issue #46). Fix del 22-sep (`e0e73be`)                                                                                                                                            |
| 2   | U    | Errores que tu usuario sí entiende: de FE001 a FE013                          | el proposal archivado del 03-sep: las RPC de reservas devuelven códigos específicos (lleno, ya empezó, membresía inválida, fuera de plazo) que se muestran **legibles, no como "error genérico"**                                                                                                                                                                                                               |
| 3   | I    | El webhook de Stripe que nunca llegó                                          | `documentation/stripe_bug_context_export.md`: en Test Mode `account.updated` no llegaba, el portal decía éxito y se quedaba en "Stripe no vinculado" → verificación activa con `checkStatus`                                                                                                                                                                                                                    |
| 4   | U    | Cómo le paso un bug a Claude en un archivo, no en el chat                     | el mismo documento abre con _"Usa este archivo para pasarlo de contexto en otra conversación"_: **Context Offloading** de [[patrones-diseno-agenticos]] hecho a mano                                                                                                                                                                                                                                            |
| 5   | I    | Te enseñé OpenSpec a medias. Este es el ciclo completo                        | `openspec/changes/archive/2026-09-03-add-class-scheduling-mobile/` + `openspec/specs/class-schedule-mobile/`: el **propose → apply → archive** que el reel del 04-sep no alcanzó a mostrar (ver [[fitexe]])                                                                                                                                                                                                     |
| 6   | U    | Por qué Claude escribe código que parece mío                                  | el proposal pide el módulo nuevo _"mirroring `movements`"_: la estructura por feature ([[clean-architecture-feature-first]]) es el contexto que el agente copia                                                                                                                                                                                                                                                 |
| 7   | I    | Así se ve de verdad construir una app con trabajo de tiempo completo          | `git log` de `app_fitexe` (revisado el 2026-10-07): **127 commits del 22-jul-2025 al 22-sep-2026**, con meses de 25 (ago-25) y meses de 1 (ene-26) o 2 (nov-25, mar-26, may-26, ago-26); **66 de 127 hechos entre las 7 p.m. y las 7 a.m.**; el martes es el día fuerte (38) y el domingo casi no existe (3). Cruza con el _"9 años, 0 consistencia"_ de [[absadev]]: el mismo patrón de rachas, pero en código |
| 8   | U    | Contrato primero: mi app web y mi app móvil no se rompen entre sí             | `fitexe-contracts` (tag `contract-v1-class-scheduling`): el portal crea las clases y la app solo consume el contrato, _"sin tabla, RLS ni RPC nuevas"_                                                                                                                                                                                                                                                          |

**Cambio del mismo día en el 7.** La primera versión era _"Tenemos un gimnasio pagándonos"_, y el
usuario avisó que **ya está publicado**: es _"Por fin nos están pagando: Fitexe, el software para
gimnasios…"_, del 11-ago en YouTube (`raw/blackicelabs/absadev-youtube-api-2026-10-07.md`). Se
reemplazó por la historia del ritmo real de commits.

- ⚠️ Los commits miden actividad en este repo, no horas. El portal web está en otro repo y no
  se cuenta. En cámara se dice "commits", no "horas trabajadas".
- ⚠️ El guion no puede atribuirle a la IA el repunte de septiembre (10 commits). Coincide con
  OpenSpec, pero eso no prueba que lo haya causado.

**Suplente del 7:** _"Lo que encontró Claude al escribir los tests del AuthRepository"_. Existe el
commit `119cb71`, pero no se sabe qué encontró: necesita la historia del usuario antes de guionizarse.

**Descartados:**

- **Garmin/Strava:** `smartwatch-integration.md` está en _"Planificación"_. Sería anunciar algo no
  empezado, justo lo que la regla de Swift prohíbe.
- **"Lo que no le delego a Claude":** ya lo cubre el clip 6 del [[episodio-028-patrones-agenticos]].
- **"Claude corrigió mi arquitectura":** sale el 15-oct.

### Calendario del 2 al 27-nov (las 3 redes, lunes/miércoles/viernes = 3 por semana)

Los clips de podcast **reemplazan** slots, no se apilan (condición #1 del 19-ago). Solo van los
elegidos: del 027 el 1 contra el 7 ([[episodio-junior-sin-ia]]) y del 028 el 3 y el 5, que se
entienden sin el episodio y no repiten historias de la serie.

| Semana    | Lunes                | Miércoles   | Viernes              |
| --------- | -------------------- | ----------- | -------------------- |
| 2–6 nov   | FitExe con IA #1 (I) | clip 027 #1 | FitExe con IA #2 (U) |
| 9–13 nov  | #3 (I)               | clip 028 #3 | #4 (U)               |
| 16–20 nov | #5 (I)               | clip 027 #7 | #6 (U)               |
| 23–27 nov | #7 (I)               | clip 028 #5 | #8 (U)               |

**Total: 12 shorts en 4 semanas, 3 por semana**, debajo del techo de 3.5. Todo programado antes del
**31-oct**. La boda es el 28-nov y el último slot es el 27.

### Producción (dentro de las 4–6 h por semana)

- **Sesión A (~17–18 oct):** #1–#4. Bloque auth + Stripe, todo del mismo material.
- **Sesión B (~24–25 oct):** #5–#8, **después de leer** los shorts del 12–18 oct.
- **B-roll:** grabación de pantalla de los archivos de OpenSpec y del código. ⚠️ Nunca `.env`, keys de
  Supabase/Stripe ni `firebase_options.dart` en pantalla.
- **Opcional, si sobran horas:** un video largo buscable, _"OpenSpec con Claude en una app Flutter real:
  de la propuesta al archive"_ (~10 min, pantalla), publicado con el #5. Es el formato que más
  convierte en YouTube (ver [[absadev]]). Los Shorts de la serie lo ligan como video relacionado.

### Cómo se mide (corte el 2-dic)

- **Sin promoción pagada en noviembre.** Si no, se repite la contaminación del 9-sep.
- ~~**YouTube:** `yt_report.py` sobre la ventana del 2 al 29-nov. Éxito: SPV ≥ 1.7; cambio de escalón:
  ≥ 3.0. Más la comparación I vs U a misma edad.~~ _(criterio del 07-oct, sustituido el 15-oct; ver abajo)_
- **YouTube, criterio vigente (decidido por el usuario el 2026-10-15):** se comparan **los shorts entre sí**,
  ya no las métricas del canal.
  - **Por qué cambia:** el SPV del canal lo mueven los largos y el catálogo, porque el largo convierte
    ~17 veces más que el short. Con ese criterio, la serie no se podía medir. Ver la sexta y la séptima
    lectura.
  - **Qué se mide:** para cada uno de los 8 shorts, en sus **primeros 7 días**: _% eligió verlo_, subs
    netos por cada 1,000 vistas, vistas y comentarios. Se pide a Ask Studio o al export de Studio.
  - **La comparación:** las medianas de los 4 de identidad contra los 4 de utilidad.
  - **La referencia** son los shorts del 15-sep al 12-oct grabados a propósito: **52% eligió verlo y
    0.47 subs por cada 1,000**. El piso son los clips de podcast: 29% y 0.
  - **Éxito:** la serie supera la referencia. **Cambio de escalón:** el doble (≥ 0.9 subs por cada
    1,000).
  - ⚠️ **Los subs por short van a ser 0 o 1**, así que ese número es ruidoso. La señal más estable es
    el % eligió verlo, y es la que pesa si las dos no coinciden.
  - **Fecha de lectura: 4-dic**, no 2-dic, para que el último short (27-nov) complete sus 7 días.
  - ⚠️ **[2026-11-19] Cambio de medición a mitad del batch** (Ask Studio, `raw/blackicelabs/youtube-ask-studio-28d-2026-11-19.md`).
    Desde el **16-nov** una vista de Short cuenta en cuanto empieza a reproducirse. Por eso los shorts del 2 al 13-nov
    y los del 16 al 27-nov no se cuentan igual en vistas ni en subs por cada 1,000. **Propuesta (pendiente del usuario):**
    que decida el % eligió verlo, que ya era la señal que pesaba más, y comparar las ramas solo dentro de la misma semana.
    Otro factor que no se controla: en la ventana salieron ~31 videos, no los 12 del plan (ver el snapshot del 19-nov en [[absadev]]).
  - `yt_report.py` del canal se sigue corriendo como contexto, pero ya no decide nada.
  - ⚠️ **Mismo día, más tarde:** la serie FitExe se reemplazó por el [[batch-noviembre-2026-shorts]]. El método
    no cambia, pero se aplica a **tres ramas de 4** (H, I, U), y se agrega la comparación de U1 contra el clip de
    /compact.
- **TikTok e Instagram:** el export no trae seguidores, así que hace falta la captura de
  **nuevos seguidores por video** (TikTok) y de **follows por reel** (Instagram) de los 12.
- **Lo que decide:** si un registro convierte el doble que el otro en dos redes, se adopta. Si no hay
  diferencia, ninguna regla vuelve a darse por buena con n chico.

**Guiones de producción de los 8:** [[serie-fitexe-con-ia]].

## [2026-10-07] Pool de comparaciones móviles para el podcast — la línea de "Flutter vs React Native"

**Pedido del usuario (2026-10-07):** buscar más comparaciones de tecnologías móviles en la línea de
Flutter vs RN para [[blackicelabs-podcast]].

**Por qué esta línea, con datos:** "Flutter vs React Native 2026" (YouTube, 09-feb) sigue sumando
**+5 suscriptores en el último mes con 684 vistas**, más que cualquier video nuevo del periodo
(`raw/blackicelabs/absadev-youtube-api-2026-10-07.md`). El canal vive de Búsqueda (33.4%), y en el
podcast también rindió (top-6 por plays). Es **Serie 3 "Comparaciones sin choro"** en formato largo.

**Regla del pool (2026-08-25):** cada candidato declara su artefacto. Todos salen del stack real de
[[fitexe]], así que el diferenciador es _"lo elegí y vivo con la consecuencia"_, no _"leí benchmarks"_.

| #   | Título (búsqueda primero)                                              | Ángulo propio                                                                       | Artefacto en pantalla                                           | ⚠️ Antes de grabar                                                                                  |
| --- | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| A   | Flutter vs React Native, un año después: con una app en producción     | la secuela del video que más convierte, ahora con 14 meses de FitExe                | `app_fitexe` (127 commits), Impeller activado, App Distribution | qué opinión de febrero cambió y cuál no: la decide el usuario                                       |
| B   | ¿Por qué no hice todo en Flutter? Flutter vs React para web            | la app es Flutter, el portal de coaches React/Vite y la landing Astro               | los tres repos + `fitexe-contracts`                             | [RELLENAR: por qué se eligió React para el portal]                                                  |
| C   | Supabase vs Firebase: por qué mi app usa los dos                       | Supabase es todo el backend; Firebase solo mensajería y distribución de pruebas     | `pubspec`, las Edge Functions, el script de App Distribution    | ninguno: el stack está en el repo                                                                   |
| D   | Stripe vs compras dentro de la app para cobrar suscripciones           | FitExe cobra membresías de gimnasio con Stripe Connect desde el portal              | `stripe_bug_context_export.md`, los tres estados del portal     | ⚠️ **verificar las reglas actuales de Apple y Google** para servicios físicos antes de afirmar nada |
| E   | Flutter vs SwiftUI: ¿vale la pena aprender nativo si ya sabes Flutter? | ya publicó "Una semana con Swift"; la licencia de Apple (US$100) es para FitExe iOS | el proyecto Xcode de la semana de Swift                         | ⚠️ la promesa de Swift está pausada: es una comparación, **no anunciar un arco**                    |
| F   | Riverpod vs Bloc en una app real                                       | FitExe usa Riverpod como estado + inyección de dependencias                         | providers reales del repo                                       | [RELLENAR: ¿hay experiencia propia con Bloc? Si no, no pasa el filtro]                              |

**Solo para shorts (demasiado nicho para un episodio):** _AutoRoute vs GoRouter_ (FitExe usa AutoRoute)
e _Impeller vs Skia_. Este último trae una historia real: el commit `aad9bad` (07-abr-2026) corrigió
el nombre del meta-data de Impeller en el `AndroidManifest`
(`io.flutter.app.android.EnableImpeller` → `io.flutter.embedding.android.EnableImpeller`).

**Descartados:**

- **Kotlin Multiplatform y Expo:** no hay artefacto propio, serían comparaciones de lectura.
  Mismo filtro que rechazó 8 de 9 propuestas el 20-ago.

**Formato:** cada comparación en **5 rondas** (rendimiento · experiencia de desarrollo · costo ·
ecosistema · lo que me arrepiento). Es el formato-lista del candidato F del 25-ago: **cada ronda
es un clip ya marcado**, sin tener que buscarlo después de grabar.

**Guiones de los 6:** [[podcast-comparaciones-moviles-guiones]].

**Orden recomendado:** A primero (repite el tema y la búsqueda que ya funcionan), luego C (cero
pendientes), luego B. El podcast va a 1 por mes, y noviembre ya está lleno con la serie y la boda:
**A sería el episodio de diciembre**, grabado después del 2-dic con la lectura de noviembre en mano.

## [2026-10-15] Ask Studio propone 4 pilares y un "system prompt" para guiones: qué ya estaba, qué choca

> Fuente: `raw/blackicelabs/youtube-ask-studio-feedback-2026-10-15.md`, la IA de YouTube Studio
> (confianza baja como análisis). Las cifras y el diagnóstico del short /compact están en [[absadev]]
> y en [[episodio-028-patrones-agenticos]]. **Ángulo desde el que comprimí:** contra lo que ya está
> decidido en esta página. No la leí como estrategia nueva.

### Sus pilares contra los nuestros

| Ask Studio                            | Dónde ya vive en este wiki                                                                                         |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| A — La realidad del programador       | registro de identidad / "lo que me pasa" (20-ago), [[episodio-024-carrera-de-la-rata]], [[episodio-junior-sin-ia]] |
| B — IA aplicada a código real         | [[serie-fitexe-con-ia]] (noviembre), [[episodio-026-flujo-freelance-claude]]                                       |
| C — Patrones agénticos y arquitectura | línea del 2026-09-09, [[patrones-diseno-agenticos]], [[episodio-028-patrones-agenticos]]                           |
| D — Flutter vs RN / mobile            | pilar 2 (Comparaciones, 16-jul), pool de comparaciones móviles (07-oct)                                            |

- **Convergencia:** los cuatro ya existen. La plataforma no descubre una línea nueva. Lo que hace es
  confirmar, desde los comentarios, las que ya están en el calendario. Esa es la parte útil.
- ⚠️ **Lo que no aparece en su lectura es la apuesta de posicionamiento:** el pilar 1, _sobrevivir la
  chamba gringa_, que era el monopolio frente a @devcaress. Puede ser porque casi no se ha publicado de
  eso (el 026 con invitado sigue sin grabarse) o porque no conecta. **Con este dato no se puede saber
  cuál de las dos**, así que no se toca. Queda como pregunta abierta.

### Sus 4 reglas de guion

1. **Tono de trinchera, no corporativo:** ya estaba. Es el consejo de [[daniel]] del 20-ago.
2. **Gancho en los primeros 5 s:** ya estaba, y más estricto (0–3 s en el formato por beats).
3. **Nada de analogías fuera de tema al inicio:** esto sí es nuevo como regla, y sale del caso
   Hidalgo. Ojo con el alcance: Hidalgo no estaba al inicio sino en 0:32. La regla que de verdad
   respalda el caso es _"una analogía fuera de dominio necesita llegar ya anclada al problema técnico"_,
   y es una opinión de la IA con n=1.
4. **CTA para suscribirse "rumbo a los 10K":** ⚠️ **choca con dos cosas registradas.**
   - Los CTA acordados son de fricción (comentario y share), porque el cuello que se diagnosticó es
     Activation y porque la Serie 4 vive de los comentarios.
   - 10K es el marcador, no el premio, y pedir el sub "por la meta" convierte la meta en el mensaje.
   - Lo que sí tiene a favor: ataca directamente Retention, que es el muro.
   - **No se agrega a noviembre:** la [[serie-fitexe-con-ia]] ya mide identidad contra utilidad, y meter
     una segunda variable en la misma ventana confunde las dos. Si se quiere probar, que sea después
     del corte del 2-dic. Esa decisión es del usuario.

### Sus 4 ideas, mapeadas a líneas existentes (no hay serie nueva)

- **"Un agente autónomo programa una app Flutter por 24 h":** cae en la línea de patrones agénticos.
  ⚠️ Pero contradice lo que el 028 defiende en cámara (Approval Gates; _"lo que nunca le dejo a Claude"_).
  Sólo funcionaría planteado como experimento de lo que pasa _sin_ gates, y no hay artefacto.
- **"Ser Senior ya no te garantiza nada":** cae en el registro de opinión, junto al 027. Además tiene
  material real: el ascenso a Senior de dic-2026 en [[slalom]].
- **"Migrar una app de React Native a Flutter con Claude Code":** cae en el pool de comparaciones
  móviles. No existe una app RN propia que migrar, y la regla es no grabar sin artefacto real.
- **"Mi primer servidor MCP":** cae en la línea de patrones agénticos (Tool). En el wiki no hay
  ningún MCP propio construido, así que hoy no es grabable.

**Recomendación:** no cambiar nada del calendario de noviembre. Lo único accionable de inmediato es la
regla de corte de clips que salió del /compact: **entrar en una frase con sujeto y salir en una
afirmación.** Se aplica a los clips de reserva del 027 y del 028 sin costo extra de horas.

## [2026-10-15] El embudo, sexta lectura: el largo convierte 17 veces más que el short, y lo que falla es el CTR

> Fuente: `raw/blackicelabs/youtube-ask-studio-shorts-y-largos-2026-10-15.md` (primera parte, cuadra con
> la API). El detalle por video está en [[absadev]], snapshot del 2026-10-15. ⚠️ Las cifras son de
> **vida corta**. Lo de vida larga es la regla que sale al final.

**Hechos:**

- **Shorts** (17 videos, 15-sep → 12-oct): 9,083 vistas y **+2** subs, o sea 0.22 por cada 1,000.
  - Clips del podcast: 0 por cada 1,000 y 29% eligió verlo.
  - Shorts grabados a propósito: 0.47 por cada 1,000 y 52% eligió verlo.
- **Largos** (4 videos, 90 días): 2,137 vistas y **+8** subs, o sea **3.7 por cada 1,000**. Está por
  encima del 3.0 que este wiki llama "cambio de escalón".
- **El CTR de los 4 largos va de 1.75% a 2.83%**, todos por debajo del 3.86% del canal (09-sep).

**El embudo, actualizado:**

- **Retention**, el muro, **no es un problema de todo el canal: es de formato.** El largo sí retiene;
  el short no.
- El cuello de botella del largo está antes de Retention, **en el clic**: es Acquisition del largo.
  > ⚠️ **Corregido por la tarde** (séptima lectura): en Browse el CTR está bien (4.2–4.5%). Lo que
  > falta son impresiones, no clics.

### ⚠️ La doctrina de dos títulos (19-ago) cumple su condición de refutación

La condición era: _"si los títulos de YouTube no superan la línea base de CTR del canal, la doctrina se
reescribe"_. **Ninguno de los 4 la supera.** Y el dato es peor que eso:

- Los 3 que llevan título de búsqueda al estilo YouTube (_"Cuánto cobrar…"_ 2.03%, _"¿Alcanza el plan de
  $20…?"_ 1.75%, _"Un junior no necesita…"_ 2.37%) quedan **por debajo** del único que salió con el
  título al estilo Spotify.
- Ese es _"La carrera de la rata del programador moderno"_, con **2.83%**. El título de búsqueda que se
  había planeado para él (_"Burnout de programador: …"_) no se usó.
- Con n=4, temas distintos, edades distintas (el 027 tiene 3 días) y miniaturas que no conocemos,
  esto **no prueba lo contrario**. Pero la hipótesis ya no tiene a su favor ni un solo dato.
- **Se mantiene escrita como estaba arriba.** La corrección es esta nota.

### ⚠️ "El podcast es fábrica y no motor de crecimiento" (19-ago): corregido a medias

- La parte de "fábrica" se refería a los clips, y **se confirma de más**: 7 clips, 0 subs.
- La parte de "no es motor" **se invierte** para el episodio largo: es lo que más convierte del canal.
- Según este dato, el podcast **es** el motor, siempre que el episodio llegue a ver la luz.

### Qué cambia (son recomendaciones; la decisión es del usuario)

1. **El dinero está en el empaque del largo, no en hacer más shorts.**
   > ⚠️ **Corregido por la tarde:** la premisa (CTR bajo = empaque malo) era falsa, porque el CTR
   > bajo es efecto de la mezcla de fuentes. Se mantiene la otra mitad, "no hacer más shorts". Ver la
   > séptima lectura.
   - Con las mismas impresiones, pasar del ~2.3% al 3.9% del canal serían ~70% más vistas largas, y
     esas vistas ya convierten. Es aritmética mía, no un pronóstico.
   - Además **resta horas en vez de sumarlas**: cuesta menos cortar 7 clips por episodio y dedicar ese
     tiempo a 2–3 miniaturas y títulos que se puedan probar con _Test & Compare_ de Studio.
   - La cadencia de ~8.3 videos por semana del 07-oct ya rebasaba el techo de 3.5 que se había fijado.
2. **Bajar la prioridad de los clips de reserva del 027 y 028.** No se trata de prohibirlos (traen
   alcance), pero no se cuentan como motor de suscriptores. Si se cortan, que sea con la regla de entrar
   con sujeto y salir con afirmación.
3. **⚠️ La medición de noviembre está mal calibrada** para una serie que es solo de shorts.
   - El criterio de "SPV del canal ≥ 1.7" va a medir sobre todo si sale un episodio largo en
     noviembre y cómo rinde el catálogo, no la [[serie-fitexe-con-ia]].
   - Propuesta: comparar identidad contra utilidad **dentro de los shorts**, con _% eligió verlo_ y
     subs por cada 1,000.
   - Y usar como referencia los **0.47** de los shorts grabados a propósito, no el 1.7.
   - **No lo cambio sin que el usuario lo confirme.**

**Vida larga (regla que sale de aquí, n todavía chico; ⚠️ sustituida por la tarde, ver la séptima lectura):** en este canal, **el short sirve para alcance y
el largo para comunidad.** Se juzgan con métricas distintas: % eligió verlo en el short, CTR más subs por
cada 1,000 en el largo.

## [2026-10-15, tarde] El embudo, séptima lectura: al largo le faltan impresiones, no clics

> Fuente: `raw/blackicelabs/youtube-ask-studio-trafico-retencion-audiencia-2026-10-15.md`. El detalle
> está en [[absadev]]. **Corrige partes de la sexta lectura** (escrita esta misma mañana); las
> correcciones van anotadas allá, junto a cada punto.

**Hechos que cambian la lectura:**

- En Browse, el CTR del largo ya asentado está en **4.2–4.5%**, por encima del 3.86% del canal. El CTR
  total sale bajo por las impresiones de Sugeridos.
- **Búsqueda le da al largo nuevo el 1–2% de sus impresiones, y Shorts el 0%.**
- **Retención:** ~60% sigue viendo a los 30 s, **con y sin cold open**.
- **Audiencia:** **35% tiene 45 o más y 1.7% tiene entre 18 y 24.** Las vistas son 77% de gente nueva.

**El embudo, actualizado:** en el largo, **el problema es Acquisition**: le llegan pocas impresiones y
casi todas de quien ya conoce el canal. Activation (el clic) y Retention (los subs) están bien.

### La doctrina de dos títulos, otra vez: la premisa se cae

- La refutación de la mañana (CTR por debajo del canal) **se queda corta**. El problema de fondo es que
  la doctrina daba por hecho que el largo llega por Búsqueda (_"frío, llegando por búsqueda"_).
- Para los episodios de opinión **eso no pasa**: llegan por Browse, a gente que ya conoce el canal.
- Un título armado para la consulta de búsqueda está optimizando una superficie que no le manda
  impresiones a estos videos.
- **La doctrina sigue siendo válida sólo para temas que alguien busca.** El único caso con dato es
  Flutter vs RN, con 6.58% de CTR.

### Recomendación (la decisión es del usuario)

1. **Los próximos largos, del pool de comparaciones** ([[podcast-comparaciones-moviles-guiones]]: ya
   hay 6 guiones, A–F).
   - Es la única línea con dato de que **Búsqueda la encuentra**: el catálogo de Flutter vs RN sigue
     dando subs meses después.
   - Es la forma que el usuario dijo que más se siente él (pilar 2, 16-jul).
   - Ya está escrita, así que **no suma horas**.
   - Los episodios de opinión no se dejan: siguen siendo los que convierten en Browse. Se trata de
     alternar.
2. **Clips del podcast en YouTube: bajarlos a 0–1 por episodio.** Llevan 0 subs, 0 vistas mandadas al
   largo y 0 comentarios. Las horas que liberan van al punto 1.
   - En TikTok e Instagram el balance es otro (alcance) y **no se decide aquí**.
3. **La medición de noviembre** sigue con la propuesta de la mañana, pendiente del usuario. Se le suma
   un dato: los shorts tienen ~0 comentarios, así que en YouTube la Serie FitExe no se puede medir por
   Activation.

### ⚠️ La edad: dato que no decide nada por sí solo

- 35% tiene 45 o más y casi no hay juniors. Pesa sobre temas pensados para juniors: el 027 se le habla a
  alguien que casi no está en el canal.
- Pero **el dato dice quién llega, no a quién quiere hablarle el usuario** (trampa #1 de la skill de
  analytics, el caso San Gabriel). Se registra, no se convierte en regla.
- Con esto se cierra la pregunta abierta del 19-ago.

**Vida larga (sustituye la regla de la sexta lectura):** en este canal, el short da alcance sin comunidad.
El largo de opinión convierte, pero sólo llega por Browse. **El único formato que trae gente nueva al
largo es el que alguien busca.**

## [2026-10-15, noche] Batch de largos: las 6 comparaciones, 2 por mes desde diciembre

**Pedido del usuario:** _"hagamos un nuevo batch de videos largos con todo lo que sabes ahora"_, después de
preguntar si los shorts lo acercan a los 10K. La respuesta a eso fue no: unos 3–6 subs por los 12 shorts.

**Decisión:** el batch no es nuevo, es **el pool de comparaciones A–F con los ajustes v2**
([[podcast-comparaciones-moviles-guiones]]). La séptima lectura dice que es la única línea larga con
evidencia de que la Búsqueda la encuentra. Inventar temas nuevos con los guiones ya escritos sería la
sobreextensión de siempre.

- **Cadencia:** el podcast pasa de 1 a **2 episodios por mes**. Las horas salen de dejar de cortar clips
  para YouTube.
- **Orden:** C → E → A → B → D → F, del 9-dic al 17-feb. A va en enero para salir como _"2027"_.
- **Grabación por adelantado** (corrección del usuario, el mismo día): C, E, A y B se graban en **una sola sesión
  ~25-oct**, para tener 2 meses de colchón y grabar con menos estrés. Editar va aparte, en bloques, antes de cada
  publicación.
- **Ajustes de la v2:**
  - Los primeros 30 s responden la búsqueda.
  - El intro de podcast sale de la versión de YouTube.
  - Capítulos por ronda.
  - Términos definidos en una línea.
  - El cierre anuncia la siguiente comparación y pide la suscripción por eso.
- **Medición:** % de impresiones desde Búsqueda ≥ 10% y subs sostenidos del día 29 al 90. Primera
  lectura a mediados de febrero.
- **Aritmética de por qué esta línea** (ilustrativa, n=1): si cada comparación se comporta como Flutter vs
  RN 2026 (+5 subs al mes, meses después), 10 episodios llevarían el ritmo de +22 a ~+70 cada 28 días. Eso
  baja los 10K de ~7 años a ~2.5. **No es un pronóstico**: es el argumento de por qué vale la pena medir
  esto antes que cualquier otra cosa.

## Serie 11 — "Nunca reescribas desde cero" (guionizada 2026-09-21)

Banco de ideas: un ensayo clásico de ingeniería de software (Joel Spolsky, "Things You Should
Never Do, Part I", 2000) pegado por el usuario, ver [[nunca-reescribas-desde-cero]] y la fuente en
`raw/blackicelabs/joel-spolsky-things-you-should-never-do-2026-09-21.md`. Encaja en el pilar
**⚙️ TypeScript real de trabajo / craft de ingeniería**, no en Series 3 (Comparaciones sin choro) —
de las seis ideas del ensayo, solo una es un comparativo A/B; el resto es narrativa de caso,
psicología del programador y consecuencia, que es la forma de una **serie numerada con arco**
(como Series 1 y 5), no de un comparativo suelto por video. Decisión tomada con el usuario
2026-09-21: serie nueva de 6 partes.

**Ancla real (regla de atribución vigente — ver la corrección de [[devtalles]] del 2026-09-10, no
acreditar fuentes de investigación en cámara):** [[sistema-mp-app]] documenta una migración
incremental real y en curso — la app web sigue en React/CRA en producción mientras la v2 en
Next.js está "en migración, sin publicar", conviviendo con la anterior en vez de sustituirla de
golpe. Es el caso propio del usuario más cercano a la tesis del ensayo, confirmado por él mismo el
2026-09-21 como el ancla a usar. A diferencia de DevTalles, el ensayo de Spolsky se cita igual que
este canal ya cita libros en otros episodios (ej. episodio 027, "4 libros y medio") — no es un
competidor de formato, así que nombrarlo en cámara no compromete la autoría; lo que no se hace es
presentarlo como si la idea naciera de una investigación encargada, cuando en realidad nace de algo
que el usuario leyó y le resonó por lo que está viviendo en Sistema MP ahora mismo.

**Decisión 2026-10-05 — dos anclas, no una.** El usuario pidió usar [[fitexe]] **y** [[margarita-posada]] /
[[sistema-mp-app]] como origen de la serie. Consecuencias:

- **Sistema MP:** ancla vigente (cliente anonimizado como "un cliente" en el guion, sin nombrar a
  Margarita ni la app en cámara — es trabajo freelance de cliente).
- **FitExe:** ⚠️ **no hay en el wiki ningún hecho documentado de una reescritura o migración propia en
  FitExe.** [[fitexe]] sólo registra la arquitectura feature-first ya vigente y el módulo de reservas
  armado con OpenSpec. Antes de usarla como ancla hay que confirmar un caso real (p. ej. un refactor de
  capas a features, un cambio de backend, o una pieza que se reescribió dos veces). Sin ese dato, el
  guion de FitExe queda sin escribir — no se inventa. Y ojo con cifras de ingreso de FitExe: requieren el
  OK de Emilio ([[carlos-emilio-blanco]]), tal como ya quedó anotado.

⚠️ **Colisión de calendario, otra vez.** El batch #7 (9 shorts, 14→30-sep) y los 7 clips del
episodio 024 (24-sep→6-oct) ya ocupan el calendario hasta principios de octubre — la misma
advertencia ya anotada arriba para la serie de patrones agénticos aplica aquí. Guionizar ahora,
decidir fecha de publicación con el usuario antes de agendar.

1. **#1 — "Por qué nunca deberías reescribir tu app desde cero"** (cold open / hook de la serie).
   Cuenta el caso Netscape en 15 segundos: reescribieron todo desde cero, tardaron casi 3 años en
   sacar la versión 6.0, y mientras tanto su cuota de mercado se desplomó frente a Internet
   Explorer. Cierre: _"llevo [X] semanas migrando una app sin apagarla — te cuento cómo en esta
   serie. ¿Alguna vez te tocó decidir entre reescribir o arreglar?"_
2. **#2 — "Ese código feo que quieres borrar no es un desastre"**. Postura: cada línea rara del
   código viejo suele ser un bug real que alguien encontró en producción y arregló — no
   descuido. Borrarlo no es limpiar, es tirar conocimiento que no está documentado en ningún otro
   lado. Cierre: _"¿cuál es la línea más fea que has visto en un código que en realidad resolvía
   algo importante?"_
3. **#3 — "Por qué todo programador cree que el código ajeno es basura"**. Postura: es más difícil
   leer código que escribirlo, así que el cerebro siempre concluye que el código de otro (o el
   tuyo de hace un año) es un desastre — no porque lo sea, sino porque entenderlo cuesta más que
   reescribirlo de cero te haría creer. Cierre: _"¿te ha pasado que abres tu propio código de hace
   un año y quieres tirarlo todo?"_
4. **#4 — "El verdadero costo de reescribir no es el tiempo, es lo que dejas de lanzar"**.
   Postura: el costo real de una reescritura no es cuánto tarda, es la ventana ciega — meses o
   años sin poder sacar nada nuevo mientras la competencia sigue lanzando. Ahí es donde se regala
   la ventaja. Cierre: _"¿has visto un proyecto morir por quedarse 'reescribiendo' mientras el
   mercado seguía?"_
5. **#5 — "Cómo estoy migrando Sistema MP sin apagar nada"** (el ancla real). Postura: en vez de
   tirar la app web en producción, la nueva versión en Next.js convive con la anterior hasta que
   está lista — nada se apaga de golpe. ⚠️ Nota de guion: esto ilustra la **alternativa**
   incremental del ensayo, no su advertencia central (la reescritura total) — el backend
   Go/Echo y la app móvil no se tocan, así que no exagerar la comparación en cámara. Cierre:
   _"¿tú harías la migración de golpe o poco a poco? cuéntame tu experiencia."_
6. **#6 — "Netscape, Borland y Word: tres reescrituras que casi matan a la empresa"** (cierre de
   la serie). Repasa los tres casos citados por el ensayo (Netscape 6.0, Borland con dBase/Quattro
   Pro, y el intento fallido de Microsoft de reescribir Word bajo el nombre en código "Pyramid") y
   cierra la serie con la regla resumida: refactoriza pieza por pieza, optimiza solo lo lento,
   nunca tires todo de una vez. Cierre: _"de estas 6, ¿cuál te tocó vivir en carne propia? cuéntamela
   y sale un video respondiéndote."_ (engancha directo con la Serie 4, el motor de comentarios).

⚠️ **Límite de la fuente, anotado también en [[nunca-reescribas-desde-cero]]:** los tres casos
(Netscape, Borland, Word/Pyramid) vienen de un ensayo de blog del año 2000, no verificados de
primera mano por este wiki contra fuente primaria. Sirven como ilustración de una tendencia
conocida de la industria, no como cifra exacta citable en cámara — el guion #6 los presenta como
"ejemplos que cita el ensayo", no como hechos verificados por el canal.

### Guiones completos v1 (escritos 2026-09-22, a petición del usuario) — superseded, ver v2 abajo

**⚠️ Rechazados por el usuario el mismo día** ("hizo mejores guiones" refiriéndose a una versión
generada con Gemini) — aperturas juzgadas lentas/de ensayo histórico en vez de gancho inmediato.
Se conservan sin borrar (integridad temporal) — no se usan para grabar.

Formato corto (45-70 s hablado), un take por video salvo indicación. `[ON SCREEN]` marca texto
superpuesto sugerido. ⚠️ **Hueco dejado a propósito, no inventado:** el guion #1 necesita que el
usuario confirme cuántas semanas lleva la migración de Sistema MP corriendo — no hay esa fecha
exacta en el wiki (el traspaso de accesos fue el 2026-09-07, pero no está registrado cuándo arrancó
la migración a Next.js en sí).

**#1 — "Por qué nunca deberías reescribir tu app desde cero"**

> [ON SCREEN: "Nunca reescribas desde cero (#1)"]
>
> En el año 2000, Netscape decidió reescribir su navegador desde cero. Código
> nuevo, arquitectura nueva, todo limpio.
>
> Tardaron casi tres años en sacar la versión 6.0. Y mientras tanto — Internet
> Explorer se comió su mercado. Cuando por fin lanzaron, ya no importaba.
>
> [ON SCREEN: "3 años sin lanzar nada"]
>
> Llevo [X] semanas migrando la app web de un cliente de React viejo a
> Next.js. Y estoy haciendo exactamente lo contrario a Netscape: no apagué
> nada. La versión vieja sigue en producción mientras la nueva se arma al
> lado.
>
> En esta serie te cuento por qué reescribir desde cero casi siempre sale
> mal — y qué hago yo en su lugar.
>
> ¿Alguna vez te tocó decidir entre reescribir o arreglar? Cuéntame qué
> pasó.

**#2 — "Ese código feo que quieres borrar no es un desastre"**

> [ON SCREEN: "Nunca reescribas desde cero (#2)"]
>
> Abres un código viejo, ves una línea rarísima, sin sentido, y piensas:
> "esto está mal hecho, lo voy a arreglar."
>
> Alto ahí. Esa línea rara casi nunca es descuido. Es un fix. Alguien, en
> algún momento, encontró un bug real en producción — un caso límite que tú
> ni te imaginas — y esa línea fea es la cicatriz de haberlo arreglado.
>
> [ON SCREEN: "código feo = memoria de bugs reales"]
>
> Cuando borras ese código para "limpiarlo", no estás limpiando nada.
> Estás tirando conocimiento que no está escrito en ningún otro lado — ni en
> un doc, ni en un comentario. Solo vivía ahí.
>
> ¿Cuál es la línea más fea que te ha tocado ver en un código — que
> resultó que sí resolvía algo importante? Cuéntamela.

**#3 — "Por qué todo programador cree que el código ajeno es basura"**

> [ON SCREEN: "Nunca reescribas desde cero (#3)"]
>
> Te voy a confesar algo: cada vez que abro código de otro dev — o mi propio
> código de hace un año — mi primer instinto es pensar "esto es un desastre,
> lo reescribo mejor yo."
>
> Y casi nunca es cierto. Es que leer código toma más esfuerzo que
> escribirlo. Tu cerebro no distingue entre "esto está mal" y "esto me está
> costando trabajo entender" — y confunde una cosa con la otra.
>
> [ON SCREEN: "leer > escribir, en esfuerzo"]
>
> Por eso todo programador, en algún momento, jura que el código que
> heredó es peor de lo que en realidad es. Y ese instinto es justo el que
> mata proyectos cuando lo sigues sin cuestionarlo.
>
> ¿Te ha pasado que abres tu propio código de hace un año y quieres
> tirarlo todo? Dime la verdad.

**#4 — "El verdadero costo de reescribir no es el tiempo, es lo que dejas de lanzar"**

> [ON SCREEN: "Nunca reescribas desde cero (#4)"]
>
> Si me preguntas cuál es el costo de reescribir un sistema desde cero, la
> respuesta obvia es "el tiempo que tarda". Esa no es la respuesta que
> importa.
>
> El costo real es lo que no lanzas mientras tanto. Cada feature que no
> sale, cada bug que no arreglas porque estás ocupado reescribiendo algo que
> ya funcionaba — esa es la ventana en la que tu competencia sigue avanzando
> y tú no.
>
> [ON SCREEN: "el costo no es escribir, es no lanzar"]
>
> Ahí es exactamente donde regalas la ventaja. No en el esfuerzo de
> programar — en el silencio de meses sin nada nuevo.
>
> ¿Has visto morir un proyecto por quedarse "reescribiendo" mientras el
> mercado seguía sin esperarlo? Cuéntame el caso.

**#5 — "Cómo estoy migrando una app sin apagar nada"** (el ancla real — Sistema MP)

> [ON SCREEN: "Nunca reescribas desde cero (#5)"]
>
> Estoy migrando la app web de un cliente de una versión vieja en React a
> Next.js. Y la decisión más importante que tomé no fue de código — fue no
> apagar la versión vieja.
>
> La app en producción sigue viva, atendiendo usuarios reales, mientras la
> nueva se construye al lado. El día que la nueva esté lista de verdad, ahí
> cambio el switch. No antes.
>
> [ON SCREEN: "vieja viva + nueva al lado = migración incremental"]
>
> ⚠️ No es una reescritura completa — el backend y la app móvil del cliente
> ni los toco, solo la capa web. Pero la lógica es la misma que evitó que
> Netscape se hundiera: nunca dejar a los usuarios sin nada funcionando
> mientras tú reconstruyes.
>
> ¿Tú harías la migración de golpe o poco a poco? Cuéntame tu experiencia.

**#6 — "Netscape, Borland y Word: tres reescrituras que casi matan a la empresa"** (cierre de serie)

> [ON SCREEN: "Nunca reescribas desde cero (#6 — final)"]
>
> Cierro esta serie con tres casos que leí en un ensayo clásico de
> ingeniería de software, del año 2000, y que se me quedaron grabados.
>
> Netscape reescribió su navegador desde cero — casi tres años sin lanzar
> nada, mercado perdido. Borland hizo lo mismo con dBase y Quattro Pro.
> Microsoft intentó reescribir Word entero bajo el nombre en código
> "Pyramid" — y ese proyecto nunca vio la luz.
>
> [ON SCREEN: "Netscape · Borland · Word 'Pyramid'"]
>
> Tres empresas distintas, mismo error: pensar que empezar de cero es más
> rápido que arreglar lo que ya existe. Casi nunca lo es.
>
> La regla que me llevo de esta serie: refactoriza pieza por pieza, optimiza
> solo lo que de verdad es lento, y nunca tires todo de una vez.
>
> De estas seis, ¿cuál te tocó vivir en carne propia? Cuéntamela y el
> próximo video es tu historia.

### Guiones completos v2 (reescritos con Gemini, adoptados 2026-09-22)

El usuario generó una segunda versión con Gemini y la prefirió — formato TikTok con timing por
beat (0:00-0:03 gancho, B-roll/pantalla marcado, CTA de fricción en vez de pregunta abierta). Esta
es la versión a usar para grabar. La v1 de arriba queda como lo que se descartó, no se borra.

⚠️ **Un hueco de precisión, no inventado por este wiki pero sí nuevo en esta versión — pendiente de
confirmar con el usuario antes de grabar el #5:** el guion describe la migración de Sistema MP con
detalle técnico específico que no está verificado contra la fuente (`sistema-mp-app.md` solo dice
"v2 en Next.js, en migración, sin publicar", sin mecanismo documentado) — nombra el patrón
**Strangler Fig**, `next.config.js` con `rewrites`, y enrutamiento por SSR/proxy ruta por ruta. Si
la migración real no funciona exactamente así (p. ej. si es un subdominio aparte, un feature flag,
o algo distinto a rewrites de Next.js), el guion estaría afirmando en cámara un detalle técnico
falso sobre el propio trabajo del usuario — no es igual de grave que inventar una cifra, pero sí
rompe la misma regla de no generar contenido especulativo. **Confirmar el mecanismo real antes de
grabar #5**, o suavizar esa parte a lo que sí es cierto.

**Video 1 — "Por qué nunca deberías reescribir tu app desde cero"**

- Objetivo algorítmico: Hold Rate (retención en los primeros 3s). Duración: 45-50s.
- **(0:00-0:03)** [ON SCREEN, rojo/blanco: "NUNCA reescribas tu app de cero 🛑"] — primer plano:
  _"Si tu equipo de desarrollo te propone tirar todo el código a la basura y empezar desde cero...
  huye: te están vendiendo una trampa mortal."_
- **(0:03-0:15)** [B-ROLL: transición rápida, logo/estética retro de Netscape] —
  _"Año 2000. Netscape dominaba más del 80% de internet. Decidieron que su código era un desastre
  y congelaron todo para programar el navegador 'perfecto' desde una hoja en blanco."_
- **(0:15-0:26)** [B-ROLL: gráfica cayendo, logo de Internet Explorer subiendo] —
  _"Tardaron casi tres años en lanzar la versión 6.0. ¿El resultado? Mientras ellos programaban
  'limpio', Internet Explorer se quedó con todo el mercado. Cuando Netscape por fin lanzó, la
  empresa ya estaba prácticamente muerta."_
- **(0:26-0:38)** [B-ROLL: pantalla del proyecto real, editor con Next.js/React] —
  _"Justo ahora estoy migrando la app web de un cliente de React a Next.js. ¿La regla de oro? No
  apagué nada. La versión vieja sigue facturando en producción mientras la nueva se construye al
  lado."_
- **(0:38-0:48)** [ON SCREEN: "¿Te pasó en tu trabajo? Comenta 👇"] — primer plano:
  _"Reescribir de cero casi nunca es una decisión técnica: suele ser una trampa de ego. ¿Alguna vez
  viste morir un proyecto por querer rehacerlo entero? Cuéntamelo en los comentarios."_

**Video 2 — "Ese código feo que quieres borrar no es un desastre"**

- Objetivo algorítmico: Comment Velocity. Duración: 45s.
- **(0:00-0:03)** [ON SCREEN: "¡NO BORRES ESA LÍNEA! 💣"] — acercamiento brusco con teclado en
  mano: _"Esa línea de código horrible que estás a punto de borrar... probablemente sostiene a toda
  la empresa."_
- **(0:03-0:14)** [B-ROLL: VS Code, zoom a un condicional absurdo o `// No tocar, rompe safari`] —
  _"Abres un archivo viejo, ves un condicional sin sentido o un retraso forzado de 50 milisegundos
  y dices: 'Qué desastre, esto lo arreglo en cinco minutos'."_
- **(0:14-0:26)** [primer plano, luz lateral seria] —
  _"Alto ahí. Esa línea fea casi nunca es descuido: es una cicatriz. Alguien pasó un fin de semana
  entero resolviendo un caso límite brutal en producción que tú ni te imaginas."_
- **(0:26-0:36)** [B-ROLL: animación de git diff eliminando la línea, sonido de error 500] —
  _"Cuando la borras para que el archivo se vea 'elegante', estás tirando años de experiencia que
  no están en la documentación ni en Jira. Solo vivían ahí."_
- **(0:36-0:45)** [ON SCREEN: "¿Cuál fue tu línea más bizarra? 👇"] —
  _"¿Cuál es la línea más bizarra que te ha tocado ver en un sistema y que resultó ser obligatoria?
  Cuéntamela abajo."_

**Video 3 — "Por qué todo programador cree que el código ajeno es basura"**

- Objetivo algorítmico: Share Rate. Duración: 42-45s.
- **(0:00-0:03)** [ON SCREEN: "La verdad incómoda del código ajeno 🤡"] — sonrisa irónica:
  _"Para ti, cualquier código que no escribiste tú... es una porquería. Y te pasa incluso con el
  tuyo de hace un año."_
- **(0:03-0:13)** [B-ROLL: terminal con `git blame` revelando que el autor del código feo eres tú
  mismo] — _"Abres un repositorio heredado y tu primer impulso siempre es: 'Esto es insalvable, lo
  reescribo mejor yo'. Calma, no es arrogancia técnica, es un sesgo de tu cerebro."_
- **(0:13-0:25)** [gesto comparando esfuerzo de lectura vs. escritura] —
  _"Ley fundamental del software: leer código cuesta el triple de energía mental que escribirlo. Tu
  mente no distingue entre 'esto me está costando entenderlo' y 'esto está mal diseñado'."_
  ⚠️ **El "triple" es una cifra retórica, no medida** — no hay fuente que la sustente; funciona
  como exageración de guion, no como dato citable si alguien pregunta de dónde sale.
- **(0:25-0:35)** [primer plano, enfatizando con las manos] —
  _"Confundes la dificultad de lectura con mala calidad técnica. Y seguir ese impulso a ciegas es
  exactamente lo que arruina presupuestos y quiebra startups."_
- **(0:35-0:43)** [ON SCREEN: "Sé honesto: ¿te pasó esta semana? 👇"] —
  _"Dime la verdad: ¿cuántas veces has querido tirar un archivo entero solo por pereza de leerlo?
  Te leo en comentarios."_

**Video 4 — "El verdadero costo de reescribir no es el tiempo, es lo que dejas de lanzar"**

- Objetivo algorítmico: Average Watch Percentage. Duración: 48-50s.
- **(0:00-0:03)** [ON SCREEN: "El peligro del SILENCIO comercial 🛑"] — tono serio, luz fría:
  _"El verdadero peligro de reescribir tu sistema no es pasarte de la fecha de entrega. Es el
  silencio."_
- **(0:03-0:15)** [B-ROLL: pantalla dividida — competencia lanzando updates vs. equipo con cartel
  "Reescribiendo v2.0"] — _"Cuando decides rehacer una app de cero, asumes una fantasía infantil:
  creer que tus clientes y tus competidores se van a quedar congelados esperándote."_
- **(0:15-0:27)** [B-ROLL: dashboard de analítica con métricas planas/estancadas] —
  _"Cada semana que tu equipo pasa reconstruyendo botones y formularios que ya funcionaban, es una
  semana donde no lanzas nada nuevo. Cero valor para el usuario real."_
- **(0:27-0:38)** [primer plano, hablando con convicción] —
  _"Al mercado no le importa la elegancia de tu arquitectura; le importa lo que resuelve hoy. La
  ventaja competitiva se regala en esos seis u ocho meses de silencio absoluto."_
  ⚠️ **"Seis u ocho meses" es una cifra ilustrativa**, no un dato del caso Netscape (que fue ~3
  años) ni de ningún proyecto del usuario — vale como ejemplo genérico, no como hecho.
- **(0:38-0:48)** [ON SCREEN: "¿Viste morir una app por esto? Comenta 👇"] —
  _"¿Has visto algún proyecto perder el liderazgo por quedarse encerrado 'reescribiendo la versión
  dos'? Cuéntame el caso."_

**Video 5 — "Cómo estoy migrando una app sin apagar nada"** (caso real — Sistema MP)

- Objetivo algorítmico: Saves. Duración: 50-55s. **Ver el hueco de precisión marcado arriba antes
  de grabar.**
- **(0:00-0:03)** [ON SCREEN: "Migración en VIVO: Cero Downtime ⚡"] — frente a monitores con dos
  consolas abiertas: _"Estoy modernizando la app web de un cliente de React viejo a Next.js, y la
  regla número uno fue: producción no se apaga."_
- **(0:03-0:14)** [B-ROLL: diagrama de Sistema MP — backend y apps móviles con candado verde
  (intactos); solo la capa web bifurcada] — _"Es el caso real del Sistema MP. Nada de reescrituras
  suicidas: el backend y la app móvil ni los tocamos. Solo atacamos la capa web de forma
  incremental."_
- **(0:14-0:27)** [B-ROLL: pantalla con `next.config.js`, configuración de `rewrites` con fallback
  a la app vieja] ⚠️ **confirmar que esto es lo que de verdad se está haciendo** —
  _"La versión anterior sigue viva atendiendo clientes. Al lado levantamos Next.js como proxy con
  la directiva `rewrites`. Migramos ruta por ruta, pantalla por pantalla."_
- **(0:27-0:40)** [B-ROLL: navegación real — una ruta abre con SSR, la otra corre en la SPA legacy
  sin cerrar sesión] ⚠️ **mismo hueco** —
  _"Si el usuario entra a una URL migrada, responde Next.js a máxima velocidad; si entra a una
  pendiente, responde el React viejo en silencio. Misma sesión, mismo dominio, cero fricción."_
- **(0:40-0:52)** [ON SCREEN: "¿Big Bang o Paso a paso? 💬"] —
  _"Esto es el patrón Strangler Fig en la vida real. Si tuvieras que migrar mañana: ¿te la jugarías
  a un lanzamiento masivo o aplicarías este método? Te leo."_

**Video 6 — "Netscape, Borland y Word: tres reescrituras que casi matan a la empresa"** (cierre)

- Objetivo algorítmico: Follows. Duración: 55s.
- **(0:00-0:04)** [ON SCREEN: "3 gigantes que casi mueren por reescribir 💥", logos de Netscape,
  Borland, Microsoft Office con golpe de sonido] —
  _"Tres gigantes del software intentaron reescribir sus programas desde cero. Dos se destruyeron y
  el tercero se salvó de milagro."_
- **(0:04-0:16)** [B-ROLL: Netscape Navigator, gráfico de cuota de mercado colapsando] —
  _"Primero: Netscape. Tiraron su código a la basura; tardaron tres años en lanzar Mozilla y para
  entonces Internet Explorer controlaba el 90% del planeta. Fin del juego."_
- **(0:16-0:27)** [B-ROLL: dBase/Quattro Pro reemplazados por Access/Excel] —
  _"Segundo: Borland. Reescribieron dBase y su hoja de cálculo Quattro Pro de cero. Tardaron tanto
  que Microsoft lanzó Access y Excel y les borró el negocio para siempre."_
- **(0:27-0:40)** [B-ROLL: referencia al proyecto "Pyramid"] —
  _"Tercero: Microsoft intentó reescribir Word desde cero bajo el nombre en clave 'Pyramid'. Fue un
  fracaso tan grande que tuvieron que cancelarlo. ¿Por qué Word sigue vivo? Porque jamás dejaron de
  vender y parchar la versión vieja mientras experimentaban."_
- **(0:40-0:54)** [ON SCREEN: "Refactoriza, NO destruyas 🛡️"] —
  _"Refactoriza pieza por pieza, arregla lo que de verdad está roto, pero nunca tires software que
  ya funciona. De estos tres casos históricos, ¿cuál te pareció más loco? Déjamelo en
  comentarios."_

⚠️ **Mismo límite de fuente que la v1:** los tres casos históricos y las cifras de cuota de mercado
(80%, 90%) vienen del ensayo de Spolsky sin verificación de primera mano — ver
[[nunca-reescribas-desde-cero]].

## [2026-10-26] Katie Steckly, 5 hábitos — contra lo que ya midió este canal

Fuente: un resumen del video (no el video), confianza baja. Cada hábito
comparado con lo que ya está en esta página:

1. **Filmar B-roll antes de tener ideas.** Coincide con la regla de grabar
   por lotes para tener colchón. Es barato y no choca con nada.
2. **Cámara del iPhone en 9:16 para Stories.** Táctico. Las Stories no son
   un canal medido aquí.
3. **Carruseles educativos desde el carrete.** Formato nuevo para el canal,
   sin dato propio. Si se prueba, entra como n=1.
4. **Mismo short en Reels, TikTok y Shorts, sin estrategia separada.**
   **Choca con una decisión basada en datos:** el 027 pasó a "1 clip en
   YouTube Shorts contra 7 en TikTok/IG" ([[episodio-junior-sin-ia]]),
   porque el muro de Retention es de YouTube. El cross-post de IG a Facebook
   sí coincide y ya funciona. Se conserva la decisión propia: el dato del
   canal pesa más que un consejo general.
5. **De largo a corto sin recortar: volver al guion, escribir gancho y CTA,
   y filmar el segmento en vertical.** Es el más relevante. Los clips
   recortados del podcast llevan **0 subs y 29% "eligió verlo"** (lectura del
   15-oct), y la recomendación era bajarlos a 0–1 por episodio. Este hábito
   es la alternativa que faltaba: el short sale del guion del largo, pero se
   graba como short. Cuesta una sesión de grabación, que entraría en el lote
   del batch. **Propuesta sin decidir.**

## [2026-10-26] "Róbale a otro oficio, no al de enfrente" ([[daniel]] / Genaro)

El usuario proponía analizar a otros youtubers para inspirarse. Daniel lo
llamó **anti-patrón**. Lo que propuso Genaro:

- Copiar al vecino te hace parecido y compites en su cancha. Copiar de otro
  oficio "se ve nuevo".
- Formas para tomar prestadas:
  - **mecánico**: del "hace un ruidito" a la causa, con un bug real o el
    caso del suegro;
  - **comentarista de fútbol**: repetición en cámara lenta de un PR o una
    decisión que salió mal;
  - **telenovela**: cada capítulo deja algo pendiente. Exige subir el
    siguiente, y eso choca con [[patron-de-terminacion]].
- La parte que no se copia es quién lo cuenta: la chamba con clientes de
  verdad, el caso del suegro ([[corte-ventas-agencias-autos]]), el bot de la
  boda.

Confirma la regla del 20-ago ("habla de lo que te pasa") y los marcos de
[[valor-se-muda-a-lo-escaso]]. **Tensión con la práctica actual:** gran
parte de esta página se apoya en comparar contra creadores de referencia
(@devcaress, @pikacodes, DevTalles). Según Daniel, sirven para medir
métricas, no para copiar el formato.

## [2026-10-29] El canal visto "desde afuera": la máquina, el que ve y el que sube

Daniel le pidió a Genaro describir el oficio de youtuber/tiktokero desde primeros
principios. Las ideas que aplican aquí, con la corrección de Daniel aparte porque
cambia una conclusión:

- **El que ve no es el cliente; sus minutos son lo que se vende.** La empresa no paga
  por los ojos sino por "confianza prestada": qué tan probable es que el que ve haga lo
  que dice la cara. Esa confianza se gasta con cada recomendación mala.
- **El nicho decide a quién se expande** (Daniel): sin un grupo claro, no hay a quién
  enseñárselo. Y lo que vale el nicho depende de **qué compra esa gente**, más que de
  cuántos son.
- **El único lugar del reporte donde la gente dice con sus palabras qué necesita es la
  búsqueda.** Del canal, el único largo que la búsqueda encuentra es _Flutter vs React
  Native_. Esto coincide con la séptima lectura del embudo (al largo le faltan
  impresiones) y con el plan de comparaciones.
- **Los rituales del creador** ("sube a las seis", "engancha en tres segundos", "que dure
  diez minutos") se entienden como superstición de paloma (Skinner) más el sesgo de los
  aviones que regresaron. El de los diez minutos sí tuvo causa: la regla de anuncios a
  la mitad del video, que luego bajó a ocho. La regla cambió y el ritual se quedó.

**La corrección de Daniel, que mueve el diagnóstico:**

- _"No es el algoritmo, es el humano."_ El que ve se queda con la novela que sale
  diario. Si dejas de subir, encuentra otra. La continuidad es una preferencia humana
  que la máquina nomás mide: **tu audiencia es el medidor y su comportamiento es la
  calificación**.
- **Calidad variable duele más que no subir.** La constancia es qué tan seguro está
  alguien de que tu siguiente video vale la pena. Si un video es bueno y otro es "por
  subir", el que ve no se porta igual y no manda la señal.
- **El usuario lo acepta:** _"le echo la culpa al algoritmo, aunque realmente he sido yo
  por… aveces solo subir por subir"_. Esto choca con el ritmo real de septiembre (36
  videos y el aviso de bienestar de YouTube) y le da la razón al techo de 3.5 por semana
  ya acordado.

**Vigencia:** el mecanismo es de **vida larga**. Las cifras citadas son de **confianza
baja**.

## [2026-11-23] Carruseles: primer carrusel en formato lista

[[carrusel-mcp-nuevos]] usa la plantilla fija de @absa.ai para una lista de 6 servidores MCP, en
vez de una sola herramienta oficial. El usuario confirma que se subirá a redes. Al leerlo, hay que
recordar que cambian el tema y la estructura a la vez, así que un resultado distinto no dice cuál de
los dos lo causó. Sigue en n bajo, como anticipaba el hábito 3 del 26-oct ("si se prueba, entra como
n=1").

**Vigencia:** la regla de leerlo con cuidado es de vida larga; los números, cuando lleguen, serán de
vida corta.

## [2026-12-03] Carruseles: dos de iOS seguidos y una paleta nueva

[[carrusel-ios-2030]] se publicó el 2026-12-03. Es de opinión y predicciones (no trae una herramienta oficial) y es el
primero con una paleta amarilla, roja y verde que el usuario tomó de un logo. Un día después (4-dic) sale
[[carrusel-app-ios-10k]], también de iOS y de opinión, pero con la paleta morada original: sirve como
comparación de paleta, aunque no es limpia porque la audiencia ya habrá visto el primero.
Igual que con [[carrusel-mcp-nuevos]], cambian el tema y el diseño a la vez, así que un resultado distinto
no dirá cuál de los dos lo causó. Sigue en n bajo.

**Vigencia:** la regla de leerlo con cuidado es de vida larga; los números, cuando lleguen, serán de vida
corta.

## [2026-12-03] Carruseles: dos el mismo día, los dos con paleta nueva

[[carrusel-skills-no-agentes]] también se publicó el 2026-12-03, el mismo día que [[carrusel-ios-2030]]. En
el tema vuelve a la fórmula del de AWS (herramienta oficial, Claude Code, comando de instalación), pero estrena
otra paleta, azul marino con lavanda, tomada de los íconos de Premiere Pro y Obsidian. Ya van tres paletas
distintas en una semana (monocromática, amarilla y azul/lavanda), y dos publicaciones el mismo día pueden
quitarse alcance entre sí. Para leer los números habrá que saber la hora y la red de cada uno.

**Vigencia:** la advertencia es de vida corta (aplica a esta semana); la regla de no cambiar varias cosas a la
vez es de vida larga.

## [2026-12-12] Cinco consejos para el canal ([[daniel]], 😎)

Llegaron por chat la noche del 12-dic, cinco mensajes con el prefijo 😎. **Quién los
escribe no está claro.** En el primero dice "no me lo pidas a mí: tiene que ser uno de
carne y hueso". Eso apunta a otra persona de IA en la cuenta de Daniel, como Genaro o
Karen (💅). Es una inferencia y no está confirmada. Ningún consejo trae cifras del canal.

| #   | Consejo                                                                                                                                                                                                                                                                                                                                                   | Contra lo que ya está registrado                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **"Tu canal ya tiene con qué, y el último en verlo eres tú."** Busca a otro youtuber que vaya un paso adelante, que te invite a su canal y salga a cuadro contigo.                                                                                                                                                                                        | **Extiende** el slate del 19-ago: el invitado es la única pieza del plan que trae público nuevo. Esto lo invierte, porque el que invita es el otro y el público viene de su canal. **No choca** con "róbale a otro oficio" (26-oct), que hablaba de copiar formato y no de colaborar. Lo de "aquí hay negocio" no tiene datos detrás.                                                                                                                                                                                                                                              |
| 2   | **Lo que pegó salió de lo vivido**: el carrusel de AWS/MCP y Taco contestando los RSVP de la boda. El canal es "el diario de cómo era ser dev en Guadalajara en 2026". Ordénalo por año o temporada para que se pueda ver de corrido.                                                                                                                     | **Confirma** la regla del 20-ago ("habla de lo que te pasa") por tercera vez. **Lo nuevo** es organizar el archivo por temporada (playlists por año) para que funcione como diario.                                                                                                                                                                                                                                                                                                                                                                                                |
| 3   | **El tema es la chamba gringa desde Guadalajara**: el inglés del standup, "I hope to finish this tomorrow", allá nadie se calla en las juntas y aquí nadie se queja, el cliente que lo quiere "igualito que el otro". Hay devs que quieren esa chamba y otros que ya la tienen y creen que son los únicos. **Sin nombres de nadie ni de ningún cliente.** | **Choca con lo medido.** Es la Serie 1, la "apuesta de monopolio" del 21-jul. El 16-ago se sacó del batch por tres señales en contra: conversión 0.00 del video de inglés, audiencia no-dev en TikTok y el techo de interés declarado por YouTube. El episodio 026 con invitado seguía sin grabarse en el último registro. El consejo no trae datos nuevos que desmientan esas señales. Lo que sí cambia es el ángulo: no "cómo sobrevivir", sino lo que se siente desde adentro, con escenas concretas. Las frases del standup ya existen como material en [[ingles-de-trabajo]]. |
| 4   | **La cara como gancho**: "güero de ojos azules que habla como compa de barrio". El que lo ve lo lee como extranjero y a los dos segundos suelta un "no mames". Ponlo en los primeros segundos. Y si hablas de dinero, que sea para enseñar a cobrar, **nunca para presumir lo que ganas**.                                                                | **Nuevo.** El gancho de contraste no estaba en ningún formato. Encaja con la regla de gancho en 0–3 s de los guiones. Lo del dinero fija una postura sobre "La tensión monetización/comunidad" (16-jul), que hasta ahora solo estaba nombrada.                                                                                                                                                                                                                                                                                                                                     |
| 5   | **Si anuncias la parte 1, la parte 2 ya debe estar grabada antes de subirla.** "Tu gente se acuerda de las series que dejaste a medias mejor que tú."                                                                                                                                                                                                     | **Confirma** [[patron-de-terminacion]] (el caso Swift, "lo haré" del 26-oct) y la regla de grabar por adelantado. Resuelve la tensión de la "telenovela" del 26-oct: el gancho de capítulo sí, pero con el siguiente ya grabado.                                                                                                                                                                                                                                                                                                                                                   |

**Desde qué ángulo comprimí:** dejé la parte de estrategia de contenido. El tono ("a ver,
carnal") y las frases sueltas quedan en el raw.

**Pendiente del usuario:** (a) si la Serie 1 se reabre con el ángulo de "desde adentro"
pese a las señales de agosto, (b) a quién invitar o quién lo invitaría (punto 1), y (c) si
el archivo se reorganiza por temporada.

**Vigencia:** los cinco son principios de **vida larga**. La lectura de que "el canal ya
tiene con qué" es una **opinión sin cifras** y vale lo que valga el próximo corte de
analytics.

### [2026-12-14] Decisión del punto 3: prueba de 3 shorts, en tono confesión

El usuario aprueba volver a la chamba gringa **como prueba**. Al releer la ventana de
agosto, lo que falló fue el **formato de tip**: _"El error de los devs latinos al hablar
inglés"_ sacó 732 vistas y 0.00 SPV, mientras los de journey sacaron 5.49–9.48 SPV. El tema
nunca se probó contado como confesión. Las tres señales de agosto siguen en pie; la prueba
es para separar el tema del formato.

Tres shorts, grabados los tres antes de subir el primero, medidos en SPV y comentarios
(no en vistas), sin clientes ni compañeros reconocibles. Guiones y regla de lectura en
[[prueba-chamba-gringa-desde-adentro]]. Los puntos 1 (a quién pedirle que te invite) y 3
(playlists por temporada) siguen pendientes.

## [2026-12-17] Anatomía del short y serie de evals

Fuente: video de Juanchivox, _"Deja de subir Shorts…"_ (7-dic, confianza baja). Los patrones, cruzados con
los datos de esta página, quedaron en [[anatomia-del-short]]. Lo que cambia la lectura:

- **El umbral de "% eligió verlo".** Sus dos casos: 76.6% → ~24k vistas y 42.6% → <200. Los shorts del
  canal van en 52% (grabados a propósito) y 29% (clips). Es n=2 de otro canal, así que se toma como umbral
  de trabajo, no como meta.
- **"Cada short apunta a un largo"** pega en el hueco de la séptima lectura (Shorts le manda 0% de
  impresiones al largo). Nunca se ha probado un CTA explícito ni el enlace de video relacionado. Es la
  prueba más barata que sale de aquí.
- **El "contenido plano"** ("si se entiende con los ojos cerrados es un podcast") explica el 29% de los
  clips del podcast mejor que cualquier lectura anterior.
- Reglas nuevas para el guion: **pregunta + respuesta antes de grabar**, bucle abierto y una recompensa
  que cumple el gancho. Extienden la memoria de formato de guion, no la contradicen.

Primera aplicación: [[serie-evals]] (5 shorts en formato journey alrededor de [[carrusel-ai-evals]]).
Se eligió journey y no tip por el dato de agosto (5.49–9.48 contra 0.00 suscriptores por cada 1,000).

**Vigencia:** la estructura es de vida larga; el umbral y lo de las miniaturas en Shorts, de vida corta.

## [2026-12-21] Los carruseles en YouTube Posts ya tienen datos

Fuente: `raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt` (API, 21-nov → 18-dic). Totales del canal en [[absadev]].

El formato deja de ser n=1: **31 posts, 341 mil vistas, mediana de 4,201 por post.** Los 12 primeros juntan el 85%.

| Post                                                        | Vistas |
| ----------------------------------------------------------- | ------ |
| 10 repos de GitHub ([[carrusel-github-10-repos]])           | 89,841 |
| AWS sin saber AWS                                           | 25,659 |
| 27 trucos de Claude Code, parte 1/3                         | 24,326 |
| ¿Solo sobreviven Rust, Go y C++? ([[carrusel-rust-go-cpp]]) | 21,045 |
| Skills, no agentes ([[carrusel-skills-no-agentes]])         | 19,335 |
| MCP nuevos ([[carrusel-mcp-nuevos]])                        | 19,323 |
| Design system en 20 minutos                                 | 18,854 |
| Ponytail                                                    | 17,562 |
| Claude Code, parte 3/3                                      | 16,237 |
| Claude Code, parte 2/3                                      | 14,916 |
| ¿La IA acaba con las apps nativas? ([[carrusel-ios-2030]])  | 13,393 |
| AWS relanza Amplify                                         | 10,522 |

Abajo quedaron iOS 27.3 (629), drones con IA (399), 15 libros (296), "Deja de usar Claude como Google" (264), app de iOS de $10K (262) y apps sin saber programar (171).

- **Hecho:** "10 repos" es una lista sin noticia detrás y es el más visto. La novedad no es requisito para el alcance.
- **Inferencia:** arriba dominan herramientas concretas y listas; el tema solo no lo explica, porque "app de iOS de $10K" y "15 libros" también son listas o temas útiles.
- **Límites:** son vistas acumuladas dentro de la ventana, no a la misma edad: los más nuevos están en desventaja (iOS 27.3 salió el 18-dic). Un post dominante (26% de las vistas) infla el total. No hay guardados ni comentarios.
- **Lo que no cambia:** el alcance no es comunidad. La API registra 1 comentario en 28 días, aunque no reporta los de los posts.

**Lectura de trabajo:** mantener los carruseles de herramientas y listas, y medir comentarios a mano en Studio. Siguiente prueba: [[carrusel-certificacion-claude-developer]], con una pregunta A/B/C/D para sacar comentarios.

**Pendiente del usuario:** decir si hubo promoción pagada en alguna red y pasar likes, comentarios y guardados.

**Vigencia:** corta.

## [2026-12-22] Feedback de YouTube Gemini (24-nov → 21-dic): aplicación para siguientes videos e ideas

Fuente: `raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md` (Ask Studio / Gemini, cifras completas y controles de fuente en [[absadev]]).

### Qué mueve el diagnóstico

- **El cuello ya tiene número exacto en la nueva etapa:** 398,619 usuarios nuevos en 28 días y +703% en Búsqueda gracias a los carruseles, pero **los usuarios recurrentes son solo 0.34% de las vistas** (contra 19.1% el 15-oct). Acquisition se resolvió en el feed de Shorts vía posts; **Retention (hacer que quien vio un carrusel vuelva por un video)** sigue siendo el muro.
- **Confirma el eje "sin humo" en Shorts:** cruzando Gemini con la API del 21-dic, _"2026 estuvo lleno de humo en IA..."_ (`EyWKHQxEDDQ`) hizo **618 vistas, 34 s de duración promedio y +3 subs** (~4.9 subs/1k, ~10× la referencia de 0.47 en shorts), mientras _"Siendo freelancer, teniendo mi trabajo..."_ (`ogPOCpDd57s`) hizo **937 vistas y 0 subs**. El escepticismo técnico + realidad sin filtros convierte; el alcance ligero sin fricción, no.
- **Matiz de confianza:** una de las dos citas que destaca Gemini (gestión de tokens y arquitectura) **ya aparecía en el reporte del 19-nov**, así que no es señal nueva de diciembre. Se usa el patrón temático porque converge con `EyWKHQxEDDQ` y el historial del canal, no porque la cita sea reciente.

### Cruce de las 3 recomendaciones de Gemini contra lo que ya existe

| Recomendación de Gemini                                                                                                                                                         | Contra lo ya registrado en el wiki                                                                                                                                                                                                                                                                                                                                                           | Qué aplicar en los siguientes videos                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Convertir carruseles ganadores en Shorts y largos** (certificación Claude, supervivencia de lenguajes, trucos de Claude Code) y enlazarlos para subir recurrentes (0.34%). | **Nuevo como motor principal** (solo [[serie-evals]] probaba acompañar un carrusel con 5 shorts + largo opcional). **Tensión abierta:** el 15-oct, Shorts → largo midió **0 vistas** (aunque nunca se probó con CTA explícito ni enlace sistemático, [[anatomia-del-short]]), y aún no hay datos de conversión post → video. Es hipótesis a medir, no efecto garantizado.                    | Tomar los carruseles ya validados en vistas —[[carrusel-claude-code-27-trucos]] (55.5K entre 3 partes), [[carrusel-rust-go-cpp]] (21K), [[carrusel-github-10-repos]] (89.8K, omitido por Gemini pero #1 en API) y [[carrusel-certificacion-claude-developer]] (ya acompañado por el Short `CSeuEbVhSwM`)— y grabarlos como **demostración o _journey_ real en video**, no como lectura de slides. Usar video relacionado + CTA explícito para probar por fin el puente a recurrentes. |
| **2. Profundizar en arquitectura y ahorro de tokens con IA** (serie práctica paso a paso con Claude Code y Firebase/Supabase).                                                  | **Valida y reprioriza material que ya existe:** [[episodio-028-patrones-agenticos]], [[episodio-029-supabase-vs-firebase]], [[prs-a-la-primera]] (índice chico + delta, 3% de tokens) y el banco de [[serie-fitexe-con-ia]] (guardado sin grabar desde el 15-oct). La cita de tokens viene de noviembre, pero el rendimiento de `EyWKHQxEDDQ` (+3 subs) sí es evidencia fresca de diciembre. | Convertir el tema en **serie en formato _journey_ / flujo real en producción** ("cómo dejé de quemar tokens sin romper mi app"), no en lista de tips sueltos (en agosto tip = 0.00 SPV vs. journey = 5.49–9.48). Anclar en artefactos reales de [[fitexe]] o [[sistema-mp-app]] (sin clientes, ni nombres, ni `.env`). Grabar las partes antes de subir la 1 (regla del 12-dic / [[patron-de-terminacion]]).                                                                          |
| **3. Aprovechar Flutter + proyectos rentables** (actualizar línea de _Flutter vs RN 2026_, mantenimiento con IA y cómo cobrar/monetizar apps propias).                          | **Confirma planes ya escritos:** [[podcast-comparaciones-moviles-guiones]] y [[comparaciones-moviles-guiones-sesion-25-oct]] ya programaban **A: _Flutter vs React Native 2027_** para enero y **D: _Stripe vs pagos in-app_**; [[guiones-feedback-daniel-dic-2026]] ya tiene M1 (poner precio en FitExe) y el consejo 4 de [[daniel]] fija el límite: **enseñar a cobrar, nunca presumir**. | **Añadir ronda/ángulo de "mantenimiento con IA y costo en tokens"** a _Flutter vs RN 2027_ (conecta con el carrusel _"¿Flutter o nativo? también se mide en tokens"_, 4,687 vistas). Para el salto de freelance a producto propio y precios: contar decisiones reales de cobro/arquitectura sin cifras privadas de FitExe salvo OK de [[carlos-emilio-blanco]].                                                                                                                       |

### Ideas concretas priorizadas para los próximos videos (enero 2027 en adelante)

Reglas del canal que siguen vigentes al ejecutar cualquiera de estas ideas: **techo de ~3.5 shorts/semana** (y no "subir por subir" tras las 46 publicaciones de esta ventana), **primero la búsqueda en títulos de largos**, **journey/escena vivida sobre tip**, y **parte 2 grabada antes de subir la 1** ([[patron-de-terminacion]]).

1. **Largo ancla de búsqueda (enero):** _Flutter vs React Native 2027_ — **ya guionizado** en [[comparaciones-moviles-guiones-sesion-25-oct]] (episodio A). **Ajuste por Gemini:** sumar una ronda/segmento sobre mantenimiento con IA y gasto en tokens (usando el ángulo del carrusel de Flutter vs nativo). Sostiene la línea que hoy lidera las horas largas (`KqK1rMaZxQQ`: 6.3 h con 279 vistas).
2. **Largo o miniserie de 3–4 Shorts (formato _journey_): "Cómo ahorro tokens y no rompo producción con Claude Code + Supabase/Firebase".** Reaprovecha [[prs-a-la-primera]] (índice chico + delta), [[serie-fitexe-con-ia]] y [[carrusel-claude-code-27-trucos]] (55.5K vistas). Un caso real por pieza (arquitectura de contexto, cuándo usar modelo chico, rails/verificación antes de tocar producción). Ataca directo la demanda de comentarios + el rendimiento de `EyWKHQxEDDQ`.
3. **Shorts puente desde carruseles ganadores (prueba controlada de retención):** elegir **solo 1 o 2 temas** a la vez para no romper el foco — candidatos:
   - _¿Solo sobreviven Rust, Go y C++?_ ([[carrusel-rust-go-cpp]], 21K vistas) → Short de postura/debate técnico con los datos ya verificados (Octoverse/SO/Android) + pregunta de fricción.
   - _Certificación Claude Developer_ ([[carrusel-certificacion-claude-developer]] + Short `CSeuEbVhSwM`) → solo convertir en miniserie _journey_ ("estudiando para el examen") **si** el usuario confirma que va a presentar el examen (evitar repetir la promesa abierta de Swift).
   - _Los 3 repos de "10 repos de GitHub" que sí uso_ ([[carrusel-github-10-repos]], 89.8K vistas) → Short demostrativo probándolos en pantalla.
4. **Largo / Shorts de "de freelance a producto propio y cómo cobrar":** ya existen los guiones base — **D (_Stripe vs pagos in-app_)** en [[comparaciones-moviles-guiones-sesion-25-oct]], **M1 (_pusimos el precio para que no nos dijeran que no_)** en [[guiones-feedback-daniel-dic-2026]] y el **I4 (_¿cobro 1 o 4 horas con IA?_)** de [[batch-noviembre-2026-shorts]]. Responder las dudas prácticas de comentarios sin violar el límite de no presumir ni filtrar datos de clientes.

**Alerta de foco ([[patron-de-terminacion]]):** con estas líneas ya hay **cinco frentes en cola** para enero (Comparaciones móviles, [[guiones-feedback-daniel-dic-2026]] L1, [[prueba-chamba-gringa-desde-adentro]], [[serie-evals]] y la serie de tokens/carruseles → video). El patrón medido del usuario es escalonar bien y multiplicar mal: conviene **elegir 1 largo + 1 serie corta por mes** en lugar de abrir las cinco a la vez.

**Desde qué ángulo comprimí:** prioricé qué confirma, qué corrige y qué ideas concretas suman a los próximos videos sin duplicar guiones ya escritos.

**Pendiente del usuario:** (1) confirmar si [[carrusel-certificacion-claude-developer]] ya salió publicado, (2) elegir cuál de las líneas entra primero en enero (junto con _Flutter vs RN 2027_), y (3) seguir registrando si hubo promoción pagada y métricas de likes/guardados en posts.

**Vigencia:** el principio de puente _carrusel (descubrimiento) → video (retorno/comunidad)_ es de **vida media** (mientras YouTube empuje posts en el feed de Shorts); los temas ganadores y el 0.34% de recurrentes son de **vida corta**.

## [2026-12-22] YouTube Studio Publicaciones: +427 subs confirmados, comentarios reales y calendario programado (22-dic → 2-ene)

Fuentes: `raw/blackicelabs/absadev-yt-report-2026-12-22.txt` (API 22-nov → 19-dic) y `raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md` (Studio: Contenido → Publicaciones y Estadísticas → Publicaciones 24-nov → 21-dic). Resuelve los puntos pendientes (1) y (3) del corte de Gemini de hoy mismo.

### El embudo AARRR actualizado (cierre 2026-12-22)

| Etapa           | 19-nov (API)          | 22-dic (API 22-nov→19-dic + Studio Posts 24-nov→21-dic)                                      | Lectura                                                                                             |
| --------------- | --------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Acquisition** | 13,893 vistas         | **360,947 vistas API** (98.3% Posts) · **403,937 impr. Posts**                               | ✅ resuelto en feed de Shorts vía carruseles                                                        |
| **Activation**  | 7 coment. / 31 videos | 1 coment. en videos (API) · **42 coment. en 37 posts** (Studio)                              | 🟡 vida real en posts de debate (`Rust/Go/C++`: **21 coment.**), plano en videos                    |
| **Retention**   | 0 netos (SPV 0.00)    | **+452 netos API** (SPV 1.25) · **+427 atribuidos a Posts** (Studio) · **0.34% recurrentes** | 🟡 **subs desbloqueados vía Posts** (8,410, ~3.2 meses a 10K), pero **retorno a videos sigue roto** |
| **Referral**    | —                     | 6 shares en videos (API) · 2,866 likes en Posts (0.4% tasa)                                  | 🟡 guardados de posts no expuestos por Studio                                                       |
| **Revenue**     | sin dato              | **MXN 36.50 / 28d** (Studio Contenido)                                                       | ✅ YPP confirmado · 🔴 RPM de Posts marginal (~MX$0.03/1k vistas)                                   |

### Hipótesis de formato contrastadas con datos de Studio (24-nov → 21-dic)

- **Debate con datos vs. listas para Activation (comentarios):** [[carrusel-rust-go-cpp]] (13-dic, debate con datos) generó **21 comentarios** sobre 18,684 impresiones — la **mitad exacta** de los 42 comentarios acumulados en los 37 posts del mes, y **10× más comentarios** que [[carrusel-github-10-repos]] (2 comentarios sobre 68,530 impresiones y 499 likes). **Inferencia:** las listas de herramientas/repos traen alcance y likes; los carruseles de postura/debate con pregunta cerrada mueven comentarios (Activation).
- **Dos posts el mismo día (prueba del 3-dic):** [[carrusel-skills-no-agentes]] (28,511 impr. / 187 likes) y [[carrusel-ios-2030]] (14,245 impr. / 92 likes) salieron ambos el 3-dic y ambos quedaron en el top 12. Dos posts el mismo día no mataron el alcance — aunque en el calendario programado hay otro día doble (2-ene-2027, 45 min de diferencia) que conviene vigilar.
- **Control de paleta iOS (3-dic vs. 4-dic):** [[carrusel-ios-2030]] (paleta amarilla, 14,245 impr. / 92 likes) superó ×15 en alcance a [[carrusel-app-ios-10k]] (4-dic, paleta morada original, 914 impr. / 17 likes), aunque el segundo tuvo mayor tasa de me gusta (1.1% vs. 0.2%). No es comparación limpia (cambia el gancho y el segundo llegó un día después).
- **Serie por partes ([[carrusel-claude-code-27-trucos]]):** Partes 1 y 2 salieron el mismo día (29-nov) y Parte 3 el 1-dic. Impresiones: **31,976 → 19,518 → 20,112**; likes: **217 → 131 → 114**. La serie sostuvo ~63% del alcance de la parte 1 hasta la parte 3: el formato por partes **sí retiene** en carruseles.
- **Tema repetido — 5 vs. 10 habilidades:** _5 habilidades_ (24-nov: 4,619 impr., 60 likes, 0.6%) vs. [[carrusel-habilidades-10-2027]] (7-dic: 3,635 impr., 81 likes, **1.1%**). Repetir el tema con más concreción (cursos gratis) casi duplicó la tasa de like.
- **Listas de GitHub — 10 repos vs. 8 repos:** [[carrusel-github-10-repos]] (6-dic: 68,530 impr., 499 likes, 0.4%) vs. [[carrusel-github-8-repos-aburrido]] (15-dic: 7,067 impr., 70 likes, 0.7%). El segundo tiene 9 días menos de vida y casi el doble de tasa de like, pero 10× menos distribución inicial.
- **Nuevos (18–21 dic, aún sin asentar 7 días):** `iOS 27.3` (18-dic: 5,718 impr., 33 likes), `molten_glass` con Daniel (18-dic: 1,716 impr., 20 likes), `Nano Banana 3` (19-dic: 2,651 impr., 41 likes), `AI Evals` (20-dic: 2,850 impr., 35 likes), `Harness²` (21-dic: 1,080 impr., 30 likes) y `Certificación Claude Developer` (21-dic: 832 impr., 30 likes, **1 coment.** con pregunta A/B/C/D). No juzgar alcance todavía (§7: ventana incompleta).

### Calendario real programado en YouTube Studio — Publicaciones (al 2026-12-22)

**Colchón activo:** **13 carruseles de 9 imágenes programados** (del `22-dic-2026` al `02-ene-2027`, hora local GMT-0600; todos sincronizados al calendario **`Absa.AI`** de Apple Calendar). En contraste, el colchón de **videos/Shorts programados está en 0** (regla de colchón ≥3 vigente solo en Posts, no en video).

|   # | Fecha y hora (GMT-0600) | Carrusel programado                                               | Post ID                                | Nota / vínculo                        |
| --: | ----------------------- | ----------------------------------------------------------------- | -------------------------------------- | ------------------------------------- |
|   1 | Mar 2026-12-22 · 14:00  | ¿La IA ya programa por ti? (7 hábitos que no se delegan)          | `UgkxXl6tiLiGH9Gl3Ml9-_pEIsyHU42JvQ7m` | `habitos-7-ia`                        |
|   2 | Mié 2026-12-23 · 14:45  | Claude ya no es solo un chat (5 novedades de Anthropic)           | `UgkxY8iVHDdnI6spmXu02F75jL71olzKkWFG` | `claude-5-novedades`                  |
|   3 | Jue 2026-12-24 · 14:45  | ¿Flutter está muerto? (¿Por qué sigo eligiendo Flutter?)          | `Ugkx1mw1WcCYGESe2skQkUja4y8EMSBo__VS` | [[carrusel-flutter-sigo-eligiendo]]   |
|   4 | Vie 2026-12-25 · 13:15  | Así corre Netflix sus modelos de IA (contrato/arquitectura)       | `UgkxXpM1rcCYFv4PbgRV8_SFJfo7AykSAjvp` | `netflix-inferencia`                  |
|   5 | Sáb 2026-12-26 · 13:00  | 10 herramientas de IA open source                                 | `UgkxB_6Sda1fWiqHuIC-noQMvzV6udjcn_4Q` | `10-herramientas-ia-open-source`      |
|   6 | Dom 2026-12-27 · 13:30  | 7 errores al programar con IA                                     | `Ugkx8PkufYiz0bGNowreR6opHyS3Xz5dY_dJ` | `7-habitos-inefectivos-ia`            |
|   7 | Lun 2026-12-28 · 13:30  | Agentes de IA en Android Studio (4 pasos + 30 skills)             | `Ugkx7sIA7CPg8O8eaE6OlDLY3fyjmXz99ktJ` | `android-studio-agentes`              |
|   8 | Mar 2026-12-29 · 13:45  | 7 herramientas de IA para programar que casi nadie usa            | `UgkxWVjWkG3qtODOKpRdyS4u4cV2JH0iOh8T` | `7-herramientas-ia-devs`              |
|   9 | Mié 2026-12-30 · 12:45  | Agentes de IA en Android como Tech Lead (`AGENTS.md` + worktrees) | `Ugkxr-bpeHkZSTHz9lYSLDJW4ohgr5UsH9oc` | `android-agentes-tech-lead`           |
|  10 | Jue 2026-12-31 · 14:15  | 9 repos de GitHub de IA (6 son skills)                            | `UgkxAFQwgwOvj-bKle7pOPzvwv9L_lLV5N9y` | `github-9-repos-skills`               |
|  11 | Vie 2027-01-01 · 14:45  | 10 proyectos de GitHub raros que resuelven problemas reales       | `UgkxYl5CmUD05ADg0jWC9oqOROWAacwwaqx4` | `github-10-proyectos-raros`           |
|  12 | Sáb 2027-01-02 · 13:30  | 5 hábitos de programadores legendarios (lista 1–5)                | `UgkxTnSvGz6-Xxtk0KQbUjPdG6HYExsT8olk` | `5-habitos-programadores-legendarios` |
|  13 | Sáb 2027-01-02 · 14:15  | Negocios con IA 2026: 17 ideas con Gemini (filtro 3 R)            | `UgkxROR7ZwiDjLYCne7ixistaTACIVb2Ofvb` | `17-negocios-ia-gemini`               |

⚠️ **Alerta de calendario:** el **sábado 2 de enero de 2027** tiene **dos carruseles programados con 45 minutos de diferencia** (`13:30` y `14:15`). Si no fue intencional, conviene mover uno al domingo 3 de enero para mantener 1/día y extender el colchón.

### Qué alimentar después (regla §9 de `youtube-analytics`, sin abrir frentes nuevos)

- **Posts (carruseles) ya cubiertos hasta el 2-ene-2027:** no hace falta fabricar más carruseles esta semana; el cuello ahora es **convertir el nuevo flujo de +427 subs/mes en audiencia recurrente de video** (0.34% actual) y sostener Activation con preguntas de debate/selección numerada (el patrón que dio 21 comentarios en `Rust/Go/C++`, replicado en el post #12 del 2-ene con opciones 1–5).
- **Video (0 programados hoy):** proteger el presupuesto de 4–6 h/semana eligiendo **1 largo + 1 serie corta para enero** de los planes ya escritos: _Flutter vs React Native 2027_ ([[comparaciones-moviles-guiones-sesion-25-oct]] + ángulo de tokens) y una sola serie corta (_journey_ de tokens/arquitectura o [[prueba-chamba-gringa-desde-adentro]], grabando las 3 partes antes de subir la 1).

**Desde qué ángulo comprimí:** integré la API con Studio Publicaciones para cerrar los huecos de atribución de subs, comentarios, monetización y calendario programado sin duplicar los datos ya asentados el 21–22 dic.

**Vigencia:** el calendario programado y las cifras de 28 días son de **vida corta**; la separación de función entre carruseles de lista (alcance/subs) y carruseles de debate con datos (comentarios/Activation) es un hallazgo de **vida media** a confirmar en enero.

## [2026-12-22] Diagnóstico de Shorts desde YouTube Studio (28d y 90d): regla de dos puertas y cierre de los clips del 029

Fuente: `raw/blackicelabs/absadev-youtube-studio-shorts-2026-12-22.md` (cifras completas en [[absadev]]). Cierra el hueco de _"% que eligió verlo"_ en Shorts abierto desde el 15-oct y confirma **0 Shorts programados** en Studio.

### Tres conclusiones medidas sobre los 50+ Shorts del trimestre (`23-sep → 21-dic`)

1. **Clips recortados de podcast vs. Shorts grabados a propósito — veredicto cerrado (3.ª réplica):**
   - **Clips del [[episodio-029-supabase-vs-firebase]]** (7 clips, `25-nov → 7-dic`, incluso con edición reforzada de hooks, tarjetas y SFX): mediana de **`Se quedaron para mirar` = 25.8%** (rango 18.5%–40.0%), 1,648 vistas, **+2 subs**. Repite casi al punto el **29%** de los clips del [[episodio-024-carrera-de-la-rata]] en octubre.
   - **Shorts grabados a propósito en diciembre (5 de 5):** `Certificación Claude` **63.9%**, `tqm Gemini` **54.1%**, `2026 humo IA` **53.5%**, `Freehand` **53.4%**, `Servicios Firebase` **51.2%** — **todos por encima del 51%**.
   - **Decisión respaldada por datos:** confirma la regla del 15-oct y el hábito #5 de Katie Steckly (26-oct): **no subir clips recortados del podcast a YouTube Shorts**; si un tema del largo vale un Short, volver al guion y grabarlo a cámara como Short nativo.
2. **La regla de dos puertas para convertir suscriptores en Shorts (patrón de vida media):**
   - **Puerta 1 (`Se quedaron para mirar` ≥ 50%):** separa si el gancho frenó el scroll. Los 4 Shorts que más subs dieron en 90 días (`CSeuEbVhSwM` +4, `M-rsCJn9h8g` +4, `EyWKHQxEDDQ` +3, `1XHbKgWFryQ` +1) están todos entre **51.8% y 63.9%**.
   - **Puerta 2 (`% reproducido` ≥ 60% o confesión fuerte):** separa alcance vacío de suscripción. `Siendo freelancer... tqm Gemini` pasó la Puerta 1 (**54.1%**) y alcanzó **937 vistas**, pero se cayó en la Puerta 2 (**20.0% reproducido**, 12 s) → **0 subs**. En cambio, `2026 humo IA` (**63.9%**) y `¿Contratarías a un junior?` (**64.1%**) pasaron ambas puertas y convirtieron **3.1–4.9 SPV**.
   - **Noticias/hashtags de temporada (`#CruisingIntoTheHolidays`, Nvidia, ramen):** `Tenemos nuevo CEO de Nvidia` (61.4% stayed, 1,296 vistas) y `ramen en Shinjuku` (1,184 vistas) dieron **0 subs**; los 8 Shorts con `#CruisingIntoTheHolidays` promediaron ~24% stayed y +1 sub total. Siguen siendo alcance prestado sin conversión.
3. **Primera señal del puente carrusel ↔ Short en tono confesión (⚠️ n = 1, 24 h):**
   - `Certificación Claude Developer: me da miedo no pasarla` (`CSeuEbVhSwM`, 21-dic, acompaña a [[carrusel-certificacion-claude-developer]]) abrió con **63.9% se quedaron** y **+4 subs en 199 vistas** (SPV **20.1**, el más alto del trimestre).
   - **Cautela (§7):** solo tiene 24 horas (evaluable el **2027-01-07**) y es n = 1, pero converge con el hallazgo de agosto (_confesión/journey_ 5.49–9.48 SPV vs. _tip_ 0.00 SPV) y con la recomendación de puente carrusel → video del 22-dic.

**Calendario:** todos los Shorts publicados faltantes desde el 24-sep hasta el 21-dic se sincronizaron al calendario `Absa.AI` en Apple Calendar (sin duplicar los ya registrados en octubre–noviembre).

**Vigencia:** los porcentajes por Short son de **vida corta**; la regla de _dos puertas_ (`≥50% se quedaron` + `≥60% reproducido` o confesión) y el cierre definitivo contra clips recortados en YouTube Shorts son principios de **vida media-larga**.

## [2026-12-24] Seguimiento Ask Studio (28d al 23-dic): `CSeuEbVhSwM` sostiene gancho al escalar y filtro sobre `ogPOCpDd57s`

Fuente: `raw/blackicelabs/youtube-ask-studio-28d-2026-12-24.md` (cifras globales y controles en [[absadev]]). Solo se registra el delta incremental frente al corte del 22-dic:

- **Momentum y caída del largo:** en +48 h la ventana móvil sumó +42.9K vistas (**452,765**), +47 h (**563.5 h**), +41 subs netos (**+533**) y Búsqueda llegó a **16,865 vistas (+740%)**; en paralelo, **los largos de catálogo bajaron −33.5%** por 0 estrenos largos en el mes (y 0 videos programados). Refuerza publicar **1 largo de búsqueda en enero** (_Flutter vs React Native 2027_) sin abrir frentes nuevos.
- **El puente carrusel ↔ Short confesión pasa su primera prueba de escala (⚠️ sigue n = 1, ~72 h):** `CSeuEbVhSwM` creció a **729 vistas** conservando **61.9% se quedaron para mirar** (Puerta 1 muy por encima del umbral de 50%). Sigue pendiente confirmar Puerta 2 (% reproducido y subs acumulados) en Studio el **2027-01-07**.
- **Corrección a la recomendación #1 de Ask Studio (`ogPOCpDd57s`):** Ask Studio propone convertir `ogPOCpDd57s` en video largo mirando solo la Puerta 1 (54.2% se quedaron), pero nuestro corte directo de Studio Shorts del 22-dic ya probó que **falló la Puerta 2 (20.0% reproducido, 12 s, 0 subs)**. Mantener la regla de dos puertas: priorizar como largos/series los temas validados en ambas puertas (`EyWKHQxEDDQ`, _Flutter vs RN 2027_, y `CSeuEbVhSwM` solo si confirma retención/subs y si el usuario decide presentar el examen para no repetir el caso Swift).
- **Búsqueda y comentarios:** las keywords sugeridas (`Claude Code`, `Firebase`, `Supabase`, `arquitectura Flutter`) confirman la regla de títulos buscables ya vigente; la cita de tokens (`UgxGBcmq5ai5HOYCiQN4AaABAg`) lleva 4 reciclajes desde octubre y no es señal fresca, mientras que el comentario nuevo sobre Flutter vs React Native sí respalda el largo ancla de enero.

**Desde qué ángulo comprimí:** solo el delta frente al 22-dic y la aplicación del filtro de dos puertas sobre las recomendaciones de IA.

**Vigencia:** **vida corta** para las métricas de 28d; **vida media** para el filtro de dos puertas frente a recomendaciones superficiales de IA.

## [2026-12-24] Economía real del canal (ingresos nov-2026): el largo técnico en computadora sostiene el dinero

Fuente: `raw/blackicelabs/youtube-ask-studio-ingresos-nov-2026-2026-12-24.md` (cifras completas en [[absadev]]).

- **Desacoplamiento confirmado entre crecimiento y dinero:** Publicaciones/carruseles y Shorts traen alcance y subs (+427 subs en Posts, vistas +125% en nov), pero **diluyen el RPM** (\$8.69 → \$4.90 MXN, −44%; Posts rinden ~MX\$0.03/1k). El dinero real viene del **catálogo largo evergreen de Flutter + IA / backend** (`zYvvLj-4iN4`, `jmhxyr75fuU`, `KqK1rMaZxQQ` = 35% de ingresos) visto en **computadora (6% vistas → 29% ingresos)**, **YouTube Premium (32%, +80%)**, **España (14%→25%)** y **EE.UU. (3%→17%)**.
- **Doble confirmación contra recortar clips del podcast:** en [[episodio-029-supabase-vs-firebase]], el largo generó **\$4.53 MXN** en noviembre contra **\$0.72 MXN** de los 7 clips juntos (**6.3× más**), sumándose al cierre por retención (25.8% vs. >51%).
- **Cautela sobre la táctica de Ask Studio ("Shorts → largo"):** el **tema y formato** (largos técnicos de flujos reales con Flutter + Claude o Firebase/Supabase) están 100% validados por los datos; sin embargo, el **mecanismo** de empujar audiencia desde Shorts hacia largos midió **0 vistas** el 15-oct (aún pendiente de probar con video relacionado + CTA explícito). Hoy los largos monetizan por **Búsqueda y catálogo evergreen en escritorio**, no por arrastre desde Shorts.
- **Implicación para el Objetivo #9 ([[objetivos-vida-2026-2027]], 200 → 1,000 MXN/mes):** con MX\$36.50–40.20/mes el canal está en ~20% del primer escalón; mover AdSense/Premium exige publicar **1–2 largos técnicos buscables al mes** (empezando en enero por _Flutter vs React Native 2027_ + un largo de flujo real _Flutter + Claude Code / ahorro de tokens y arquitectura_), no más volumen de Shorts ni carruseles.

**Desde qué ángulo comprimí:** crucé la estructura de ingresos/RPM de noviembre con la estrategia de formatos, la regla de dos puertas y el Objetivo #9.

**Vigencia:** **vida corta** para montos de noviembre; **vida media-larga** para la estructura desktop/Premium/EE.UU./España y la tesis de largos evergreen.

## [2026-12-24] Cuatro ideas de video de Ask Studio: cruce contra el backlog y priorización

Fuente: `raw/blackicelabs/youtube-ask-studio-ideas-videos-2026-12-24.md` (Ask Studio / Gemini de YouTube Studio; confianza baja: son ideas generadas por IA, no demanda verificada comentario por comentario en `raw/`).

| Idea de Ask Studio | Cruce con el wiki y datos del canal | Prioridad / acción |
| --- | --- | --- |
| **1. Cómo monetizar una app en Flutter con suscripciones y anuncios sin morir en el intento** | Ya tiene guion escrito: **D (_Stripe vs pagos in-app_)** en [[comparaciones-moviles-guiones-sesion-25-oct]] (previsto ~feb-2027) + `M1` en [[guiones-feedback-daniel-dic-2026]]. Alineado con los largos evergreen de Flutter que sostienen ingresos ([[absadev]]). | **Alta (con recorte).** Quitar **anuncios** (no hay experiencia real documentada en [[fitexe]]; rompería "habla de lo que te pasa") y separar **notificaciones con la app cerrada** a un Short de Serie 4 (en FitExe sí existe Firebase Messaging). Requiere OK de [[carlos-emilio-blanco]] para hablar de cobro/negocio de FitExe y mantener la regla de [[daniel]] (enseñar a cobrar, nunca presumir). |
| **2. Cómo hacer que tu app creada con IA no parezca hecha por IA** | Conecta con el #1 en ingresos de nov-2026 (`zYvvLj-4iN4`, _Flutter + Claude_, \$5.31 MXN), el carrusel _"Design system en 20 minutos"_ (18,854 vistas), y `docs/ui-guidelines.md` / atomic design de [[fitexe]]. Sin guion aún. | **Media.** Excelente candidato para **2.º largo de Q1 (feb/mar)** aterrizado a design system y componentes reales en Flutter + Claude Code (evitando humo estético genérico). |
| **3. Tests adversariales en Claude Code para que la IA no apruebe código roto** | Ya tiene evidencia vivida y documentada en [[prs-a-la-primera]] (el límite de `verify` revisándose contra su propia prosa, mocks que dan falsos verdes y *mutation testing* / *break checks*). Conecta con [[carrusel-claude-code-27-trucos]] (55.5K vistas) y [[carrusel-ai-evals]] / [[serie-evals]], nace de una recomendación de la comunidad (Serie 4), encaja con el eje "sin humo" validado por `EyWKHQxEDDQ` (+3 subs, 4.85 SPV) y apunta al largo técnico en computadora que monetiza mejor. | **#1 — Mejor idea nueva.** No requiere permiso externo y se **fusiona** con la línea #2 de "arquitectura y calidad con Claude Code" del 22-dic en vez de abrir un frente adicional ([[patron-de-terminacion]]). |
| **4. De cero a la App Store con Flutter usando Claude Code paso a paso** | Alto costo de producción para el presupuesto de 4–6 h/semana (riesgo de quedar a medias por [[patron-de-terminacion]], como el caso Swift), formato tutorial genérico y hoy [[fitexe]] distribuye vía Firebase App Distribution / `fastforge` sin un lanzamiento activo a App Store registrado. | **Baja / posponer.** Solo grabarla si coincide con subir una app real propia. |

**Lectura táctica:** no desplazar el largo ancla de enero (**_Flutter vs React Native 2027_**, ya guionizado, ante la caída de −33.5% en catálogo largo). Para el siguiente largo, elegir entre **Idea 3 (Tests adversariales en Claude Code)** o **Idea 1 recortada (Guion D: Stripe vs pagos in-app)** y sostener el techo de 1–2 largos técnicos al mes sin multiplicar frentes.

**Desde qué ángulo comprimí:** crucé las cuatro sugerencias de IA contra la evidencia vivida en el wiki, la estructura real de ingresos en escritorio de noviembre, los guiones ya escritos y las restricciones de foco ([[patron-de-terminacion]], 4–6 h/semana).

**Vigencia:** **vida corta** para las ideas/intereses sugeridos por IA; **vida media-larga** para los criterios de filtro (experiencia vivida, presupuesto 4–6 h/sem, foco de [[patron-de-terminacion]] y largos técnicos en escritorio).
