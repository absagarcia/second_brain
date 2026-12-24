---
title: Absadev
type: entity
domain: [blackicelabs]
created: 2026-07-16
updated: 2026-12-24
sources:
  - path: raw/blackicelabs/youtube-ask-studio-ingresos-nov-2026-2026-12-24.md (Ask Studio / Gemini de YouTube Studio, reporte de ingresos de noviembre 2026 vs. octubre 2026)
    fact_date: 2026-11-30
    ingest_date: 2026-12-24
    confidence: medium   # cifras de primera parte (ingresos, RPM, fuentes, top 3, país y dispositivo) dentro de un resumen generado por IA; la sugerencia táctica final es síntesis de IA (baja)
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-24.md (Ask Studio / Gemini de YouTube Studio, "últimos 28 días" al 2026-12-23)
    fact_date: 2026-12-23
    ingest_date: 2026-12-24
    confidence: low   # síntesis e ideas generadas por IA de la plataforma (recicla por 4.ª vez la cita de tokens UgxGBcmq5ai5HOYCiQN4AaABAg y recomienda alargar ogPOCpDd57s omitiendo su 20% de retención y 0 subs); las cifras globales y por pieza son de primera parte
  - path: raw/blackicelabs/absadev-youtube-studio-shorts-2026-12-22.md (YouTube Studio: Contenido → Shorts + Estadísticas → Shorts 28d y 90d con "Se quedaron para mirar %", vistas interesadas e ingresos)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high   # primera parte directo de YouTube Studio; cierra % eligió verlo en Shorts desde el 15-oct y confirma 0 Shorts programados
  - path: raw/blackicelabs/absadev-yt-report-2026-12-22.txt (yt_report.py + desglose por creatorContentType vía YouTube Analytics API v2, ventana 2026-11-22 → 2026-12-19)
    fact_date: 2026-12-19
    ingest_date: 2026-12-22
    confidence: high   # API de primera parte; incluye desglose por tipo y 38 posts
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones — 13 programadas + 37 publicadas — y Estadísticas → Publicaciones 24-nov → 21-dic)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high   # primera parte directo de YouTube Studio; cierra atribución de subs, likes/comentarios de posts e ingresos estimados
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md (Ask Studio / Gemini de YouTube Studio, "últimos 28 días" al 2026-12-21)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: low   # síntesis e ideas generadas por IA de la plataforma (recicla una cita ya reportada el 19-nov); las cifras globales son de primera parte y cuadran en dirección con la API del 21-dic
  - path: raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt (YouTube Analytics API v2, ventana 2026-11-21 → 2026-12-18)
    fact_date: 2026-12-18
    ingest_date: 2026-12-21
    confidence: high   # API de primera parte; no reporta likes ni comentarios de posts
  - path: raw/blackicelabs/absadev-yt-report-2026-11-19.txt (yt_report.py, ventana 20-oct → 16-nov, más métricas por video consultadas por ID hasta el 18-nov)
    fact_date: 2026-11-16
    ingest_date: 2026-11-19
    confidence: high   # API de primera parte
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-11-19.md (Ask Studio, "últimos 28 días")
    fact_date: 2026-11-17
    ingest_date: 2026-11-19
    confidence: low   # IA de YouTube; su +11 neto choca con el 0 de la API
  - path: raw/blackicelabs/youtube-noviembresprint26-2026-11-02.md (anuncio del sprint de monetización, sin remitente ni requisitos)
    fact_date: 2026-11-01
    ingest_date: 2026-11-02
    confidence: medium
  - path: conversation (advisor session with the user, screenshots of YouTube Studio + TikTok analytics)
    fact_date: 2026-07-16
    ingest_date: 2026-07-16
    confidence: high   # first-party owner data + creator's own account
  - path: conversation (user screenshots — YouTube Studio + TikTok Estadísticas, week 1 of the streak)
    fact_date: 2026-07-28
    ingest_date: 2026-07-28
    confidence: high   # first-party owner data; single week, so noisy but not doubtful
  - path: YouTube Analytics API v2 vía skills/youtube-analytics (wa-agent), ventana 2026-07-11 → 2026-08-07
    fact_date: 2026-08-07
    ingest_date: 2026-08-10
    confidence: high   # API de primera parte, no captura de pantalla ni lectura manual
  - path: raw/blackicelabs/absadev-tiktok-2026-08-10/ (export nativo de TikTok Analytics — Overview, Viewers, Content, FollowerHistory, FollowerActivity, FollowerGender, FollowerTopTerritories)
    fact_date: 2026-08-09
    ingest_date: 2026-08-10
    confidence: high   # export de primera parte de la plataforma; ver caveats de año y de muestreo
  - path: conversation (consejo de [[daniel]] sobre el guion de los shorts)
    fact_date: 2026-08-20
    ingest_date: 2026-08-20
    confidence: medium   # opinión de un par, de segunda mano, n = 1
  - path: YouTube Analytics API v2 vía skills/youtube-analytics (wa-agent), ventana 2026-08-03 → 2026-08-30
    fact_date: 2026-08-30
    ingest_date: 2026-09-02
    confidence: high   # API de primera parte
  - path: conversation (usuario reporta resultados de dos TikToks, sin export de plataforma)
    fact_date: 2026-09-08
    ingest_date: 2026-09-08
    confidence: medium   # primera parte pero cifras aproximadas ("más de", "como"), sin export verificable
  - path: conversation (resumen automático del "asistente" de TikTok, pegado por el usuario)
    fact_date: 2026-09-09
    ingest_date: 2026-09-09
    confidence: medium   # primera parte pero automatizado, sin ventana ni fecha de corte — mismo riesgo anotado el 10-ago
  - path: YouTube Analytics API v2 vía skills/youtube-analytics (wa-agent), ventana 2026-08-10 → 2026-09-06
    fact_date: 2026-09-06
    ingest_date: 2026-09-09
    confidence: high   # API de primera parte
  - path: raw/blackicelabs/absadev-youtube-studio-2026-09-09/ (export nativo de YouTube Studio, primer export con impresiones/CTR, acumulado de por vida)
    fact_date: 2026-09-09
    ingest_date: 2026-09-09
    confidence: high   # export de primera parte, pero acumulado de por vida, no de la ventana de 28d
  - path: raw/blackicelabs/absadev-youtube-studio-2026-09-09-28d/ (export nativo de YouTube Studio, filtrado a la ventana exacta 12-ago → 08-sep)
    fact_date: 2026-09-09
    ingest_date: 2026-09-09
    confidence: high   # export de primera parte, ventana exacta — el que cierra el hueco de empaquetado
  - path: raw/blackicelabs/absadev-youtube-api-2026-10-07.md (Analytics + Data API con los módulos de `yt_analytics.py`)
    fact_date: 2026-10-04     # último día asentado
    ingest_date: 2026-10-07
    confidence: high          # primera parte, por video; sin impresiones/CTR
  - path: raw/blackicelabs/absadev-yt-report-2026-10-07.txt (salida de `yt_report.py --period month` tras corregir la racha)
    fact_date: 2026-10-04
    ingest_date: 2026-10-07
    confidence: high
  - path: raw/blackicelabs/absadev-tiktok-promocion-y-seguidores-2026-10-07.md (dicho por el usuario)
    fact_date: 2026-10-07
    ingest_date: 2026-10-07
    confidence: medium        # cifras de la promoción "como 600" / "como 1,200"; sin decir qué videos
  - path: raw/blackicelabs/absadev-tiktok-videos-promocionados-2026-10-07.md (dicho por el usuario, con links)
    fact_date: 2026-10-07
    ingest_date: 2026-10-07
    confidence: high
  - path: raw/blackicelabs/absadev-instagram-insights-2026-10-07.md (Account insights pegado)
    fact_date: 2026-10-07
    ingest_date: 2026-10-07
    confidence: medium        # primera parte, pero sin ventana visible ni crecimiento de seguidores
  - path: raw/blackicelabs/absadev-tiktok-2026-10-07/ (export de TikTok Studio, 60 días, Overview.csv + Content.csv)
    fact_date: 2026-10-05
    ingest_date: 2026-10-07
    confidence: medium        # primera parte, pero sin columna de seguidores y con vistas pagadas mezcladas
  - path: conversation (el usuario dice que pagó promoción por seguidores en 2 TikToks, 2026-10-07)
    fact_date: 2026-10-07     # fecha de la declaración; fechas y monto de la promoción desconocidos
    ingest_date: 2026-10-07
    confidence: high          # declaración propia; falta saber cuáles 2 videos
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
  - path: raw/blackicelabs/absadev-youtube-month-in-review-2026-09.md (correo "September Creator Month in Review" de YouTube, pegado por el usuario)
    fact_date: 2026-09-30
    ingest_date: 2026-10-23
    confidence: medium        # primera parte pero resumen de correo: no define si "views" son vistas o vistas comprometidas, y choca con la API (ver sección)
  - path: raw/reflections/chat-daniel-genaro-export-completo-2026-10-29.md
    fact_date: 2026-10-26
    ingest_date: 2026-10-29
    confidence: medium   # datos de la API de YouTube obtenidos por el agente de WhatsApp del usuario y pegados en el chat; el cruce con el wiki lo hizo ese agente
---

# Absadev

Personal dev-content brand of the user (a full-stack dev). Umbrella brand from which `blackicelabs` (podcast / content /
social-media work) derives. Spanish-language, LatAm audience.

- YouTube: **@Absadev** — <https://www.youtube.com/@Absadev>
- TikTok: **absa.dev** — bio _"Documentando mi camino de Dev a AI Engineer"_

## Creator profile (what drives the content)

- **Full-stack TypeScript** (Node.js + Postgres) — his paying job. Works
  and presents **in English, in a "gringo" corporate environment** —
  adapting to that culture is a lived, ongoing experience (and a rare
  content angle in dev-LatAm).
- **Loves mobile apps / Flutter** ("me mama") — his happy place. **Wants
  to learn Swift.**
  > **Corrección 2026-08-18 — la promesa de Swift, tercer estado.** Lo declarado
  > el 23-jul (_"voy a aprender Swift"_) sigue sin cumplirse: al mes, el usuario
  > reporta que **no lo estudió como quería porque otras prioridades ganaron**, y
  > cambió el guion del video para decirlo en cámara. No se borra lo anterior:
  > (1) 23-jul se anunció, (2) 9-ago se re-enmarcó a _"una semana **con** Swift"_
  > para salvar la fecha, (3) 18-ago se declara detenido. **"Quiere aprender
  > Swift" es un deseo declarado, no una actividad en curso** — y así debe leerse
  > en cualquier página que lo cite. Contenido de vida corta: sujeto a cambiar en
  > el próximo intento, que el usuario plantea "más chico y con fecha".
  > ⚠️ Riesgo medible: el anuncio de Swift es el video de **mayor SPV del canal
  > (9.48)**; parte de los suscriptores llegaron por esa promesa.
- Doing a **master's thesis** (in progress as of 2026-07).
- **Runs** (correr) — personal, humanizing thread.
- **Making content since 2017**, but **by his own account has never been
  truly consistent** — see [[estrategia-contenido-absadev]] for why this
  is treated as the #1 lever, not the algorithm.
- **Most-himself content = comparisons.** He specifically loves doing
  things like _"Flutter vs React Native"_ — and that video was in his
  YouTube top-3 by views. Enjoyment and performance coincide there.

## Goal

Reach **10k YouTube subscribers** — but the 10k is the scoreboard, not the
prize. Stated real objectives (advisor session, 2026-07-16):
**community / enjoying it, plus eventually monetizing.** Language locked to
**Spanish (LatAm)**; primary platform **YouTube + repurpose** to
TikTok/Reels; sustainable time budget **4-6 h/week**.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (as of 2026-07-16)

> These figures decay fast (views/subs/revenue change weekly). Treat as a
> baseline for measuring progress, **not** a durable fact. The strategy in
> [[estrategia-contenido-absadev]] is the long-lived part.

**YouTube @Absadev (last 28 days):**

- 7,856 subscribers (+7 in period, ↓ vs usual)
- 3,926 views — flagged **below the channel's own norm of 14,900–24,000
  views / 28 days** (a slump, not a baseline)
- 75.6 h watch time; **$33.02** estimated revenue
- Top recent videos: _"Hoy Argentina le gana a…"_ (284 — **off-niche,
  soccer, not dev**), _"Ya estoy haciendo la tesis…"_ (118),
  _"Flutter vs React Native 20…"_ (26)

**TikTok absa.dev (last 60 days):**

- 4.5K followers, 78K total likes, following 90
- 34.5K video views (**−56.8%**), 238 profile views, 964 likes,
  **1 comment (−98.8%)**, 147 shares, $0 rewards
- The single most telling number: **1 comment / 60 days** → the bottleneck
  is _conversation_, not reach.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (as of 2026-07-28, week 1 of the streak)

> Second snapshot. The 2026-07-16 one above is **kept as written** — this is a
> before/after pair, not a correction. One week of data: directional, not proof.

**YouTube (last 28 days):** 7,861 subs (**+8** in period, ↓), **4.8K views**
(↑ from 3,926, still far below the channel's own 14.9K–24K norm), 75.1 h watch
time (flat), **MX$28.53** revenue (↓ from $33.02).

**The three videos of batch #1** (published 23 / 25 / 27 jul, every 2 days):

| Video                                         | YouTube                                                                | TikTok (2 days earlier)             |
| --------------------------------------------- | ---------------------------------------------------------------------- | ----------------------------------- |
| React Native vs Flutter en 2026               | 183 views, 4 likes, **0 comments**                                     | 670 plays, 40 likes, 0 comments     |
| Amo Flutter… y aun así voy a aprender Swift   | 200 views, 2 likes, **2 comments**                                     | 732 plays, 55 likes, **9 comments** |
| El error de los devs latinos al hablar inglés | **686 views, 20 likes, 5 comments**, 43.3% avg viewed, ranking 4 of 10 | 699 plays, 42 likes, 3 comments     |

**TikTok absa.dev (19–25 jul):** 4K post views (+6.7%), 148 likes (**+70.1%**),
2 comments (−50%), 3 shares (+50%), 28 profile views (−9.7%), **−2 followers**,
$0 rewards.

⚠️ **Discrepancy recorded, not reconciled:** TikTok's weekly card says _2
comments_, but the three videos themselves show 0 + 9 + 3 = 12; and its
assistant says _"views dropped 11 percent"_ while the Métricas clave card says
_+6.7%_. Different windows or different counting inside TikTok's own UI. Where
they conflict, the **per-video numbers** are the ones used below.

> ⚠️ **Tercera inconsistencia de la misma semana, registrada el 2026-08-10.** El
> usuario pegó el texto del asistente de TikTok correspondiente a esta misma
> ventana (19–25 jul): repite los cinco porcentajes de arriba **idénticos**
> (+6.7% vistas, +70.1% likes, +50% shares, −50% comentarios, −9.7% perfil) pero
> reporta **+3 seguidores netos** donde la tarjeta de Métricas clave decía
> **−2**. Ambas lecturas se conservan; no se reconcilian. **La fuente de verdad
> para seguidores es `FollowerHistory.csv`** del export nativo (2026-08-10), que
> es la única serie diaria auditable.
>
> Fecha el texto: ahí el video de GM aparece con **138,031 vistas** contra las
> **139,473** del export del 2026-08-10 — es decir, es anterior, aunque llegó
> después. **Riesgo registrado para futuras sesiones: los resúmenes automáticos
> de TikTok llegan con semanas de retraso y sin fecha visible**, así que pueden
> reabrir decisiones ya tomadas con datos más frescos.

## What the week actually says

1. **The comment drought broke.** Baseline was **1 comment / 60 days** on
   TikTok — the single number that defined the diagnosis. Week 1: **~19 comments
   across the two platforms**, including 9 on one TikTok. That is the
   _Activation_ leak in [[estrategia-contenido-absadev]]'s AARRR table moving for
   the first time. It is also the one metric he can influence directly.
2. **Retention has not moved.** +8 subs on 4.8K views. Expected at one week —
   noted so the comment win doesn't get read as a subs win.
3. **The "inglés / chamba gringa" angle won on YouTube by 3.4x** (686 vs
   183/200) — the differentiator pillar outperforming the "proven anchor"
   comparison video. Early evidence for the monopoly bet, from one week.
4. **On TikTok, reach was flat across all three (670/732/699)** while engagement
   varied a lot. The platforms are measuring different things: YouTube separates
   these videos by **reach**, TikTok only by **engagement**. Judge topics on
   YouTube views + comments everywhere; don't read TikTok plays as a topic
   signal.

## Audience finding — the TikTok audience is not a dev audience (2026-07-28)

TikTok's _"Creadores que tus espectadores también miraron"_: **Kale Anderson**
(3.4M), **Rafa Carbajal** (3M), **apple** (10M), **Klar** (373K fintech) — plus
a co-viewed post on _"cómo pronunciar correctamente la T en inglés"_. **Not one
dev creator on the list.**

Two readings, both worth holding: the audience inherited from 9 years of mixed
content is general-interest/English-learning/fintech, **not** the dev audience
the strategy assumes — which would explain flat reach on pure-tech comparisons
and the pull of the English-at-work angle. Independent support for the
positioning: _dev × inglés_ is the overlap where the existing audience and the
intended one actually meet.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (ventana 2026-07-11 → 2026-08-07)

> Tercer snapshot, y **el primero que no viene de una captura de pantalla**: sale
> directo de la YouTube Analytics API vía `skills/youtube-analytics` en wa-agent.
> Los dos snapshots anteriores **se conservan tal como se escribieron**. La
> ventana cierra el 07-ago (3 días antes de la consulta) porque los datos de las
> últimas ~72 h todavía se revisan.
>
> ⚠️ **No es una medición independiente de la del 28-jul:** las ventanas se
> traslapan. Sirve para ver la dirección, no para confirmar la anterior.

**Canal (@absadev, ventana de 28 días):**

| Métrica                             |                   Valor | vs. periodo anterior         |
| ----------------------------------- | ----------------------: | ---------------------------- |
| Suscriptores totales                |               **7,850** | ↓ desde 7,861 (28-jul)       |
| Altas / bajas                       | **+17 / −16 = +1 neto** | +8 neto el 28-jul            |
| **SPV** (subs netos / 1.000 vistas) |                **0.21** | 1.67 (28-jul), 1.78 (16-jul) |
| Vistas                              |                   4,670 | +39%                         |
| Minutos vistos                      |                   4,615 |                              |
| Duración media                      |          1m 40s (27.3%) |                              |
| Comentarios                         |                   **8** | +33%                         |
| Shares                              |                      10 |                              |
| Videos publicados                   |                  **20** |                              |
| Catálogo total                      |              898 videos |                              |

**Fuentes de tráfico:** Feed de Shorts 46% · Búsqueda YouTube **33.4%** ·
Sugeridos + Browse **8.8%** · Suscripciones 5% · resto <3% c/u.

### Lo que dice esta ventana

1. **La conversión se cayó, y las bajas son la historia.** 17 altas contra 16
   bajas. El SPV de **0.21** ya no cae cerca de las referencias de este canal
   (1.67 / 1.78) sino cerca de la de [[absa-garcia]] (0.11), que es el caso
   catastrófico. El muro de _Retention_ no solo no se movió: el canal ahora
   también pierde a quien ya estaba. Los subs totales bajaron 11 desde el 28-jul.
2. **El ritmo se salió del plan.** 20 videos en 28 días ≈ 5/semana, contra la
   cadencia adoptada el 28-jul (batch de 4 cada 2 días ≈ 3.5/semana, 14 en la
   ventana): **43% por encima**, con presupuesto declarado de 4-6 h/semana. Es
   exactamente el riesgo de sobre-extensión marcado el 22-jul al terminar la
   maestría. La palanca #1 dejó de ser "no publica" y pasó a ser "publica de
   más" — y el modo histórico de fallo es abandonar por agotamiento.
3. **Alcance y conversión van al revés** (comparación a misma edad, 14 días):

   | Video                                             |  Vistas |      SPV | Coment. |
   | ------------------------------------------------- | ------: | -------: | ------: |
   | Amo Flutter… voy a aprender Swift                 |     211 | **9.48** |       1 |
   | Ya estoy haciendo la tesis                        |     182 | **5.49** |       2 |
   | La garantía de Xiaomi tarda mucho                 |     890 |     1.12 |       3 |
   | **El error de los devs latinos al hablar inglés** | **732** | **0.00** |       1 |
   | React Native vs Flutter 2026                      |     191 |     0.00 |       0 |

   Los que convierten son los **personales/journey** (mitad pikacodes); los que
   traen alcance no dejan suscriptor. Ver la corrección registrada en
   [[estrategia-contenido-absadev]] sobre el video de inglés.
   ⚠️ **n = 1-2 por categoría**, por debajo del umbral de ~5 para concluir sobre
   un formato. Señal que contradice la lectura previa, no refutación.

4. **Los comentarios no sostuvieron el repunte.** 8 en 28 días sobre 20 videos =
   **0.4 por video**. La semana 1 había marcado ~19 en 7 días entre ambas
   plataformas. _Activation_ sigue siendo la etapa que se mueve, pero no se
   consolidó.
5. **El contenido fuera de nicho sigue publicándose** — corrección #1 del
   16-jul, aún sin aplicar. Argentina-Inglaterra (289 vistas, 0 SPV) y los dos de
   Xiaomi. El de la garantía fue **el más visto de la ventana** (890) con 1.12
   SPV: trae público que no es el del canal, y ese es justo el costo que la
   corrección anticipaba.
6. **Búsqueda al 33.4% es la mejor noticia del reporte** — es el único tráfico
   que se acumula. Contra un 8.8% de Sugeridos+Browse, que dice que el algoritmo
   prácticamente no está distribuyendo el canal.

**Aún no medible:** impresiones y CTR (la API no las expone; requieren export de
Studio), así que **la pregunta de empaquetado sigue sin responder** — no se puede
decir si los videos de identidad fallan por alcance o por empaquetado. 13 videos
de la ventana todavía no tienen 14 días cumplidos y quedan sin juzgar.

## Stats snapshot TikTok — ⚠️ SHORT-LIVED DATA (export nativo, 2026-08-10)

> Cuarto snapshot y **el primer export nativo de TikTok** (`raw/blackicelabs/absadev-tiktok-2026-08-10/`).
> Los tres anteriores se conservan tal como se escribieron. Hasta hoy todo lo de
> TikTok en esta página venía de capturas de pantalla; esto son los CSV de la
> plataforma.
>
> **Ventanas distintas por archivo** (TikTok no exporta todo al mismo rango):
> Overview 10-jun → 08-ago · Viewers 13-jul → 07-ago (08 y 09-ago vienen
> `undefined`) · FollowerHistory 02 → 08-ago · FollowerActivity 03 → 08-ago
> (el 08 se corta a las 17 h).
>
> ⚠️ **Caveats del export, antes de leer nada:**
>
> 1. **Los CSV no traen año.** Para las series diarias es inequívoco (2026), pero
>    en `Content.csv` la columna _Post time_ dice "April 3", "September 14",
>    "December 6", "March 25" — de años anteriores, sin decir cuál. Los IDs de
>    video lo acotan (el de _GM_ es de 2023), pero **las fechas de los videos
>    antiguos quedan sin año confirmado.**
> 2. **`Content.csv` trae 15 videos, no el catálogo.** Es una selección de TikTok
>    (mezcla top histórico + publicaciones recientes). No sirve para promedios
>    del canal, sí para comparar techos.
> 3. Los conteos de `Content.csv` son **acumulados de por vida**, no de la
>    ventana; los de `Overview.csv` sí son diarios.
> 4. `Overview.csv` trae **comentarios negativos** en junio (−1, −2): son
>    borrados/moderación netos, no un error de lectura.

**Volumen (Overview, 60 días):** 32,349 vistas · 271 vistas de perfil · 914 likes
· 33 comentarios · 78 shares.

| Métrica                     | 10-jun → 09-jul | 10-jul → 08-ago | Δ        |
| --------------------------- | --------------: | --------------: | -------- |
| Vistas/día                  |             397 |         **681** | **+72%** |
| Comentarios                 |  **−6** (netos) |          **39** | ⬆️       |
| Shares por 1.000 vistas     |            5.37 |        **0.69** | **−87%** |
| Vistas de perfil            |              70 |             201 | +187%    |
| Engagement (L+C+S / vistas) |           2.74% |           3.42% | +25%     |

**Seguidores (02 → 08-ago):** 4,524 → **4,535** = **+11 en 7 días** (~1.6/día).

**Audiencia:** 81% hombres / 19% mujeres. Territorios: **MX 51.2%**, PE 8.6%,
CO 6.4%, BO 3.2%, EC 2.5%, GT 2.4%, AR 2.2%, **US 1.5%**, CL 1.4%, VE 1.4%,
otros 19.2%.

**Horario de audiencia activa** (promedio 03 → 07-ago): pico **19:00–22:00 h**
(máx. ~1,390 a las 21 h), meseta 11:00–17:00 (~1,150–1,250), valle 02:00–05:00
(~250–300). Dato accionable y nuevo: **la franja de publicación es la tarde-noche.**

**Espectadores (13-jul → 07-ago):** 14,766 totales · 65.4% nuevos / 34.6%
recurrentes (39.3% recurrentes si se excluye el pico del 03-ago). La proporción
de recurrentes **subió a lo largo de la ventana**: ~16% el 02–03 ago, 43% el
05-ago, **55% el 06-ago**, 50% el 07-ago.

**Videos (`Content.csv`, acumulado de por vida, ordenado por vistas):**

|      Vistas | Likes |  Com. | Sh. |      Eng. | Publicado     | Video                                  |
| ----------: | ----: | ----: | --: | --------: | ------------- | -------------------------------------- |
| **139,473** |   759 |    14 |  45 |     0.59% | 3 abr (≈2023) | ¿Qué significa GM? (cripto/web3)       |
|      10,072 |   244 |     5 |   4 |     2.51% | 14 sep        | ¿El iPad ya sirve para programar?      |
|       7,865 |   228 |     6 |   8 |     3.08% | 12 may        | Café Juan de Chapultepec (vibecodear)  |
|       6,601 |   162 |    13 |  28 |     3.08% | 11 jul        | Cafetería en GDL para home office      |
|       5,904 |   172 |     1 |   1 |     2.95% | 6 dic         | iPad para gestionar un negocio         |
|       2,573 |    57 |     2 |   1 |     2.33% | 25 mar        | MacBook para firmar apps iOS           |
|         970 |    17 |     3 |   0 |     2.06% | 4 abr         | Anuncio serie clean architecture       |
|     **809** |    57 | **9** |   1 | **8.28%** | 23 jul        | Amo Flutter… y aun así aprenderé Swift |
|         774 |    44 |     3 |   0 |     6.07% | 25 jul        | La salsa en las juntas en inglés       |
|         610 |    26 |     4 |   1 |     5.08% | 6 ago         | Me llegó mi sudadera de creador        |
|         565 |    31 |     0 |   0 |     5.49% | 31 jul        | Chamba Gringa #2 — pedir ayuda         |
|         553 |    38 |     2 |   0 |     7.23% | 29 jul        | Chamba Gringa #1 — 3 frases            |
|         447 |    31 |     1 |   3 |     7.83% | 5 ago         | Swift: ¿curso de paga o gratis?        |
|     **348** |    30 |     4 |   0 | **9.77%** | 3 ago         | Chamba Gringa #3 — la daily            |
|         345 |    24 |     3 |   0 |     7.83% | 7 ago         | 9 años haciendo contenido (flagship)   |

### Lo que dice este export

1. **TikTok convierte ~7.6× mejor que YouTube ahora mismo.** +11 seguidores sobre
   6,865 vistas (02–08 ago) = **1.60 seguidores por 1.000 vistas**; excluyendo el
   pico del 03-ago sube a 2.86. El SPV de YouTube en la ventana paralela es
   **0.21**. El muro de _Retention_ documentado arriba **es un muro de YouTube**,
   no del creador: la misma persona, los mismos videos recortados, y una
   plataforma sí retiene. ⚠️ Un follow de TikTok no vale lo mismo que una
   suscripción de YouTube (fricción mucho menor), así que la comparación es de
   dirección, no de equivalencia — pero la diferencia es de un orden de magnitud
   y la estrategia tiene a YouTube como plataforma casa.
2. **En TikTok, _Activation_ sí se consolidó.** 1 comentario en 60 días era la
   línea base del 16-jul. Ahora: **39 comentarios en 30 días** (10-jul → 08-ago),
   sostenidos, no un pico de una semana. Esto **contradice** la lectura del mismo
   día sobre YouTube ("Activation no consolidó", 8 comentarios / 28 días). Las dos
   son ciertas: la etapa se movió y se quedó en TikTok, y no en YouTube.
3. **La serie "Chamba Gringa" es lo que menos alcance tiene en TikTok.** 553 /
   565 / 348 vistas, contra 6,601–10,072 de los videos de café y gadgets. Es
   **confirmación numérica** del hallazgo del 28-jul (audiencia de TikTok ≠
   audiencia dev), que hasta hoy era una hipótesis sacada de una captura de
   creadores co-vistos. El motor de alcance demostrado de esta cuenta es
   **café / home office / gadgets**, no contenido de carrera dev.
4. **La inversión alcance↔engagement se repite aquí.** Los videos nuevos y
   pequeños rinden **5–10% de engagement**; los grandes, 0.59–3%. Es el mismo
   patrón que la API de YouTube encontró entre alcance y SPV, ahora en otra
   plataforma y con otra métrica. Deja de ser una casualidad de n bajo.
5. **Los shares se desplomaron −87% por vista** (5.37 → 0.69 por 1.000). _Referral_
   estaba marcado ✅ sano con 147 shares el 16-jul; los tres videos de Chamba
   Gringa tienen **0, 0 y 0 shares**. Nadie reenvía el contenido nuevo. Es una
   regresión que ninguna lectura anterior había detectado, y en TikTok el share es
   el vector de distribución.
6. **El pico del 03-ago (3,284 vistas, 2,434 espectadores nuevos) no es del video
   de ese día.** Ese día publicó _Chamba Gringa #3_, que lleva **348 vistas de por
   vida**. ⚠️ **Inferencia, no dato del export:** el pico viene de catálogo antiguo
   resurgiendo, no de publicar. TikTok no expone el desglose por video/día en este
   export, así que no se puede confirmar cuál.
7. **Los recurrentes suben** (16% → 55% en la primera semana de agosto). Es la
   señal más limpia de que la cadencia sostenida está construyendo hábito de
   audiencia — justo lo que YouTube no muestra.
8. **La conversión a perfil es el cuello de TikTok:** 271 vistas de perfil sobre
   32,349 vistas = **8.4 por 1.000**. Mejorando (2.3/1.000 → 9.8/1.000 entre las
   dos mitades), pero es el paso donde se pierde el alcance del catálogo viejo.

> **Punto de vista del compresor (regla 2 del CLAUDE.md):** comprimí estos 7 CSV
> con la lente **AARRR** que el resto de estas páginas ya usa, y priorizando lo
> que **contrasta con la lectura de YouTube del mismo día**. Quedó fuera lo
> demográfico fino, la curva horaria completa y el detalle diario. Si al usuario le
> importa otro ángulo (p. ej. qué formato editar mejor, o rentabilidad por hora
> invertida), la data cruda está intacta en `raw/` para releerla.

**Duración de la validez:** las cifras de arriba son **de vida corta** (semanas).
Lo de vida larga en este export son tres cosas: la **franja horaria de audiencia**,
la **composición geográfica/demográfica** y el **hecho de que el motor de alcance
de la cuenta es no-dev** — eso se mueve en meses o años, no en días.

## Qué de estos números es señal de ranking para YouTube (2026-08-14)

Ingerida la doctrina oficial de distribución de Shorts
([[youtube-shorts-distribucion]]). **No agrega datos del canal** — reetiqueta los
que ya están arriba. Dos cosas que cambian cómo leer esta página:

1. **De todo lo medido aquí, sólo un número está en la lista oficial de señales
   de ranking: la duración media (1m 40s = 27.3%)**, junto con los likes. Los
   suscriptores, comentarios y shares — las métricas sobre las que se construyó
   toda la lectura AARRR — **no aparecen en la lista.** El SPV sigue siendo el
   indicador correcto del _objetivo_ (comunidad), pero no es lo que decide el
   alcance. El 27.3% es el candidato de la doctrina para explicar el
   **8.8% de Sugeridos+Browse**.
2. **El 33.4% de Búsqueda es el dato más explotable de esta página.** YouTube
   posiciona la Búsqueda por **coincidencia de metadatos** + clic-y-ver, así que
   los títulos deberían llevar la consulta buscable delante del número de serie.
   Ver el punto 5 en [[estrategia-contenido-absadev]].

⚠️ Y sube la prioridad del **export de Studio**: el _% que eligió verlo_ (CTR) es
señal de ranking confirmada para Shorts, y sigue siendo el único número capaz de
separar "falla por empaquetado" de "falla por distribución".

### Un problema con el 27.3%, detectado el mismo día

La variante de la doctrina para **vídeos largos** ([[shorts-vs-video-largo-doctrina-youtube]])
parte las señales en dos listas — y con eso, **el 27.3% deja de poder asignarse a
ningún formato**. Es una cifra mezclada: 1m 40s de duración media sobre un 27.3%
implica una duración media de vídeo de **~6.1 minutos**, imposible en una ventana
donde los 20 vídeos publicados eran shorts de ≤1:28. Las vistas están repartidas
entre los shorts nuevos y el catálogo largo de los 898.

Es decir, **el único número de esta página que aparece en las listas oficiales de
ranking está contaminado por la mezcla de formatos**. Antes de usarlo para
explicar nada hay que **desglosarlo por tipo de contenido** — la API ya lo
permite, es una consulta más, no un export nuevo.

### Petición de dato nueva y gratis

En largos, YouTube nombra el **grafo de co-visionado** ("vídeos que suelen verse
seguidos") como señal de personalización. La captura del 28-jul de creadores
co-vistos en TikTok (Kale Anderson, apple, Klar — **cero devs**) es esa misma
estructura, medida en la plataforma equivocada. **Studio → Audiencia** expone
"otros vídeos y canales que ve tu público": es el análogo directo en YouTube y
convertiría esa inferencia cruzada en medición propia.

## Instagram: la superficie sin medir que produjo el primer inbound (2026-08-16)

Un seguidor mandó por **DM de Instagram** siete preguntas sobre cómo conseguir
trabajo como dev, sin que el usuario las pidiera. Se convirtieron en el batch #5
completo (ver [[estrategia-contenido-absadev]]), desplazando al batch planificado
que aún no se había grabado.

**Lo que esto destapa sobre el expediente, no sobre el canal:** hasta hoy esta
página tenía snapshot de YouTube por API y export nativo de TikTok, y **no
mencionaba Instagram ni una sola vez**. La estrategia trata Reels como destino de
_repurpose_ ("un esfuerzo, tres plataformas") y nada más. La plataforma sin un
solo dato registrado es la que produjo la primera entrada real de audiencia hacia
el contenido.

No cambia ningún número —no hay números que cambiar— pero **sí cambia qué medir
después**: no existe línea base de Instagram (alcance, seguidores, franja
horaria, ni conversión a perfil), así que los horarios de publicación del batch

# 5 en esa plataforma están puestos por default, no por medición. Petición de dato

pendiente, del mismo tipo que el export de Studio abierto desde el 10-ago.

⚠️ Es **un solo DM**. Basta para nombrar el hueco de medición; no basta para
concluir que Instagram convierte mejor que las otras dos.

## Long-form: a proven format already exists (2026-07-22)

The user has run interview podcasts since 2020 — _Café con Absa_ reached
**Listen Score 29 (top 10% of all podcasts)** before Spotify closed it,
and _Coffee and Code_ applied the same coffee-interview format
specifically to software development. See [[absa-garcia]] for the full
podcast history.

This matters for the open long-form question: **the interview format is
not a skill to acquire, it's a dormant one** — 27+ episodes of evidence.

> **Ampliado 2026-08-10:** la evidencia es mucho más reciente de lo que decía
> esta sección. [[blackicelabs-podcast]] publicó **23 episodios dev entre ago
> 2025 y jun 2026** — Flutter, IA, mercado laboral, side projects. No es un
> formato dormido desde 2023: se detuvo hace 63 días. Y es un **banco de
> guiones ya escritos y ya dichos en voz alta** sobre los mismos pilares de
> este canal, con datos de qué tema funcionó.
> It also doubles as the "one collaboration" growth lever in
> [[estrategia-contenido-absadev]]'s 90-day plan, since every guest brings
> their own audience. Candidate direction for Absadev's long-form, pending
> the CSV data before committing.

## Primer feedback cualitativo de un espectador no-dev (2026-08-19)

Un amigo del padre del usuario — **médico, 60+ años** — ve los shorts y dice
sentirse **perdido**: no sabe de IA. Es el primer testimonio directo de un
espectador registrado en esta página, y **confirma desde fuera** el hallazgo del
export de TikTok del 10-ago (_el motor de alcance de la cuenta es no-dev_), que
hasta ahora era una inferencia sobre agregados.

⚠️ **Es n = 1 y es prueba ruidosa:** se sabe de esta persona porque tiene acceso
directo al creador. Quien no entendió y siguió scrolleando no deja rastro
(ver [[falacia-narrativa-y-pruebas-silenciosas]]). No mide cuánta gente hay
detrás.

**Hueco de medición nuevo — edad.** No hay un solo dato de edad en el expediente:
el export nativo de TikTok trae `FollowerGender.csv` y `FollowerTopTerritories.csv`
pero **ningún archivo de edad**, y el snapshot de la YouTube Analytics API del
10-ago tampoco incluyó demografía. Queda al lado del export de Studio
(impresiones/CTR), abierto desde el 10-ago.

La consecuencia estratégica — test acotado de "nivel de entrada" (Serie 9), no
pivote, con condición de refutación — está en [[estrategia-contenido-absadev]],
batch #7.

## Segundo feedback cualitativo, esta vez de un par (2026-08-20)

[[daniel]] —colega dev, no espectador del canal— le dice que **hable de lo que
le pasa en vez de hablar sobre aprender**. Converge con la tabla de SPV de la
ventana del 10-ago (confesión 9.48 / tesis 5.49 contra 0.00 en los tips) **sin
haber visto esos números**, y con la promesa de Swift documentada arriba, que es
el caso donde "hablar de aprender" convirtió altísimo _y_ quedó a deber.

⚠️ Es n = 1 y es opinión de un par, no de la audiencia — el eje que la medición
sí respalda es _contar vs. enseñar_ y _hecho vivido vs. promesa futura_, no
"aprender" como tema. La regla de guion que sale de esto, y su choque con el
espectador de 60+ del 19-ago, están en [[estrategia-contenido-absadev]].

## 2026-08-25 — llegan las metas numéricas del canal, y una va en contra

De [[objetivos-vida-2026-2027]] (dictado por el usuario, 2026-08-25):

| Meta                  | Hito intermedio              | Último dato    | Ritmo medido               | Lectura            |
| --------------------- | ---------------------------- | -------------- | -------------------------- | ------------------ |
| 10K subs YouTube      | **8K** (_"faltan como 140"_) | 7,850 (10-ago) | **−11 en 28 días**         | 🔴 signo contrario |
| 10K seguidores TikTok | **5K** (_"faltan como 430"_) | 4,535 (08-ago) | **+11 en 7 días**          | 🟡 ≈ may-2027      |
| Ingreso de YouTube    | **200 MXN/mes** → 1,000      | —              | monetización sin confirmar | ❓                 |

**Su percepción de dónde está es correcta** —"como 140" y "como 430" cuadran
con los snapshots de agosto—, pero la lista no registra que **una de las dos
series va hacia atrás**. La meta de 8K pide +140 netos sobre un canal que
perdió 11 suscriptores en 28 días; a la conversión medida (SPV 0.21 por 1.000
vistas) serían del orden de **660,000 vistas** aun si las bajas se detuvieran.

Es, desde las metas, la misma conclusión que
[[estrategia-contenido-absadev]] sacó desde el embudo: **el muro está en
YouTube y la tracción está en TikTok.**

⚠️ **Hueco nuevo:** la meta de ingreso (200 → 1,000 MXN/mes) presupone estar
dentro del YPP, y **en todo el expediente no hay un solo dato de monetización**
— ni si el canal está monetizado, ni RPM, ni horas de visualización. Los 1,000
MXN (~50 USD) al RPM típico de audiencia mexicana implicarían **decenas de
miles de vistas mensuales sostenidas**, pero eso es _derivación mía sobre un
RPM supuesto_, no un dato: se marca como tal y no se planifica sobre ello.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (ventana 2026-07-27 → 2026-08-23, `yt_report.py`)

> Quinto snapshot, primer corrido del reporte ya cableado ([[estrategia-contenido-absadev]]
> §"Alcance real de `yt_report.py`"). Ventana de 28 días cerrada 3 días antes de correrlo
> (2026-08-26), comparada contra 2026-06-29 → 2026-07-26. Los snapshots anteriores se
> conservan tal como se escribieron.

**Canal (28 días):**

| Métrica              |                   Valor | vs. periodo anterior                                                     |
| -------------------- | ----------------------: | ------------------------------------------------------------------------ |
| Suscriptores totales |               **7,850** | —                                                                        |
| Altas / bajas        | **+17 / −21 = −4 neto** | +1 neto (ventana 07-08→10-08)                                            |
| **SPV**              |               **−1.11** | 0.21 (10-ago), 1.67 (28-jul), 1.78 (16-jul)                              |
| Vistas               |               **3,589** | **−26%**                                                                 |
| Comentarios          |                   **5** | **−62%**                                                                 |
| Shares               |                      13 |                                                                          |
| Likes                |                      54 |                                                                          |
| Videos publicados    |                  **20** | ~5/semana, sigue 43% sobre la cadencia de ~3.5/semana adoptada el 28-jul |
| Minutos vistos       |                   4.395 | duración media 1m49s (26.2%)                                             |

**Fuentes de tráfico:** Búsqueda 42.2% (1.512) · Feed de Shorts 29% (1.033) ·
Suscripciones 9% (328) · Página del canal 4% (142) · Relacionados 4% (135) ·
**Sugeridos 0.0%** · Browse 4.0% (+89%, pero sobre una base casi nula).

**Comparación a 14 días (edad emparejada):** los 5 videos evaluables tienen
**0.00 SPV** salvo uno con 1 comentario; el resto, 0 comentarios. 20 videos
más siguen sin ventana completa.

**Empaquetado (impresiones/CTR):** sigue sin dato — no se ha hecho el export
de Studio pedido desde el 10-ago.

### Lo que dice esta ventana

1. **Primera vez con neto de suscriptores negativo.** No es sólo que Retention
   no se mueva: por primera vez en las cinco mediciones el canal pierde más de
   los que gana (17 altas, 21 bajas). El SPV de **−1.11** ya no está ni cerca
   de las referencias del propio canal (§6 de la skill) — está por debajo
   incluso del caso catastrófico de [[absa-garcia]] (0.11).
2. **Activation también retrocedió.** 5 comentarios en 28 días (−62% vs. la
   ventana anterior de 8), sobre 20 videos publicados = 0.25 por video. El
   único mecanismo que había mostrado vida (19 en la semana 1, 39/30d en
   TikTok) se secó también en la ventana más reciente medida en YouTube. La
   Serie 4 ("Respondiendo comentarios") se queda sin material que minar.
3. **Las vistas cayeron por debajo del bache ya documentado.** 3.926 (16-jul)
   → 4.670 (07-ago) → **3.589** ahora, todas contra una norma histórica de
   14.9K–24K/28d. No es una recuperación en curso, es una caída dentro de la
   caída.
4. **Distribución algorítmica en cero.** Sugeridos 0.0% — el dato más duro del
   reporte. Búsqueda sigue siendo el único tráfico sano (42.2%, acumulativo),
   pero el canal depende casi enteramente de gente que ya lo busca por nombre,
   no de que YouTube lo empuje a nadie nuevo.
5. **El ritmo sigue sin bajar.** 20 videos/28d ≈ 5/semana es la misma cifra de
   sobre-extensión marcada el 10-ago (43% sobre el acordado), sin corregir en
   dos ventanas seguidas. Coincide en el tiempo con el peor resultado medido
   hasta ahora — no es prueba de causalidad, pero es la hipótesis que la
   página viene señalando desde hace dos snapshots.

## Alcance real de `yt_report.py` (2026-08-26)

`skills/youtube-analytics/scripts/yt_report.py` en wa-agent ya cubre los
rangos 2–7 de la jerarquía de señales de [§5 de SKILL.md]: vistas, minutos
vistos, duración media absoluta y %, subs ganados/perdidos, comentarios,
likes, shares, todo por video; fuentes de tráfico con Sugeridos/Browse/Búsqueda
separados; curva de retención con el corte a 30s (empaquetado vs. contenido);
suscritos vs. no suscritos; y la comparación age-matched a 14 días que evita
el sesgo de "el video viejo gana por existir". Se corre con
`skills/youtube-analytics/.venv/bin/python scripts/yt_report.py`.

> Nota de implementación: las funciones (`retention_curve`, `retention_split`,
> `new_vs_returning`) ya existían en `yt_analytics.py`, pero no estaban
> conectadas al reporte — se cablearon el 2026-08-26. Fuente: revisión directa
> del código de wa-agent, no un export ni una captura.

## [2026-09-01] Primer dato de la línea "opinión contra corriente" — y lo gana la pieza que el filtro había rechazado

**Publicados dos shorts en TikTok el 2026-09-01**, los dos del registro que el
usuario eligió el 20-ago (_opinión/criterio_, no confesión). Resultado del día:
**+5 seguidores**, repartidos **4 / 1**.

| Short                                                                                               | Ángulo                         | Seguidores ganados |
| --------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------ |
| _"Tu inglés está bien. Tu pregunta no."_ — la pregunta que pide una firma vs. la que pide averiguar | idioma / dinámica de trabajo   | **4**              |
| _"OpenClaw 2: lo que prendieron y lo que dejaron apagado"_ — los defaults del release               | herramienta / criterio técnico | **1**              |

⚠️ **Lo que este dato NO es.** No hay vistas, así que **no hay tasa** y no es
comparable contra la referencia de **1.60 seguidores por 1.000 vistas** del
export del 10-ago. Es un día, sin denominador y sin comparación age-matched.
Registrado como **señal, no como medida**.

### El hallazgo incómodo: ganó la pieza que el propio filtro había descartado

El short de 4 seguidores es **la variante de una propuesta que está en la lista
de rechazo del 2026-08-20**: _"Me tocó una junta en inglés en la que no entendí
ni la mitad"_, tumbada con el motivo _idioma y ambiente, no código; la chamba
gringa sirve en code review y PRs, no en la junta_. Se grabó igual, en la
versión que nombra la herramienta (la licencia) para hacerla pasar por el filtro.
El que sí era íntegramente técnico —el de OpenClaw, con artefacto de
documentación en pantalla— sacó **la cuarta parte**.

**Lectura coherente con lo ya registrado, no una sorpresa:** el export del
10-ago dejó **confirmado que el motor de alcance de TikTok es audiencia no-dev**
(§ del 10-ago). Una pieza sobre cómo preguntar en el trabajo le habla a esa
audiencia; una sobre los defaults de un agente open source no. El filtro del
20-ago se escribió pensando en **la identidad del canal**, y este dato mide
**alcance en una plataforma cuya audiencia ya sabíamos que no es la del canal**.
Son dos cosas distintas y no se contradicen.

⚠️ **La tensión confesión vs. opinión sigue sin resolverse.** Los dos shorts
eran de opinión, así que este par **no separa registro**; lo que separa aquí es
**el tema** (trabajo/idioma vs. herramienta técnica). La condición de refutación
escrita en [[estrategia-contenido-absadev]] —opinión por debajo de la línea base
mientras confesión la supera— sigue abierta y necesita el denominador.

**Qué falta para convertir esto en medida:** vistas de cada video (TikTok las da
por video, junto con seguidores ganados), y si se publicaron también en Shorts,
el cruce de embudo.

**Vida de este dato:** **corta** como cifra (5 seguidores de un día), **larga**
como pregunta: _¿el filtro "esto es de dev" optimiza identidad a costa de
alcance, y en qué plataforma se paga ese costo?_

## Stats snapshot — ⚠️ SHORT-LIVED DATA (ventana 2026-08-03 → 2026-08-30, `yt_report.py`)

> Sexto snapshot, corrido el 2026-09-02 a pedido del usuario (preguntaba si podía
> comparar tecnologías/IAs en podcast). Ventana de 28 días cerrada 3 días antes de
> correrlo, comparada contra 2026-07-06 → 2026-08-02. Snapshots anteriores se
> conservan tal como se escribieron.

**Canal (28 días):** 7.860 subs · altas/bajas **+21/−23 = −2 neto** (mejora vs.
−4 neto del 26-ago, pero sigue negativo) · **SPV −0.42** (vs. −1.11 el 26-ago,
0.21 el 10-ago, 1.67/1.78 en jul — sigue por debajo de las tres referencias del
canal) · vistas **4.716** (−9%, sigue bajo la norma de 14.9K–24K) · comentarios
**9** (−10%) · shares 11 · likes 44 · **20 videos publicados** en 28 días
(~5/semana, sigue sobre la cadencia acordada de ~3.5/semana).

**Tráfico:** Búsqueda **35.8%** (único que se acumula) · Sugeridos **0.0%** ·
Browse 2.5% · Sugeridos+Browse combinado 12.0% (+63%, pero sobre base casi nula).

**Lectura corta:** Retention sigue roto (tercera ventana seguida en negativo o
casi) pero **el SPV mejoró** frente al 26-ago (−1.11 → −0.42) y Activation se
mantiene con vida (9 comentarios). No hay corrección de rumbo todavía, hay una
desaceleración de la caída.

### El video que responde la pregunta del usuario, aún sin ventana

El batch del 18-ago incluyó **"Python vs Node.js: cuál aprender primero en
2026"** — una comparación de tecnologías, el mismo formato que en el podcast
dio el peor resultado del catálogo cuando era sobre IAs (_Copilot vs Gemini_,
6 oyentes) y uno de los mejores cuando era evergreen/sin-jerga de noticia
(_Node vs Python_, 22 oyentes). Publicado 18-ago, cumple sus 14 días el
2026-09-01 — **un día después de que esta ventana cerrara (30-ago)**. Es el
primer dato directo, en YouTube, sobre si "comparar tecnologías" convierte
para este canal fuera del podcast. Queda pendiente para el próximo corrido.

## [2026-09-09] Resumen automático de TikTok — primer resultado real de batch #5 y del batch del 18-ago

**Fuente: el "asistente" de TikTok** (texto generado, pegado por el usuario) —
el mismo tipo de resumen que el 10-ago llegó "con semanas de retraso y sin
fecha visible" y mezcló porcentajes de ventanas distintas. Sin ventana ni
fecha de corte declaradas aquí tampoco; se lee con la misma cautela.

**Cifras de canal (solo porcentajes, sin denominador):** vistas **+139.9%**,
tasa de likes **+53%**, tasa de comentarios **−54.5%**, seguidores netos
nuevos **+2407%** (sin cifra absoluta — un porcentaje enorme sobre una base
que puede ser pequeña, ver el histórico de +11/7d del 10-ago), **30 videos
publicados frente a 14** en el periodo anterior (el ritmo se duplicó, no se
sabe sobre cuántas semanas).

**Tres videos con cifras reales, y dos cierran preguntas abiertas:**

| Video                                                  |  Vistas | Likes | Com. | Sh. | Identifica                                                                                                                                |
| ------------------------------------------------------ | ------: | ----: | ---: | --: | ----------------------------------------------------------------------------------------------------------------------------------------- |
| "¿Qué significa GM? Good morning!"                     | 141,430 |   767 |   14 |  46 | el mismo video cripto de 2023 — 139,473 vistas de por vida en el export del 10-ago; +1,957 desde entonces, catálogo viejo sigue rindiendo |
| "Última de las 7 👋 ¿Qué habilidades están pidiendo…?" |  18,267 | 1,171 |   12 |  17 | **cierra el batch #5** (7 shorts nacidos del DM de Instagram, ver arriba) — ep. 7, publicado 01-sep                                       |
| "Acepté el trabajo que no quería…"                     |  10,315 |   602 |   24 |  13 | **es "El trabajo que no quería"**, Serie 5, del batch grabado 18-ago (ver [[estrategia-contenido-absadev]])                               |

**Lo que esto cierra:** hasta hoy ninguno de los dos batches (el del DM de
Instagram, el del 18-ago) tenía un solo número de resultado en esta página.
Los dos entregan ahora su primer dato real, y los dos **confirman el patrón
identidad/journey por encima de utilidad/comparación**: "Última de las 7" es
la de mayor tasa de likes de las tres (6.4%, contra 0.54% del GM), y "Acepté
el trabajo que no quería" tiene la mejor tasa de comentarios (0.23%) — la
pieza más vulnerable del lote es también la que más conversación genera, otra
vez.

⚠️ **Lo que no se puede leer de aquí:** la caída de −54.5% en tasa de
comentarios es de canal completo, no por video, así que no dice si viene del
batch #5 (12 comentarios sobre 18,267 vistas = 0.066%, bajo comparado con el
39/30d del 10-ago) o de otro contenido no listado aquí. Sin fecha de la
ventana tampoco se puede cruzar contra los snapshots de YouTube ni el
resultado del 08-sep. Y la recomendación final del propio texto — "mira a
creadores como Aarón Yera, tu amiga, homosapiens" — es filler genérico de la
plantilla del asistente, no una lectura del canal; no se adopta como
referencia.

> ⚠️ **Corrección, 2026-10-07 — esta lectura puede estar contaminada por promoción pagada.**
> El 2026-10-07 el usuario dijo que **pagó promoción con objetivo "seguidores" en 2
> TikToks** porque sentía que no crecía; no dijo cuáles ni cuándo. El export de 60 días
> (`raw/blackicelabs/absadev-tiktok-2026-10-07/`) muestra los dos picos del periodo justo
> después de publicarse los dos videos de esta tabla: **3–4 sep, 22,259 vistas** (tras
> "¿Qué habilidades…?", 2-sep) y **7–9 sep, 17,905 vistas** (tras "Acepté el trabajo que
> no quería", 6-sep). Entre los dos son el 43% de las vistas de los 60 días. **Si esos son
> los dos promocionados**, la conclusión de arriba —_identidad/journey por encima de
> utilidad_— se sacó en parte de alcance comprado, que TikTok segmenta él mismo, y deja de
> ser evidencia limpia del registro. No se borra: lo de arriba es lo que se creía el
> 2026-09-09 con lo que se sabía entonces. **Pendiente: que el usuario confirme cuáles
> fueron.** Si no son estos dos, esta nota se retira.
>
> ✅ **Confirmado el mismo día** (`raw/blackicelabs/absadev-tiktok-videos-promocionados-2026-10-07.md`):
> los dos promocionados son **exactamente estos dos**. Por eso:
>
> - **Las dos cifras estrella de esta tabla traen alcance pagado:** la tasa de likes de 6.4% y
>   los 24 comentarios. Ya no son evidencia limpia de que el registro de identidad funcione.
> - **La hipótesis identidad > utilidad no muere, pero pierde sus dos datos más fuertes.**
>   Le quedan evidencias orgánicas más chicas: "mi trabajo ideal" (1,500+ vistas orgánicas,
>   ~12 seguidores, 08-sep) y Swift/tesis en YouTube (9.48 / 5.49 SPV). Todas con n chico.
> - La lectura del 2026-09-09 se conserva arriba tal como se escribió.

## [2026-09-08] Dos TikToks nuevos superan la referencia de conversión — OpenSpec y "mi trabajo ideal"

Reportado en conversación, **sin export de plataforma**: cifras aproximadas
("más de", "como"), no exactas.

| Video                                                   |                      Vistas | Seguidores nuevos | Tasa (por 1.000 vistas) | Nota                                           |
| ------------------------------------------------------- | --------------------------: | ----------------: | ----------------------: | ---------------------------------------------- |
| OpenSpec en FitExe (grabado 2026-09-04, ver [[fitexe]]) |            **más de 2,000** |      **más de 8** |                **≥4.0** | "generó muchos comentarios"                    |
| "Mi trabajo ideal"                                      | **más de 1,500** (orgánico) |           **≈12** |                **≈8.0** | "ayudó mucho ese tráfico" — sin precisar a qué |

Ambos superan la referencia de conversión del export nativo del 10-ago
(**1.60 seguidores por 1.000 vistas**, 2.86 excluyendo el pico del 03-ago) —
el mejor dato de conversión en TikTok registrado en esta página hasta ahora,
aunque son dos videos sueltos, no una ventana medida.

⚠️ **Qué NO es este dato.** No hay export, así que no hay fecha exacta de
publicación, ventana de medición, ni denominador auditable — a diferencia de
los snapshots de arriba, que vienen de CSV o de la API. Se registra como
**señal fuerte, no como medida**, igual que el par de shorts del 2026-09-01.
Tampoco hay video de _"mi trabajo ideal"_ documentado en ningún batch anterior
de esta página ni de [[estrategia-contenido-absadev]]: es contenido nuevo del
que aún no existe guion ni fecha de grabación registrados en el wiki.

**Lectura, con la cautela de arriba:** los dos ganadores son, otra vez,
identidad/journey (FitExe como historia de "ya nos paga un cliente", y un
tema de carrera/vocación) y no comparación técnica pura — coherente con el
patrón repetido desde el 10-ago (alcance↔engagement invertido, mitad
pikacodes por delante). Ver la lectura conjunta en
[[estrategia-contenido-absadev]].

## Stats snapshot — ⚠️ SHORT-LIVED DATA (ventana 2026-08-10 → 2026-09-06, `yt_report.py`)

> Séptimo snapshot, corrido el 2026-09-09 a pedido del usuario para verificar los cinco puntos que
> esta página ya sostenía sobre cómo revertir la tendencia. Ventana de 28 días cerrada 3 días antes
> de correrlo, comparada contra 2026-07-13 → 2026-08-09. Snapshots anteriores se conservan tal como
> se escribieron. **No hay export de Studio en `raw/`** — se buscó antes de correr el reporte y no
> existe; el hueco de impresiones/CTR sigue sin poder cerrarse, la API de Analytics no las expone.

**Canal (28 días):** 7.860 subs · altas/bajas **+28/−20 = +8 neto** (vs. −2 neto el 02-sep, −4 el
26-ago) · **SPV 1.38** (vs. −0.42 el 02-sep, −1.11 el 26-ago — la referencia más cercana vuelve a ser
Absadev 2026-07-28, 1.67, no el caso catastrófico de [[absa-garcia]]) · vistas **5.815** (+27%, sigue
bajo la norma de 14.9K–24K) · comentarios **12** (+50%) · shares 11 · likes 59 · **13 videos
publicados** en 28 días.

**Tráfico:** Búsqueda **35.0%** (único que se acumula) · Feed de Shorts 38% · Sugeridos **0.0%**
(sin cambio) · Browse 1.7% (−50%) · Sugeridos+Browse combinado 16.5% (+81%, sobre base casi nula).

**Nuevos vs. recurrentes:** 82% no suscritos / 18% suscritos.

**Comparación a 14 días:** ningún video de la ventana tiene todavía el ciclo completo — los 25
evaluables (incluye el batch del 04-sep: RSVP de la boda, Open Spec, clean architecture, etc.) se
juzgan a partir del 23–25 de septiembre. No hay SPV por video de esta ventana.

**Empaquetado (impresiones/CTR):** hueco cerrado. Primer export acumulado de por vida
(`raw/blackicelabs/absadev-youtube-studio-2026-09-09/`, CTR canal 3.83%/349.362 impresiones),
**superado el mismo día por el export exacto de la ventana** de 12-ago a 08-sep
(`raw/blackicelabs/absadev-youtube-studio-2026-09-09-28d/`): **CTR de canal 3.86% sobre 26.765
impresiones** — casi idéntico al acumulado, el canal no tiene una anomalía de empaquetado
sistémica. Sólo **3 videos superan las 1.000 impresiones** en la ventana (umbral de ruido de la
skill), y **dos son catálogo viejo resurgiendo por Búsqueda**, no contenido nuevo: _"Flutter vs
React Native 2026"_ (publicado feb-2026) — 3.100 impresiones, **6.58% CTR** — y _"Flutter vs React
Native 2025"_ (sep-2025) — 1.549 impresiones, **2.32% CTR**. El único video del batch de
ago-sep con volumen suficiente para medir es _"Cuánto cobrar por tu side project"_ — 2.582
impresiones, **2.09% CTR**, por debajo del promedio del canal. Todo lo demás del batch reciente
se queda bajo el umbral de ruido (<1.000 impresiones): no es que empaqueten mal, es que casi no
se les muestran miniaturas.

### Lo que dice esta ventana

1. **El ritmo bajó, y por primera vez queda por debajo del acuerdo, no por encima.** 13 videos/28d ≈
   **3.25/semana**, contra el 3.5/semana pactado el 28-jul y muy por debajo del ~5/semana sostenido
   en las tres ventanas anteriores (26-ago, 02-sep, y la de fondo del 10-ago). Es la primera vez que
   la corrección #1 —marcada sin aplicar en cinco snapshots seguidos— aparece revertida en los datos.
   ⚠️ Una ventana no confirma que el cambio sea deliberado ni que se sostenga; se registra como
   dirección, no como corrección cerrada.
2. **El SPV se recuperó de un salto: −1.11 → −0.42 → 1.38.** Es la primera vez desde el 26-ago que la
   cifra vuelve a estar cerca de las referencias sanas del propio canal en vez de por debajo del caso
   catastrófico de [[absa-garcia]]. Coincide en el tiempo con la baja de ritmo del punto 1 — no es
   prueba de causalidad (mismo aviso que el 26-ago), pero es la segunda vez que ambas cosas se mueven
   juntas.
3. **Activation sigue con vida:** 12 comentarios (+50% vs. la ventana anterior), tercera lectura
   consecutiva sin volver a caer a los mínimos del 26-ago (5).
4. **Sugeridos sigue exactamente en 0.0%.** Ninguna de las mejoras de arriba movió la distribución
   algorítmica. Búsqueda (35.0%) sigue siendo el único tráfico que se acumula — sin cambio de fondo
   respecto a los seis snapshots anteriores.
5. **El hueco de impresiones/CTR se cierra, con el export exacto de la ventana.** CTR de canal
   3.86%/26.765 impresiones, en línea con el 3.83% de por vida — no hay una anomalía de
   empaquetado a nivel canal. Pero de los 3 videos con volumen suficiente para medir, 2 son
   catálogo viejo resurgiendo por Búsqueda (6.58% y 2.32% CTR) y el único del batch nuevo
   convierte por debajo del promedio (2.09%). El resto del batch reciente casi no recibe
   impresiones — la lectura que emerge es **distribución antes que empaquetado**: el contenido
   nuevo no se le muestra lo suficiente a nadie como para que el CTR sea el cuello de botella.
6. **Los batches más recientes (04-sep) todavía no tienen ventana de 14 días.** Esta corrida no puede
   confirmar ni refutar el patrón identidad>comparación con datos nuevos de YouTube; la evidencia de
   ese patrón en esta fecha sigue siendo la de TikTok (§ 2026-09-08).

**Vida de este dato:** corta, como todos los snapshots de esta página. Lo que podría ser señal de
vida más larga —si el ritmo bajo y el SPV alto se sostienen en la próxima ventana— todavía no está
confirmado con una segunda medición.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-10-07: YouTube 07-sep → 04-oct + TikTok 60 días)

> Fuentes: `raw/blackicelabs/absadev-youtube-api-2026-10-07.md` y
> `raw/blackicelabs/absadev-tiktok-2026-10-07/`. La pregunta del usuario era si los clips de
> podcast mueven la meta de 10K. Los snapshots anteriores se dejan como se escribieron.

### YouTube (28d, 07-sep → 04-oct, contra 10-ago → 06-sep)

- **Racha:** **33 videos públicos en 28 días (~8.3/semana)**, según `yt_report.py` ya
  corregido (`raw/blackicelabs/absadev-yt-report-2026-10-07.txt`). Es **2.4 veces el techo de
  3.5/semana** de la condición de refutación del 19-ago, en YouTube y durante toda la ventana,
  no solo en el lote del 024. Hay 11 programados del 12-oct al 1-nov: 4 de OpenSpec/IA y los
  7 clips del 026 (**20-oct → 1-nov**).
  - ⚠️ El reporte decía antes "22 publicados" porque contaba los privados programados y
    cortaba en 25 uploads. Ese número estaba mal en las dos direcciones.
- **Vistas 17,621 (×3 sobre 5,797)**, vuelve a la norma de 14.9–24K. Subs **+34 / −12 = +22
  netos** (antes +8). **SPV 1.25** (antes 1.38): el volumen se triplicó y la conversión no se movió.
- **Meta:** 7,880 subs → faltan 2,120 → a +22 por 28 días son **~7.4 años**. Sigue haciendo falta un
  cambio de escalón; con optimizar no alcanza.
- **Comentarios:** 10 en 28 días (antes 12). Activation sigue igual.
- **Clips del 024: 6 asentados, 3,166 vistas, 0 suscriptores, 1 comentario.** Más del 90% de
  sus vistas vienen del feed de Shorts: YouTube los distribuyó y nadie se suscribió. Detalle
  en [[episodio-024-carrera-de-la-rata]].
- **De dónde vinieron los subs:** ~17 de 34 de videos largos, buena parte catálogo viejo de
  Flutter ("Flutter vs React Native" +5 con 684 vistas). Los episodios del podcast en largo
  sí convierten: el 024 +3/−1 con 716 vistas, el 026 +2 con 380. Los shorts nuevos que no
  son clips andan en ~1 sub por cada 1,000 vistas.
- **No disponible:** impresiones/CTR (sin export de Studio), curva de retención, mezcla de
  tráfico a nivel canal. No hay forma de ver si un short manda gente al episodio largo.

### TikTok (60 días, 07-ago → 05-oct)

| Tramo                         | Vistas/día | Visitas al perfil/día |  Comentarios |
| ----------------------------- | ---------: | --------------------: | -----------: |
| 07–20 ago                     |        508 |                   6.3 |    15 / 14 d |
| 03–09 sep (picos)             |      5,993 |                  32.0 |     62 / 7 d |
| 10–23 sep                     |      1,809 |                  13.4 |    28 / 14 d |
| 24 sep–05 oct (clips del 024) |        885 |                   6.9 | **5 / 12 d** |

- 60 días: **98,155 vistas**, 648 visitas al perfil, 123 comentarios. El export del 10-ago
  daba 32.3K en 60 días (×3), **pero hay promoción pagada mezclada** (ver la corrección en la
  sección del 2026-09-09) y no se puede separar.
- ⚠️ **El export no trae seguidores.** La meta de TikTok no se puede medir con él. El último
  dato sigue siendo 4,535 (08-ago).
- **Clips del 024 en TikTok:** solo aparece "Me cambié de trabajo, subí de sueldo…" (24-sep):
  1,654 vistas, 0 comentarios, 7 shares. Los otros 6 no salen en el `Content.csv`, que solo
  lista 15 videos.
- "GM" (cripto, 2023) sigue en 143,650 (+2,220 desde el 9-sep). El catálogo viejo sigue rindiendo.

### Mismo día: la promoción, los seguidores de TikTok y la primera línea base de Instagram

**TikTok: casi todo el crecimiento de los últimos 60 días fue pagado.**

- 5,197 seguidores al 07-oct contra 4,535 al 08-ago: **+662 en ~60 días**.
- El usuario dice que la promoción trajo **"como 600"** por **"como 1,200 MXN"**, unos 2 MXN por
  seguidor. Así que el crecimiento orgánico fue de **~60 en 60 días**, ~1 al día. Es menos que el
  ritmo del 10-ago (+11 en 7 días ≈ 94 en 60). Las cifras son aproximadas y el orgánico
  puede variar unas decenas, pero el orden de magnitud no cambia.
- **El hito de 5K (objetivo 8) se cruzó gracias a la promoción.** Sin ella, el canal estaría
  en ~4,600.
- Esto explica una anomalía que quedó abierta el 9-sep: el _"seguidores netos +2407%"_ del
  resumen automático de TikTok coincide con la ventana de la promoción.
- Los 2 videos promocionados, **confirmados el mismo día**: "¿Qué habilidades…?" y "Acepté el
  trabajo que no quería", que coinciden con los picos del 3–9 sep (ver la corrección en la
  sección del 2026-09-09).
- **Lo que la promoción no movió:** los comentarios. TikTok bajó a 5 en 12 días durante
  24-sep → 05-oct, con ~600 seguidores más que en agosto. Seguidores comprados no son
  comunidad, que es el objetivo declarado.
- ⚠️ **Dato de vida corta, aritmética mía:** al precio observado, los 4,803 que faltan para
  10K costarían del orden de **9,600 MXN** en promoción. Al ritmo orgánico de ~30 por mes,
  serían más de 13 años. Esta cuenta no es una recomendación: un contador comprado no cumple
  la meta de comunidad, y deja la medición de TikTok igual de contaminada que el 9-sep.

**Instagram: primera línea base** (`raw/blackicelabs/absadev-instagram-insights-2026-10-07.md`)

- **1,936 seguidores.** Es la superficie más chica de las tres, y hasta hoy no tenía ningún dato.
- 81,528 vistas: 68.9% de no-seguidores, 62,075 desde Instagram y 19,453 desde Facebook por el
  cross-post. 25,549 cuentas alcanzadas. El 84.7% de las vistas son Reels.
- 2,354 interacciones de 1,232 cuentas; 638 visitas al perfil y 40 taps al link.
- El mejor contenido es del **8-sep** (9.3K vistas y 273 interacciones; otro del mismo día
  con 106). Es la semana de los picos de TikTok, pero no se sabe si es el mismo video.
- Audiencia activa de 6 a.m. a 6 p.m. de forma pareja; se cae de noche.
- ⚠️ **No disponible:** la ventana (no aparece en lo pegado), el crecimiento de seguidores
  y las cifras por video. Todavía no se puede medir conversión en Instagram.

### Lo que dice esta ventana

- **Hecho:** en YouTube, 0 subs en 3,166 vistas de clips de podcast, mientras los episodios
  largos convierten ~3–5 por cada 1,000 vistas.
- **Inferencia:** el clip de podcast suelto no sirve como motor de suscriptores en YouTube.
  Con n=6 y un solo estilo de corte (confesión del 024), esto aplica a "clips así" y no
  es una ley.
- **La cadencia es la variable más grande de la ventana:** a ~8.3 videos/semana, el
  techo de 3.5 se rebasó todo el mes, y vistas ×3 con SPV plano es justo lo que esa
  condición dice que hay que vigilar: _"el plan está fallando aunque los números suban"_.
- **Ruido descartado:** la saturación de cadencia (~3.8/semana) del 024 puede explicar la
  caída de TikTok en esa ventana, pero no el 0 de YouTube, donde los shorts sueltos de la
  misma ventana sí convirtieron algo.
- **Pendiente para cerrar la lectura:** ~~monto y seguidores de la promoción, seguidores de
  TikTok, Instagram~~ (llegaron el mismo día, ver arriba). Siguen faltando: ~~cuáles 2 TikToks~~ (confirmados), las cifras por video de los otros 6 clips del 024 en TikTok, y
  la ventana y el crecimiento de seguidores de Instagram.

## [2026-10-15] Ask Studio: la IA de YouTube lee el canal y el short de /compact

> Fuente: `raw/blackicelabs/youtube-ask-studio-feedback-2026-10-15.md`. **Confianza baja como análisis**
> porque lo generó la IA de la plataforma, sin ventana, sin SPV y sin export. Las cifras sueltas sí son de
> primera parte. Los snapshots anteriores quedan como se escribieron.

**Cifras (⚠️ vida corta):**

- **7,885 subs** contra 7,880 el 07-oct: **+5 en ~8 días**. Faltan **2,115** para 10K. A ese ritmo
  (≈ +17.5 cada 28 días) serían ~8.7 años. Es una semana suelta, así que es **ruido** como tendencia; la
  conclusión del 07-oct no cambia: hace falta un cambio de escalón.
- **889,000+ vistas acumuladas**: es el primer total de vida del canal que entra al wiki. Al ser
  acumulado y rezagado, no dice nada de las últimas 4 semanas.
- **Short de /compact (clip #7 del 028): ~54 vistas, 65 s.** El diagnóstico detallado está en
  [[episodio-028-patrones-agenticos]].

**Señales del §5 de la skill que esta fuente no trae:** no hay racha, comentarios por video, SPV, mezcla
de tráfico, AVD, curva de retención ni CTR. Todo eso queda **no disponible** para hoy. Que falte el CTR
no significa que el empaque esté bien.

**Qué confirma lo ya registrado:**

- **Flutter vs React Native sigue siendo el ancla.** Ask Studio dice que los videos más vistos de la
  historia del canal son de Flutter y que _"Flutter vs React Native 2026: La Verdad sobre Rendimiento y
  Salarios"_ juntó decenas de comentarios. Coincide con el +5 subs en 684 vistas del 07-oct y con el
  pilar de Comparaciones del 16-jul.
- **El registro de identidad ("la realidad del programador") es el que atrae suscriptores.** Ask Studio
  menciona [[episodio-024-carrera-de-la-rata]] y el 020 _"Cómo dejé de ser un Albañil del Código"_
  ([[blackicelabs-podcast]]).
  - ⚠️ **Discrepancia sin resolver:** Ask Studio habla de _"suscriptores explícitos"_, que muy
    probablemente son comentarios del tipo "me suscribo", no el conteo neto.
  - La API del 07-oct dice otra cosa: el 024 largo hizo +3/−1 con 716 vistas, y la mitad de los subs
    de esa ventana vino del catálogo viejo de Flutter.
  - Las dos cosas pueden ser ciertas al mismo tiempo. No se le da más peso a ninguna hasta tener SPV
    por video.
  - ✅ **Resuelta el mismo día** con datos por video (snapshot de abajo): la rata en largo hizo +3
    con 748 vistas, el mejor de los 4 largos; sus 7 clips hicieron 0 con 4,788. Ask Studio
    tenía razón sobre el episodio, no sobre los clips.

**Lo nuevo (sin cifras):** Ask Studio pone como referencia de naturalidad el short _"Lo más difícil de
aprender en Flutter"_ y "tus Shorts de entrevistas de trabajo". Ninguno de los dos tiene números en este
wiki todavía.

**Lectura estratégica (pilares, reglas de guion e ideas):** la contrasté contra la estrategia en
[[estrategia-contenido-absadev]], sección del 2026-10-15.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-10-15, Ask Studio: Shorts 15-sep → 12-oct + largos de 90 días)

> Fuente: `raw/blackicelabs/youtube-ask-studio-shorts-y-largos-2026-10-15.md`. Las pidió el usuario a
> Ask Studio con preguntas concretas. Son de primera parte y **cuadran con la API del 07-oct**: los
> clips del 024 dan 805/482/927/387 aquí contra 802/479/918/386 allá. Es el **primer dato de "% que
> eligió verlo"** del canal, la señal número uno de la doctrina de Shorts ([[youtube-shorts-distribucion]]).

### Shorts: 17 videos, 9,083 vistas, +2 suscriptores netos

| Grupo                                                                          | Videos | Vistas | Subs netos | Subs / 1,000 | % eligió verlo (mediana) |
| ------------------------------------------------------------------------------ | -----: | -----: | ---------: | -----------: | -----------------------: |
| Clips del 024 (layoff, Oxxo, comida, LinkedIn, lujos, aumento, subí de sueldo) |      7 |  4,788 |      **0** |     **0.00** |                  **29%** |
| Resto de shorts                                                                |     10 |  4,295 |         +2 |         0.47 |                      52% |

- Los dos únicos subs vienen de _"No soportarías"_ (1,145 vistas, 53% eligió verlo, 79% visto) y de
  _"De paso te casas con el"_ (1,032 vistas). Ninguno de los dos está registrado en el wiki, así que
  no se sabe de qué tratan.
- Los 3 shorts de precio de [[fitexe]] (_3 cafés_, _primer precio_, _30 clientes_, del
  [[episodio-027-side-project]]) suman **273 vistas**. Dos de ellos tienen el % eligió verlo más alto
  de la tabla (58–59%), pero casi no se distribuyeron.
- _"Tu próximo aumento"_ aparece con 231% visto: es un short muy corto que la gente repite. No es un
  error del dato.

### Videos largos: 4 videos, 2,137 vistas, +8 suscriptores netos

| Video                                       | Publicado | Impresiones |       CTR | Vistas | Subs netos | Subs / 1,000 |
| ------------------------------------------- | --------- | ----------: | --------: | -----: | ---------: | -----------: |
| Cuánto cobrar por tu side project           | 31-ago    |       2,864 |     2.03% |    312 |         +1 |          3.2 |
| La carrera de la rata                       | 14-sep    |       5,931 |     2.83% |    748 |         +3 |          4.0 |
| ¿Alcanza el plan de $20 de Claude? (026)    | 28-sep    |       4,983 | **1.75%** |    452 |         +2 |          4.4 |
| Un junior no necesita aprender sin IA (027) | 12-oct    |       2,572 |     2.37% |    625 |         +2 |          3.2 |

- **Los 4 están por debajo del CTR de canal del 09-sep (3.86%)**, y muy por debajo del 6.58% de
  _"Flutter vs React Native 2026"_. Esto confirma, ahora con n=4, lo que el 09-sep era n=1: el
  "Cuánto cobrar" estaba en 2.09% y hoy está en 2.03%.
- ⚠️ El 027 tiene 3 días: no está asentado. Además, YouTube cambió cómo cuenta las vistas a partir del
  27-ago. Las comparaciones contra snapshots anteriores a esa fecha llevan ese asterisco.

### Lo que dice este snapshot

- **Hecho:** por cada 1,000 vistas, el largo convierte **3.7 subs** y el short **0.22**. Es **~17 veces
  más**. Visto de otra forma: 4 videos largos dieron 4 veces más suscriptores que 17 shorts.
- **Hecho:** los clips del podcast se deslizan mucho más que los shorts grabados a propósito (29%
  contra 52% eligió verlo) y no convierten nada (0 en 4,788 vistas).
  - ⚠️ **Confusión con el volumen:** los clips también son los que más vistas recibieron. Cuando un
    video llega a público más frío, el % que eligió verlo baja, igual que pasa con el CTR.
  - Aun así, que convierta 0 contra 0.47 no lo explica el volumen.
- **Inferencia:** en el largo, el cuello de botella es **el empaque, no el contenido**.
  - ⚠️ **Corregido el mismo día** (snapshot de abajo): en Browse el CTR está en 4.2–4.5%, por encima
    del canal. El CTR total bajo lo arrastran las impresiones de Sugeridos. El cuello es cuántas
    impresiones llegan, no el clic, así que **la cuenta del "~70% más vistas" de abajo ya no aplica**. Quien entra se
    suscribe a un ritmo de 3–4 por cada 1,000 vistas, por encima del 3.0 que la tabla del §6 llama
    "cambio de escalón". Pero solo 2–3% de quienes ven la miniatura hace clic.
  - Subir el CTR de 2.3% a 3.9% (el promedio del canal) con las mismas impresiones serían ~70% más
    vistas largas, y eso ya convierte.
  - Es una aritmética mía, no un pronóstico.
- **Se resuelve la discrepancia del mismo día** (sección de arriba): Ask Studio tenía razón en que
  "La carrera de la rata" es lo que más suscribe, pero **sólo en su versión larga**. Sus 7 clips
  hicieron 0.
- **Ruido descartado:** que los shorts de precio tengan % alto de eligió verlo con menos de 110 vistas
  es muestra demasiado chica. Tampoco se puede leer la mediana de los "no clips" como un estilo, porque
  mezcla Siri, Swift, FitExe y los dos de origen desconocido.
- **Sigue sin dato:** cuántas vistas del largo vienen desde Shorts, la retención del largo antes y
  después del segundo 30, y la audiencia por edad y país.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-10-15, tercera respuesta de Ask Studio: tráfico, retención y audiencia)

> Fuente: `raw/blackicelabs/youtube-ask-studio-trafico-retencion-audiencia-2026-10-15.md`. Cierra los
> huecos que dejó el snapshot de arriba. **Corrige una inferencia de ese mismo snapshot**; la
> corrección está anotada junto al texto original.

### CTR por fuente: el empaque del largo no era el problema

| Video                             | Browse: impr. / CTR | Sugeridos: impr. / CTR | Búsqueda: impr. / CTR |
| --------------------------------- | ------------------- | ---------------------- | --------------------- |
| La carrera de la rata             | 2,031 / **4.19%**   | 3,677 / 1.93%          | 32 / 6.25%            |
| ¿Alcanza el plan de $20? (026)    | 912 / **4.39%**     | 3,870 / 1.01%          | 107 / 4.67%           |
| Un junior… (027, 3 días)          | 2,367 / 2.45%       | 122 / 0.00%            | 36 / 2.78%            |
| Cuánto cobrar por tu side project | 863 / **4.52%**     | 1,789 / 0.67%          | 31 / 0.00%            |

- **Hecho:** en Browse (Inicio), los 3 largos ya asentados tienen CTR de 4.2–4.5%, **por encima del
  3.86% del canal**. El CTR total sale bajo porque ~60% de las impresiones caen en Sugeridos, donde
  hacen clic muy pocos en cualquier canal.
- **Hecho:** **Búsqueda casi no existe para los largos nuevos.** Son entre 31 y 107 impresiones, apenas
  el 1–2% del total.
  - El 35% de tráfico por Búsqueda que justificó la doctrina de dos títulos viene del **catálogo**:
    Flutter vs RN, con 6.58% de CTR.
  - Los episodios de opinión no se buscan.
- **Hecho:** en Sugeridos, la rata saca **2 a 3 veces** el CTR de los otros (1.93% contra 0.67–1.01%).
  Es el único con título de tipo declarativo. Es n=1, así que no se toma como regla.

### Shorts → largo: cero

- **0 vistas** de los 4 largos llegaron desde el feed de Shorts, y apenas **1** desde "Related Shorts".
- Junto con los 0 subs de los 7 clips, **en YouTube los clips del podcast no tienen ningún efecto medido
  más allá del alcance.**

### Retención del arranque (primer dato de curva del canal)

| Video                 | Arranque           | A los 30 s | Al minuto 2 | Duración media vista |
| --------------------- | ------------------ | ---------: | ----------: | -------------------- |
| La rata (16:24)       | con cold open      |      60.4% |       37.1% | 3:48 (21.5%)         |
| $20 de Claude (13:10) | con intro de ~24 s |      59.3% |       44.1% | 3:52 (28.6%)         |

- **Hecho:** ~40% se va antes del segundo 30 en los dos.
- **Inferencia (débil):** **el cold open no hizo diferencia a los 30 s** (60.4 contra 59.3). Lo que se
  pierde en el arranque no se explica por la intro.
  - Es n=2 y no hay referencia propia, porque es la primera curva que entra al wiki.
  - No se importa un umbral de fuera.

### Shorts: fechas y comentarios

- **2 comentarios en 17 shorts** en 4 semanas: Swift y "cuánto gastas". **Los shorts no aportan nada a
  Activation.**
- Con las fechas se descarta el sesgo de edad: los shorts de precio de FitExe (16, 19 y 23-sep) y el de
  Swift (15-sep) son de los **más viejos** de la ventana y aun así tienen 19–109 vistas. **No es que
  sean jóvenes: YouTube no los distribuyó.**
- _"No soportarías"_ y _"De paso te casas con el"_ (20-sep, 13 y 18 s) son los únicos que dieron subs.
  ⚠️ Ask Studio no tiene transcripción de ellos; lo de "humor de oficina / texto en pantalla" es **su
  inferencia**. El contenido real lo tiene que confirmar el usuario.

### Audiencia (28 días)

- **Edad:** 25–34 38.0% · 35–44 25.3% · **45+ 35.1%** (45–54 16.5, 55–64 11.6, 65+ 7.0) · **18–24 1.7%**.
  Es el primer dato de edad. Cierra la pregunta abierta desde el 19-ago (el espectador de 60+ no-dev):
  **más de un tercio del canal tiene 45 o más, y casi no hay estudiantes ni juniors.**
- **País:** México 54.5%. Le siguen Argentina 1.1%, España 0.7% y EE. UU. 0.1%. El resto (~42%) no viene
  desglosado.
- **Nuevos 76.8% / recurrentes 19.1%** (de las vistas). Es el muro de Retention medido de otra forma.

### Lo que dice este snapshot

- **Corrección:** el cuello del largo **no es el clic**. Es la **cantidad de impresiones**: el largo nuevo
  recibe 2.5–6K, y casi todas son de Browse (de quien ya te conoce) o de Sugeridos.
  - Ni Búsqueda ni Shorts le mandan gente.
  - El largo empaqueta bien, retiene igual con o sin cold open, y convierte alto. Le falta **llegar a
    más gente**.
- **Inferencia:** las dos fuentes de impresiones que hoy no funcionan tienen arreglos distintos:
  - **Búsqueda** sólo trae gente a temas que alguien busca: el catálogo de Flutter vs RN, con 6.58% de
    CTR. Los episodios de opinión no la usan, y no la van a usar.
  - **Shorts → largo** está en 0, y nada en los datos dice que se vaya a mover.
- **Ruido descartado:** el 2.45% en Browse del 027 (3 días) y el 6.25% de Búsqueda de la rata (32
  impresiones) son muestras demasiado chicas.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (septiembre 2026, resumen mensual de YouTube)

> Fuente: `raw/blackicelabs/absadev-youtube-month-in-review-2026-09.md`, el correo "Month in Review"
> (01 → 30-sep), pegado el 2026-10-23. Es el **primer dato de minutos vistos** del canal en el wiki.

| Métrica (septiembre)        |                                     Valor |
| --------------------------- | ----------------------------------------: |
| Vistas totales              |                                     6,507 |
| — de Shorts                 | 3,681 (80 likes, 3 comentarios, 7 shares) |
| — resto (por resta, largos) |                                    ~2,826 |
| Minutos vistos              |                    6,947 (**~116 horas**) |
| Suscriptores nuevos         |                                        24 |
| Videos subidos              |                                        36 |
| Más visto                   |                          "No soportarías" |

- **Hecho:** 36 videos en el mes, en línea con los 33 en 28 días que midió `yt_report.py` el 07-oct.
  YouTube mismo agregó al correo _"remember to keep your well-being in mind and establish a sustainable
  schedule"_. Son ~180 vistas y ~0.7 subs por video.
- **Hecho:** "No soportarías" es el más visto del mes. Cuadra con el 15-oct, donde era uno de los dos
  únicos shorts que dieron subs.
- ⚠️ **Discrepancia sin resolver con la API del 07-oct.** La API dio **17,621 vistas** del 07-sep al
  04-oct; este correo da **6,507** del 01 al 30-sep. Las ventanas se traslapan en 24 días, así que la
  diferencia (×2.7) no se explica por el calendario.
  - Hipótesis (no verificada): el correo cuenta otra definición de vista en Shorts (vistas comprometidas
    en lugar de reproducciones, que YouTube separó en 2025).
  - Hasta resolverlo, **no se mezclan las dos series**. Este correo se compara contra el de octubre, y la
    API contra la API.
  - Los 24 suscriptores nuevos sí son del mismo orden que los +34 brutos de la API.
- **Monetización (sigue sin dato).** El hueco del 25-ago no se cierra: el correo no dice si el canal está
  en el YPP. Lo que sí aporta:
  - Con 7,885 subs (15-oct), el requisito de suscriptores de cualquier nivel del YPP está cubierto.
  - El requisito de horas (3,000 en 12 meses, según lo que se conocía a jun-2026) **no se alcanza a este
    ritmo**: ~116 h al mes son ~1,400 al año, y en las horas del YPP no cuentan las de Shorts. Las ~116 h
    incluyen Shorts, así que las horas largas son menos.
  - El correo enlaza un video sobre _"Changes to the YouTube Partner Program"_. Los requisitos podrían ser
    otros.
  - Si el canal **ya** está monetizado (la meta de "200 MXN/mes" de agosto lo sugeriría), esta cuenta no
    aplica. Es la pregunta que hay que cerrar en la pestaña "Ingresos" de Studio.

**Vida de este dato:** corta. Es un mes de métricas y una regla del YPP que YouTube ya avisó que cambió.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (YouTube 29-sep → 26-oct, API vía el Taco de WhatsApp)

Reporte que el usuario le pidió a su agente de WhatsApp y que pegó en el chat el
29-oct. Comparado con 01 → 28-sep:

| Métrica                    | Valor                                                                   |
| -------------------------- | ----------------------------------------------------------------------- |
| Suscriptores               | 7,880 (+18 / −11 = **+7 netos**)                                        |
| Vistas                     | 11,326 (**−31%**)                                                       |
| Subs por cada 1,000 vistas | **0.62** (referencia sana ~1.7)                                         |
| Comentarios                | **2** (−83%)                                                            |
| Shares / likes             | 14 / 94                                                                 |
| Duración media vista       | 1m13s (25.9%)                                                           |
| Fuentes de vistas          | feed de Shorts 60%, Búsqueda 18%, Suscripciones 13%, **Sugeridos 0.0%** |
| Quién ve                   | 90% no suscritos                                                        |
| Publicados                 | 17, más **15 programados** del 30-oct al 24-nov                         |

- **En los primeros 14 días:** "$20 de Claude" 4.47 subs/1k, "La carrera de la rata"
  3.07, "Junior sin IA" 2.64. Los shorts de LinkedIn, Oxxo, aumento de sueldo y "día
  laboral" quedaron en 0.00.
- **Lo que el agente lee:** los shorts dan vistas, no suscriptores. Los largos
  convierten, pero no les llegan impresiones. Sugeridos sigue en 0.0% desde julio. Se
  publica por encima del techo de 3.5 por semana.
- **Sin resolver:** la discrepancia ×2.7 entre el resumen mensual de septiembre y la API
  sigue abierta. Este snapshot no se mezcla con el resumen mensual.

## [2026-11-02] NoviembreSprint26: el sprint de monetización llega sobre el hueco que sigue abierto

Fuente: `raw/blackicelabs/youtube-noviembresprint26-2026-11-02.md`. Es un anuncio de un sprint de 30 días que
arrancó el 1-nov. No dice quién lo manda ni a cuál de los dos canales llegó. Tiene dos condiciones:

1. **≥ 6 videos en noviembre** (~2 por semana). **Ya se cumple con lo planeado.** [[batch-noviembre-2026-shorts]]
   publica 12 shorts los lunes, miércoles y viernes del 2 al 27-nov. Además salen los 2 clips del 027 (4 y 18-nov).
2. **Probar ≥ 2 funciones de monetización**: etiquetas de Shopping, Membresías, Financiamiento de Fans
   o Alianzas con Marcas. **Esta condición depende de la pregunta que el expediente no ha cerrado desde
   el 25-ago: ¿el canal está en el YPP?** El anuncio no dice qué se necesita para entrar. Según lo que se
   conocía a jun-2026 (no viene de esta fuente), las cuatro funciones piden estar dentro del programa.
   Si el canal no está dentro, el sprint no se puede cumplir, publique lo que publique.

**Choque con la medición de noviembre.** El 4-dic se van a comparar las ramas H/I/U del batch entre sí.
Si a algunos shorts se les ponen etiquetas de Shopping y a otros no, aparece una variable que no se
controla. Es el mismo tipo de contaminación que dejó la promoción pagada en la lectura del 9-sep. Las
Membresías y el Financiamiento de Fans son del canal entero y no tocan un short en particular, así que
son las que menos ensucian la comparación.

**Choque con la estrategia.** [[estrategia-contenido-absadev]] decidió _"primero comunidad; la
monetización llega por otra puerta"_. El sprint propone justo lo contrario para noviembre. Decidir si
se participa le toca al usuario; el wiki no lo decide.

**Vida de este dato:** muy corta. Es un evento que termina el 30-nov.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-11-19: API 20-oct → 16-nov + Ask Studio "últimos 28 días")

Fuentes: `raw/blackicelabs/absadev-yt-report-2026-11-19.txt` (`yt_report.py`, ventana 20-oct → 16-nov
contra 22-sep → 19-oct) y `raw/blackicelabs/youtube-ask-studio-28d-2026-11-19.md` (Ask Studio, pegado
por el usuario). Las métricas por video se consultaron por ID hasta el 18-nov. Se les dan dos lecturas
separadas porque no cuadran (ver abajo).

| Métrica               | API (20-oct → 16-nov)                                                               | Ask Studio (28d al ~17-nov)                                            |
| --------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Vistas                | 13,893 (+42%)                                                                       | 13,680 (+19.4%)                                                        |
| Subs                  | +16 / −16 = **0 netos**                                                             | **+11 netos** (vs. 8)                                                  |
| Subs por 1,000 vistas | **0.00**                                                                            | 0.80                                                                   |
| Tiempo visto          | 4,101 min (~68 h)                                                                   | 66.7 h (−23.6%, debajo de su rango de 80–160)                          |
| Duración media        | 49 s (antes 84 s)                                                                   | —                                                                      |
| Comentarios           | 7 (antes 3)                                                                         | —                                                                      |
| Videos publicados     | 27 en la ventana; 31 públicos del 20-oct al 19-nov                                  | 32 (antes 16)                                                          |
| Fuentes               | feed de Shorts 73%, Búsqueda 14%, Suscripciones 6%, **Sugeridos 0.0%**, Browse 1.6% | Shorts 73.3%; Búsqueda 13.9% de vistas pero **31.3% del tiempo visto** |
| Quién ve              | 88% no suscritos                                                                    | —                                                                      |

**Los videos del periodo (hecho, API por video, hasta el 18-nov):**

- **31 videos públicos, 11,509 vistas, 8 subs ganados, 6 comentarios.** 23 de los 27 de la ventana no ganaron un solo suscriptor.
- **Los que dieron subs:** "¿Contratarías a un programador junior hoy?" **+4** (1,271 vistas). Con +1 cada uno: "Así se ve un día mío" (1,057), "¿$20 de IA al mes…?" (793), "Lo que nadie te dice sobre aceptar código de IA sin leerlo" (145) y "¿El lugar perfecto para trabajar a distancia en un café?" (229).
- **Los que dieron vistas sin subs:**
  - "Tenemos nuevo CEO de Nvidia": 1,287 vistas, 0 subs. Es noticia.
  - "Cambiar el ramen en Shinjuku por un aguachile" (9 s): 1,184 vistas, 0 subs.
  - "Un modelo más chico alucina menos": 909 vistas, 0 subs.
  - Los 4 de #CruisingIntoTheHolidays (11 y 17-nov): 0 subs.
- **El 11-nov salieron 5 videos el mismo día.**
- **Largos:**
  - "Patrones agénticos: lo que pasa debajo cuando Claude trabaja" (18 min, 26-oct): 238 vistas, 0 subs, se vio en promedio el **9.4%** del video.
  - "Supabase vs Firebase para Flutter" (13 min, 16-nov): 85 vistas en 2 días, todavía no se puede juzgar.
- **Programados:** 9 videos, del 21-nov al 7-dic.

**Lo que dice esta ventana:**

- **Hecho:** se publicaron ~31 videos en 28 días (~7.7 por semana), más del doble del techo de 3.5 por semana. El [[batch-noviembre-2026-shorts]] planeaba 12 shorts más 2 clips; el resto (noticias, viajes, hashtags de temporada, "MacBook", "teclado") no estaba en ningún plan del wiki.
- **Inferencia:** con el doble de videos, las vistas subieron entre 19 y 42% y las horas vistas bajaron. Las vistas que trajeron los extras no se convirtieron en subs: es alcance prestado, igual que el Mundial en [[absa-garcia]]. Es la medición del "subir por subir" que el usuario admitió el 29-oct ([[estrategia-contenido-absadev]]).
- **Hecho:** Sugeridos sigue en 0.0%, como desde julio. Los comentarios pasan de 3 a 7, pero en 31 videos eso sigue siendo casi nada, así que la fuga de Activation no se cierra.
- **Inferencia (n=1):** el primer largo después de la séptima lectura ("Patrones agénticos") no repite el "el largo convierte 17 veces más" del 15-oct. Sin impresiones no se sabe si fue falta de distribución o de retención: solo se vio el 9.4%.
- ⚠️ **Discrepancia sin resolver:** la API da **0 netos** (+16/−16) y Ask Studio **+11**, con ventanas casi iguales. No se elige entre las dos. Se suma a la discrepancia ×2.7 de septiembre entre el correo y la API.
- ⚠️ **Cambio de medición (Ask Studio):** desde el **16-nov** una vista de Short se cuenta en cuanto empieza a reproducirse. Afecta la lectura del 4-dic (ver [[estrategia-contenido-absadev]], "Cómo se mide").
- **Lo que Ask Studio recomienda:** más largos de Flutter/IA, y convertir comentarios en videos. **Ya estaba decidido:** el pool de comparaciones va a 2 por mes desde diciembre, y lo de los comentarios es la Serie 4. Un comentario del periodo (_"…ahora los tokens se deben gestionar mejor y pensar en arquitectura para tener eficiencia"_) ya es material para la Serie 4.
- **No disponible:** impresiones y CTR (falta el export de Studio) y si los comentarios se contestaron.

**Vida de este dato:** corta. Son 28 días de métricas, y además la definición de vista de Shorts cambió a mitad de la ventana.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-12-21: API 21-nov → 18-dic)

Fuente: `raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt`. Se compara contra 24-oct → 20-nov.

| Métrica                          | 21-nov → 18-dic             | Previa          |
| -------------------------------- | --------------------------- | --------------- |
| Vistas                           | **347,602**                 | 13,901          |
| Subs                             | +503 / −54 = **+449 netos** | +38 / −22 = +16 |
| Subs netos por 1,000 vistas      | 1.29                        | 1.15            |
| Vistas de **posts** (carruseles) | **341,540** (98%)           | 3,118           |
| Vistas de Shorts                 | 4,909                       | 8,992           |
| Vistas de largos                 | 1,151                       | 1,790           |
| Likes / comentarios / shares     | 79 / 1 / 4                  | 109 / 6 / 10    |

- **Meta:** 8,390 subs, faltan 1,610. A +449 por 28 días son ~3.3 meses. No es pronóstico: depende de que el feed siga repartiendo los posts.
- **Fuentes:** feed de Shorts 96%, búsqueda 4%. 97% no suscritos. No aparece publicidad entre las fuentes.
- **Países:** España 110,261 (24 subs), México 49,911, Argentina 46,261 (10 subs), Colombia 33,458, Chile 20,951, Perú 16,725. El reporte por país atribuye muy pocos de los 503 subs.
- **Por día:** de ~1,000 vistas (21 a 27-nov) a 21,000–36,000 (11 a 18-dic).

**Hecho:** las vistas crecieron 25 veces y casi todas son de posts. Shorts y largos bajaron.

**Inferencia:** los subs vienen de los posts. Suben los mismos días que las vistas, pero la API deja **488 de los 503 sin tipo de contenido**, así que no está confirmado.

**Inferencia:** mejoró el alcance, no la conversión: 1.29 contra 1.15 subs por 1,000 vistas.

**No disponible:** likes, comentarios y guardados de los posts (la API da ~0, pero el de AWS tiene 59 likes registrados), impresiones, y TikTok e Instagram.

El detalle por post está en [[estrategia-contenido-absadev]].

**Vida de este dato:** corta.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-12-22: Ask Studio / Gemini, 28d al 21-dic)

Fuente: `raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md`. Ventana móvil de 28 días (~24-nov → 21-dic-2026, corrida 3 días hacia adelante respecto a la API del 21-dic). El snapshot de la API de arriba se conserva intacto.

| Métrica                                | Ask Studio / Gemini (28d al 21-dic)                                                           | API 21-nov → 18-dic             |
| -------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------- |
| Vistas totales                         | **409,897** (+2,435.6%; habitual 9,500–16,300)                                                | 347,602                         |
| — Posts / carruseles en feed de Shorts | **403,341** (98.4%) · **479.4 h** (92.8%)                                                     | 341,540 (98%)                   |
| — Formato largo                        | **1,097** vistas · **21.8 h**                                                                 | 1,151 vistas · ~23.4 h          |
| Horas de reproducción                  | **516.5 h** (+643.0%; habitual 70–150 h)                                                      | ~444.5 h                        |
| Suscriptores (cambio neto)             | **+492** (+1,596.6% vs. +29 previos)                                                          | +449 (+503 / −54)               |
| Contenido publicado                    | **46 publicaciones** (+24.3% vs. 37; habitual 17–25), incluye **13 Shorts** (24-nov → 21-dic) | —                               |
| Usuarios nuevos / recurrentes          | **398,619 nuevos** · **recurrentes = 0.34% de las vistas**                                    | 97% no suscritos                |
| Búsqueda de YouTube                    | **+703%** (carruseles de certificación Claude, lenguajes vs. IA, trucos Claude Code)          | 13,512 vistas (12,321 de posts) |

**Piezas destacadas nombradas por Ask Studio (cruzadas con la API del 21-dic):**

- **Largo líder de catálogo:** _Flutter vs React Native 2026: La Verdad sobre Rendimiento y Salarios_ (`KqK1rMaZxQQ`) — **279 vistas y 6.3 h** (en API: 287 vistas y +3 subs).
- **Short destacado #1:** _Siendo freelancer, teniendo mi trabajo, y acelerando procesos tqm Gemini_ (`ogPOCpDd57s`) — **937 vistas** (en API: 933 vistas, 9 likes, **0 subs**).
- **Short destacado #2:** _2026 estuvo lleno de humo en IA, pero tres cambios sí se quedaron en el día a día de cualquier dev_ (`EyWKHQxEDDQ`) — **618 vistas y 34 s de duración promedio** (en API: 607 vistas, 17 likes, 1 share, **+3 subs** ≈ 4.9 subs/1k, muy por encima del 0.47 de referencia en shorts).

**Lo que dice la audiencia (~90 comentarios recientes analizados por Gemini):**

1. **Debate técnico activo y escepticismo sano sobre IA:** experiencias reales con Claude Code, Flutter y React Native cuestionando promesas exageradas.
2. **Conexión con la realidad de freelancer/creador sin filtros:** parte del público sigue desde tutoriales iniciales de Flutter y valora hablar de costos, clientes y día a día.
3. **Consultas prácticas:** arquitectura, precios y cómo pasar de proyectos independientes a productos propios.

- Cita nueva registrada: _"Me gustó mucho este toque de realidad. A veces es tan agobiante darse cuenta de que, por más que hagamos, seguimos en el mismo circulo vicioso. Nuevo suscriptor!"_

**Controles de fuente y discrepancias (no se borran ni se ocultan):**

- **Retorno colapsado en proporción (hecho clave nuevo):** los usuarios recurrentes bajaron a **0.34% de las vistas** (contra **19.1%** en el corte del 15-oct). Los carruseles abrieron un flujo masivo de descubrimiento (398,619 nuevos), pero todavía no construyen hábito de regreso.
- ⚠️ **Cita reciclada (no es nueva de diciembre):** la otra cita destacada del reporte (_"Muy bien video! Y justo lo que estaba buscando más en este nuevo contexto de que ahora los tokens se deben gestionar mejor y pensar en arquitectura para tener eficiencia"_) **ya aparecía textualmente** en `raw/blackicelabs/youtube-ask-studio-28d-2026-11-19.md`. Que siga entrando en los ~90 comentarios "recientes" un mes después es señal indirecta de que el volumen de comentarios en videos sigue bajo.
- ⚠️ **Nombre del canal en el texto:** Gemini escribe _"en Absalon Garcia"_, pero los IDs de video (`KqK1rMaZxQQ`, `ogPOCpDd57s`, `EyWKHQxEDDQ`) y los volúmenes confirman que pertenece a **@Absadev**, no a [[absa-garcia]].
- ⚠️ **Discrepancia sobre "certificación de Claude":** Gemini cita _"publicaciones sobre el examen de certificación de Claude"_ como detonantes del tráfico en Shorts y Búsqueda (+703%), pero [[carrusel-certificacion-claude-developer]] figuraba como "sin publicar" el 21-dic (solo constaba el Short `CSeuEbVhSwM` _"me da miedo no pasarla"_, subido `2026-12-22T02:00Z`). Pendiente confirmar con el usuario si el carrusel ya salió o si Gemini está agrupando el Short/otro post.
- **Caveat de medición:** se repite el aviso del 19-nov — desde el **16-nov-2026** las vistas se cuentan al empezar a reproducirse, lo que pudo amplificar el salto.
- **Siguen sin dato:** likes, guardados y comentarios por post; atribución confirmada de los +492 subs (la API dejó 488/503 sin tipo de contenido); y si hubo promoción pagada.

El cruce de las 3 recomendaciones de Gemini con el plan de próximos videos queda en [[estrategia-contenido-absadev]].

**Vida de este dato:** corta (ventana móvil de 28 días).

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-12-22: API `yt_report.py` 22-nov → 19-dic + YouTube Studio Publicaciones 24-nov → 21-dic)

Fuentes: `raw/blackicelabs/absadev-yt-report-2026-12-22.txt` (API asentada 22-nov → 19-dic contra 25-oct → 21-nov) y `raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md` (YouTube Studio: `Contenido → Publicaciones` y `Estadísticas → Contenido → Publicaciones`, 24-nov → 21-dic). Los snapshots previos se conservan intactos.

| Métrica                             |                      API (22-nov → 19-dic) | Previa API (25-oct → 21-nov) |       Studio Publicaciones / Contenido (24-nov → 21-dic) |
| ----------------------------------- | -----------------------------------------: | ---------------------------: | -------------------------------------------------------: |
| Suscriptores totales                |          **8,410** (faltan 1,590 para 10K) |                            — |                                                        — |
| Subs netos (28d)                    |                      **+452** (+506 / −54) |              +22 (+45 / −23) |  **+492 total** · **+427 solo de Publicaciones (86.8%)** |
| **SPV** (subs netos / 1,000 vistas) |      **1.25** (cerca de ref. 28-jul: 1.67) |                         1.52 |             1.20 global · ~1.06 subs / 1k impr. en Posts |
| Vistas totales                      |                      **360,947** (+2,400%) |                       14,435 |    409,842 (Contenido) · **403,937 impresiones** (Posts) |
| — Posts (carruseles)                | **354,667** (98.3%, 38 posts) · 25,490 min |              4,330 · 346 min | **2,866 likes** (0.4% tasa) · **42 coment.** en 37 posts |
| — Shorts                            |                  5,141 · 832 min · +7 subs |  8,312 · 1,226 min · +6 subs |                                                        — |
| — Largos (VOD)                      |                1,137 · 1,396 min · +9 subs |   1,792 · 2,518 min · +1 sub |                                                        — |
| Minutos vistos / Horas              |                        27,720 min (~462 h) |            4,091 min (~68 h) |                                  **516.4 h** (Contenido) |
| Videos publicados (Shorts/VOD)      |               **13** (10 de 13 con 0 subs) |                            — |                **37 posts publicados** (21-nov → 21-dic) |
| Programados (colchón)               |                               **0 videos** |                            — |           **13 posts programados** (22-dic → 2-ene-2027) |
| Ingresos estimados                  |                                          — |                            — |             **MXN 36.50** (p. ej. `10 repos` = MXN 2.75) |

**Aritmética de la meta (§3 de `youtube-analytics`):** 8,410 subs → faltan **1,590** para 10,000. A `+452 netos / 28 días` son **~3.2 meses** (~1,269,702 vistas al SPV de 1.25). No es pronóstico: depende de que YouTube siga distribuyendo los carruseles en el feed de Shorts.

**Fuentes de tráfico (API, 22-nov → 19-dic):** Feed de Shorts **96%** (345,412; de ellos 341,512 son posts), Búsqueda YouTube **3.9%** (14,107; 12,925 de posts), Suscripciones 549, Página del canal 269, Externo 170, Notificaciones 137. **Sugeridos sigue en 0.0%**, Browse 0.1%. 97% de las vistas son de no suscritos (350,736 vs 10,156 suscritos).

**Países (API, 22-nov → 19-dic):** España **115,555**, México 51,398, Argentina 48,111, Colombia 34,571, Chile 21,818, Perú 17,288, EE. UU. 14,662. La audiencia que llegó vía carruseles cambió la geografía frente al 15-oct (cuando México era 54.5%).

**Cuatro huecos abiertos que este corte cierra con datos de primera parte:**

1. **Atribución de suscriptores confirmada (cerrado el hueco del 21-dic):** la API seguía dejando 490 de 506 subs ganados en `creatorContentTypeUnspecified`, pero Studio (`Estadísticas → Contenido → Publicaciones`, 24-nov → 21-dic) atribuye directamente **+427 suscriptores** a Publicaciones (**86.8%** de los +492 netos del canal). **Hecho confirmado:** los carruseles en Publicaciones son el motor real de crecimiento de suscriptores del canal (Studio no desglosa subs por post individual, solo el total).
2. **Likes y comentarios reales de los posts (cerrado el hueco de la API):** la API reportaba 1 like y 1 comentario total, pero YouTube Studio registra **2,866 me gusta** (24-nov → 21-dic) y **42 comentarios** acumulados en los 37 posts publicados del 21-nov al 21-dic. El 50% de esos comentarios salió de un solo post de debate: [[carrusel-rust-go-cpp]] (**21 comentarios**, 119 likes, 18,684 impresiones).
3. **Monetización / YPP confirmado (cerrado el hueco abierto desde el 2026-08-25):** Studio → Modo avanzado (`Desglose: Contenido`) muestra **MXN 36.50** en 28 días (con `10 repos de GitHub` generando **MXN 2.75** sobre 93,539 vistas ≈ MX$0.03 por cada 1,000 vistas). **El canal sí está monetizado**, pero multiplicar las vistas ×25 vía carruseles dejó el ingreso casi igual que en julio (MX$28.53–$33.02). La meta de 200 → 1,000 MXN/mes vía AdSense sigue fuera de alcance con este formato; confirma [[estrategia-contenido-absadev]] (_comunidad primero, monetización por otra puerta_).
4. **Discrepancia sobre `Certificación Claude Developer` resuelta:** [[carrusel-certificacion-claude-developer]] **sí se publicó el 21-dic-2026** (`Ugkxg3P9Jp5Wu3JNqB6W97PzpIBwOeEDINjT`, 832 impresiones, 30 likes, 1 comentario en su primer día).

**Videos (Shorts/VOD) de la ventana (API, 22-nov → 19-dic):** 13 publicados; 10 de 13 no ganaron ni un suscriptor. Solo sumaron _2026 estuvo lleno de humo en IA_ (+3 subs, 609 vistas), _Tu cliente prueba tu app sin subirla a la Play Store_ (+1, 212 vistas) y _supabase vs firebase en 20 segundos_ (+1, 130 vistas). En comparación a 14 días (edad emparejada), los largos/shorts con mejor SPV siguen siendo utilidades/debates concretos, pero el volumen sigue bajo (54–1,270 vistas). Siguen sin impresiones ni CTR por video (falta export CSV de Studio de videos).

**No disponible:** suscriptores por publicación individual (Studio muestra `—` por fila), guardados de posts en YouTube, impresiones/CTR de videos/Shorts, confirmación de si hubo promoción pagada en diciembre, y métricas de TikTok/Instagram del mismo periodo.

El desglose de publicaciones, pruebas de formato y el calendario completo de los 13 posts programados están en [[estrategia-contenido-absadev]].

**Vida de este dato:** corta (cifras de 28 días y cola programada); el hecho de que el canal esté monetizado con RPM marginal en posts y que Publicaciones empuje el 87% de los subs es un hallazgo operativo de vida media.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-12-22: YouTube Studio Shorts — 28d y 90d con "% se quedaron para mirar")

Fuente: `raw/blackicelabs/absadev-youtube-studio-shorts-2026-12-22.md` (`Contenido → Shorts` + `Estadísticas → Contenido → Shorts` + Modo Avanzado `SHORTS`, 28d `24-nov → 21-dic` y 90d `23-sep → 21-dic`). Cierra el hueco de _"% que eligió verlo"_ en Shorts abierto desde el 15-oct.

| Métrica (solo Shorts, Studio Modo Avanzado)                  |                                 Últimos 28 días (`24-nov → 21-dic`) |   Últimos 90 días (`23-sep → 21-dic`) |
| ------------------------------------------------------------ | ------------------------------------------------------------------: | ------------------------------------: |
| Vistas totales                                               |                                                           **5,457** |                            **24,213** |
| Vistas interesadas (_Engaged views_)                         |                                                           **2,160** |                             **8,495** |
| **Se quedaron para mirar** (Modo Avanzado / tarjeta resumen) |                                      **44.1%** (tarjeta: **15.5%**) |                             **38.4%** |
| Porcentaje promedio reproducido                              |                                                           **46.5%** |                             **57.0%** |
| Duración promedio de vistas                                  |                                                                0:22 |                                  0:22 |
| Horas de reproducción                                        |                                                              15.2 h |                                59.9 h |
| **Suscriptores**                                             |                                                             **+12** |                               **+23** |
| Me gusta / Comentarios agregados                             |                                                             103 / 1 |                               309 / 8 |
| **Ingresos estimados**                                       |                                **MXN 3.59** (~MX\$0.66 / 1k vistas) | **MXN 15.82** (~MX\$0.65 / 1k vistas) |
| Catálogo y cola en `/videos/short`                           | ~675–705 publicados · **0 programados / 0 borradores / 0 privados** |                                     — |

⚠️ **Discrepancia dentro del propio Studio (registrada sin reconciliar):** la tarjeta resumen de `Estadísticas → Contenido → Shorts` reporta `Se quedaron para mirar: 15.5%` (`Descartado: 84.5%`), mientras que `Modo Avanzado` filtrado a `SHORTS` marca `44.1%` en la fila Total (28d) y `38.4%` en 90d. Se conservan ambas; las comparaciones entre Shorts de abajo usan la columna homogénea de Modo Avanzado (`SHORTS_FEED_IMPRESSIONS_VTR`).

**Fuentes de tráfico solo en Shorts (Studio, 28d):** Feed de Shorts 76.1% · Búsqueda de YouTube 13.7% · Funciones de exploración 2.8% · Notificaciones 2.6% · Canales de usuario 2.4%.

**Top Shorts convertidores del trimestre (`23-sep → 21-dic`, sobre 23 subs totales en 90 días):**

| Fecha      | Short                                                                            | Vistas (Int.) | Se quedaron | % Reprod. | Likes |   Subs |             SPV |
| ---------- | -------------------------------------------------------------------------------- | ------------: | ----------: | --------: | ----: | -----: | --------------: |
| 2026-12-21 | **Certificación Claude Developer: me da miedo no pasarla** (`CSeuEbVhSwM`, 1:04) |     199 (122) |   **63.9%** |     42.8% |     6 | **+4** | **20.1** (24 h) |
| 2026-10-30 | **¿Contratarías a un programador junior hoy?** (`M-rsCJn9h8g`, 0:36)             |   1,299 (606) |   **51.8%** | **64.1%** |    33 | **+4** |        **3.08** |
| 2026-12-14 | **2026 estuvo lleno de humo en IA...** (`EyWKHQxEDDQ`, 0:54)                     |     618 (311) |   **53.5%** | **63.9%** |    18 | **+3** |        **4.85** |
| 2026-12-18 | **El paper Freehand (Microsoft Research)...** (`1XHbKgWFryQ`, 0:41)              |     612 (285) |   **53.4%** | **67.2%** |    21 | **+1** |            1.63 |

- **Hecho — Por qué el #1 en vistas de diciembre no convirtió:** _Siendo freelancer, teniendo mi trabajo, y acelerando procesos tqm Gemini_ (`ogPOCpDd57s`, 8-dic) tuvo **937 vistas** y buen gancho (**54.1%** se quedaron), pero su retención cayó a **20.0% (`0:12` de `1:02`)** y cerró en **0 subs**. El empaquetado frenó el scroll; el contenido perdió a la gente en 12 segundos.
- **Hecho — Confirmación de RPM por formato:** en 28 días, Shorts generó **MXN 3.59** (~MX\$0.66/1k vistas, ~20× más por vista que un carrusel de MX\$0.03/1k), pero con 70× menos volumen que Publicaciones; los ingresos totales del canal (MXN 36.50) siguen dominados por los largos de catálogo.
- **Hecho — Cierre de los 7 clips del [[episodio-029-supabase-vs-firebase]] (`25-nov → 7-dic`):** 1,648 vistas totales (377 interesadas), mediana **25.8%** se quedaron (18.5%–40.0%), **+2 subs** y 1–2 comentarios. Siguen clavados en el ~25–29% de los clips del 024, frente a **51.2%–63.9%** en los 5 Shorts grabados a propósito en diciembre.

El diagnóstico estratégico (_regla de dos puertas_ en Shorts y puente carrusel ↔ Short) está en [[estrategia-contenido-absadev]].

**Vida de este dato:** corta en las cifras de 28d/90d (`CSeuEbVhSwM` solo tiene 24 h y es evaluable el 2027-01-07); la brecha de ~25% vs. >51% entre clips recortados y Shorts grabados a propósito ya suma 3 episodios (024, 027/028 y 029) y es un patrón de **vida media-larga**.

## Stats snapshot — ⚠️ SHORT-LIVED DATA (2026-12-24: Ask Studio / Gemini, 28d al 23-dic)

Fuente: `raw/blackicelabs/youtube-ask-studio-28d-2026-12-24.md` (ventana móvil de 28 días ~26-nov → 23-dic-2026, corrida +2 días respecto al corte de Ask Studio del 22-dic). Todos los snapshots anteriores se conservan intactos.

| Métrica                                | Ask Studio (28d al 23-dic)                                                    | Ask Studio (28d al 21-dic) |
| -------------------------------------- | ----------------------------------------------------------------------------- | -------------------------- |
| Vistas totales                         | **452,765** (+2,656%; rango típico 9,200–16,500)                              | 409,897 (+42,868 móvil)    |
| Horas de reproducción                  | **563.5 h** (+716%; rango típico 70–140 h)                                    | 516.5 h (+47.0 h)          |
| Suscriptores netos                     | **+533** (+1,341% vs. +37 previos; SPV implícito ~1.18)                       | +492 (+41 netos móvil)     |
| Contenido publicado                    | **45** (+15% vs. 39; típico 14–26) = **33 comunidad + 12 Shorts, 0 largos**   | 46 (incl. 13 Shorts)       |
| Feed de Shorts / consumo corto         | **434,306 vistas (95.9%)** · **98.5%** del consumo en publicaciones cortas    | 403,341 (98.4%)            |
| Búsqueda de YouTube                    | **16,865 vistas (+740%)**                                                     | +703% (13,512 en API 21-d) |
| Videos largos de catálogo              | **−33.5%** en vistas (sin estrenos largos este mes)                           | 1,097 vistas · 21.8 h      |
| Usuarios nuevos                        | **428,095 vistas (94.6%)**                                                    | 398,619 nuevos (0.34% rec.)|

**Piezas actualizadas en este reporte:**

- **`CSeuEbVhSwM`** (_Certificación Claude Developer: me da miedo no pasarla_, 21-dic): **729 vistas** y **61.9% se quedaron para mirar** (~72 h; sube desde 199 en Modo Avanzado / 290 en `/videos/short` y 63.9% el 22-dic). Sin dato actualizado de subs ni % reproducido en este reporte.
- **`ogPOCpDd57s`** (_Siendo freelancer, teniendo mi trabajo, y acelerando procesos tqm Gemini_): **939 vistas** (+2 desde el 22-dic) y **54.2% se quedaron para mirar** (54.1% el 22-dic).
- **`KqK1rMaZxQQ`** (_Flutter vs React Native 2026: La Verdad sobre Rendimiento y Salarios_): **6.24 horas** (vs. 6.3 h el 22-dic), sigue liderando horas por pieza en largo.

**Cita nueva registrada:** _"Con flutter tienes todo lo necesario y no se rompe tan seguido como con react native"_ (junto con el grupo de IDs enlazados: `UgxGBcmq5ai5HOYCiQN4AaABAg`, `Ugw6rAr37BvZnU_bw5Z4AaABAg`, `UgxiUJ11-QF9O_OUP4p4AaABAg`).

**Controles de fuente y discrepancias:**

- ⚠️ **Cuarta aparición de la misma cita de tokens (`UgxGBcmq5ai5HOYCiQN4AaABAg`):** ya figuraba en los cortes del 15-oct, 19-nov y 22-dic; no es comentario nuevo de esta semana y confirma que el volumen de comentarios recientes en videos sigue siendo bajo.
- ⚠️ **Punto ciego de Ask Studio en `ogPOCpDd57s`:** lo recomienda como semilla de video largo por su 54.2% de "se quedaron", pero el corte directo de Studio Shorts del 22-dic (`raw/blackicelabs/absadev-youtube-studio-shorts-2026-12-22.md`) demostró que cayó a **20.0% reproducido (0:12 de 1:02) y 0 subs** (falla la Puerta 2).
- ⚠️ **Asimetría de conteo desde el 16-nov-2026:** los 28 días actuales corren enteros bajo la regla nueva, mientras que el periodo previo de comparación (~29-oct → 25-nov) solo tuvo ~10 días con esa regla, lo que sigue inflando parcialmente el salto porcentual (+2,656%).
- **Sin dato en este corte:** total exacto de suscriptores del canal, subs y % reproducido actualizados de `CSeuEbVhSwM`, % exacto de recurrentes, y métricas de TikTok/Instagram.

El cruce estratégico queda en [[estrategia-contenido-absadev]] y el seguimiento de `CSeuEbVhSwM` en [[carrusel-certificacion-claude-developer]].

**Vida de este dato:** corta (ventana móvil de 28 días).

## Stats snapshot — ⚠️ SHORT-LIVED DATA (ingresos noviembre 2026, Ask Studio — ingerido 2026-12-24)

Fuente: `raw/blackicelabs/youtube-ask-studio-ingresos-nov-2026-2026-12-24.md` (corte mensual calendario nov-2026 vs. oct-2026; **primer desglose completo de monetización del canal** por fuente, RPM, video, país y dispositivo).

| Métrica                    | Noviembre 2026                                                                  | Octubre 2026 / Δ MoM                                |
| -------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------- |
| Ingresos totales           | **\$40.20 MXN**                                                                 | \$37.48 MXN (**+7%**)                               |
| — Publicidad               | **\$27.37 MXN** (68%)                                                           | **−10%** (Feed de Shorts **+172%**, cayó pág. rep.) |
| — YouTube Premium          | **\$12.82 MXN** (32%)                                                           | **+80%**                                            |
| Vistas / Horas / **RPM**   | Vistas **+125%** · Horas **+2%** · **RPM \$4.90 MXN**                           | RPM previo **\$8.69 MXN** (**−44%**)                |
| Contenido publicado        | **25** (1 largo + 24 Shorts)                                                    | **19** (2 largos + 17 Shorts)                       |

_Contexto de serie mensual:_ jul-2026 ~MX\$33.02 / 28.53 → oct-2026 **MX\$37.48** → nov-2026 **MX\$40.20** → 24-nov–21-dic **MX\$36.50** (Studio Contenido).

**Top 3 videos en ingresos de noviembre (35% del total = \$14.23 MXN — distribución estable en catálogo largo):**

1. _Flutter + Claude: Mi Flujo de Trabajo para Entregar Apps en Tiempo Récord_ (`zYvvLj-4iN4`, abr-2026): **\$5.31 MXN (13%)**
2. _Supabase vs Firebase para Flutter: por qué mi app usa los dos_ (`jmhxyr75fuU`, nov-2026 — [[episodio-029-supabase-vs-firebase]]): **\$4.53 MXN (11%)**
3. _Flutter vs React Native 2026: La Verdad sobre Rendimiento y Salarios_ (`KqK1rMaZxQQ`, feb-2026): **\$4.39 MXN (11%)**

**Geografía y dispositivos (rendimiento desproporcionado por vista):**

- **Geografía:** España **25%** de ingresos con **14%** de vistas (~1.8×) · México **23%** con **20%** (~1.15×) · **Estados Unidos 17% con solo 3% de vistas (~5.7×)** — estos tres suman 65% de los ingresos con 37% de las vistas.
- **Dispositivos:** móvil **92%** vistas → **66%** ingresos · **computadora 6% vistas → 29% ingresos** (~4.8× respecto al total, ~6.7× el ingreso por vista frente a móvil).

**Relación con el Objetivo #9 ([[objetivos-vida-2026-2027]]):** con \$40.20 MXN/mes el canal está en **~20%** del hito intermedio de 200 MXN/mes (**4%** de los 1,000 MXN/mes).

**Vida útil:** **corta** para montos y RPM de nov-2026; **media-larga** para la estructura económica (escritorio 6%→29%, EE.UU. 3%→17%, España 14%→25%, YouTube Premium ~1/3, y largos evergreen Flutter+IA/backend como verdadero motor de ingresos).

## Related

- [[objetivos-vida-2026-2027]] — las metas de este canal dentro del cuadro completo
- [[estrategia-contenido-absadev]] — the content strategy built on this profile
- [[episodio-024-carrera-de-la-rata]] — el primer lote de clips de podcast medido (2026-10-07)
- [[episodio-028-patrones-agenticos]] — el clip #7 (/compact), diagnosticado por Ask Studio (2026-10-15)
- [[slalom]] — el trabajo del que sale casi todo el material real
- [[daniel]] — el par dev que dio el feedback de guion del 20-ago
- [[absa-garcia]] — the sibling non-tech lifestyle/running brand
