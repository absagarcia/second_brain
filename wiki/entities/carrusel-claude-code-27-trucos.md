---
title: "Serie de carruseles @absa.ai — 27 trucos de Claude Code (3 partes)"
type: entity
domain: [blackicelabs, swe]
created: 2026-11-27
updated: 2026-12-22
sources:
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones y Estadísticas → Publicaciones)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/absadev-yt-report-2026-12-22.txt (YouTube Analytics API v2, 22-nov → 19-dic)
    fact_date: 2026-12-19
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt (YouTube Analytics API v2, 21-nov → 18-dic)
    fact_date: 2026-12-18
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md (Ask Studio / Gemini, 28d al 21-dic)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: low
  - path: raw/blackicelabs/medium-27-trucos-claude-code-2026-06-04.md
    fact_date: 2026-06-04
    ingest_date: 2026-11-27
    confidence: low      # resumen de segunda mano de un video; varios datos corregidos
  - path: raw/blackicelabs/claude-code-27-trucos-verificacion-docs-2026-11-27.md
    fact_date: 2026-11-27
    ingest_date: 2026-11-27
    confidence: high     # doc oficial de Claude Code
  - path: conversation (el usuario pide la serie y fija las fechas de publicación, 2026-11-27)
    fact_date: 2026-11-27
    ingest_date: 2026-11-27
    confidence: high
---

# Serie de carruseles @absa.ai — 27 trucos de Claude Code

**Estado (2026-11-27):** listos y **con fecha de publicación decidida por el usuario**: una parte por
día, en orden.

| Parte | Nivel | Trucos | Publicación |
|---|---|---|---|
| 1 de 3 | Principiante | 1–9 | **domingo 29-nov-2026** |
| 2 de 3 | Intermedio | 10–18 | **lunes 30-nov-2026** |
| 3 de 3 | Pro | 19–27 | **martes 1-dic-2026** |

⚠️ El sábado 28-nov es la [[boda-2026]]: conviene dejarlos programados en las apps antes, no subirlos a
mano esos días.

- **PNG:** `~/Downloads/Claude Code 27 trucos/` (subcarpetas `1 Principiante`, `2 Intermedio`, `3 Pro`).
- **HTML editable:** `media/carruseles/claude-code-27-trucos/{1-principiante,2-intermedio,3-pro}/` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai` con la paleta **monocromática** (blanco sobre
  negro carbón) que el usuario pidió, la misma que el carrusel de sonido en chips.

*Vida del contenido:* **corta-media**. Los comandos y ajustes de Claude Code cambian cada pocas semanas
(ej. `/loop` pasó de 7 a 30 días de expiración); los hábitos (plan primero, pedir preguntas, revisar su
trabajo) son de vida larga.

## Estructura (igual en las 3 partes)

1 portada · 2 el problema · 3–6 dos trucos por slide (número, nombre, comando, una línea) · 7 el último
truco en grande · 8 la chuleta con todos los comandos · 9 cierre que anuncia la siguiente parte.

## Correcciones al artículo (contra la doc oficial, 2026-11-27)

- "Voice input" → en Claude Code es **dictado con `/voice`** (Space), con login de claude.ai.
- `/loop` "hasta 3 días" → las tareas recurrentes **expiran a los 30 días**; no se puso cifra en la slide.
- "Ultracode in Opus 4.8" → **no es un modelo**: es un ajuste, `/effort ultracode`.
- "Compacta al 60%" y "cambia MCP por API" son opiniones del artículo: la primera no entró, la segunda
  quedó como "a veces gasta menos".
- No se cita el artículo ni el video original (regla de atribución del canal).

## Captions

```
Parte 1/3 · 27 trucos de Claude Code 🤯 Empieza por estos 9: lo básico para no gastar de más ni perderte en la sesión. Guárdalo 📌 ¿Cuál ya usabas? 👇

#ClaudeCode #ia #programacion
```
```
Parte 2/3 · Ya sabes lo básico de Claude Code. Ahora acelera ⚡ Subagentes, skills, hooks y 6 trucos más. Guárdalo 📌 ¿Cuál te faltaba? 👇

#ClaudeCode #ia #programacion
```
```
Parte 3/3 · Claude Code nivel pro 🤯 Sesiones en paralelo, tareas en automático, control desde tu celular y esfuerzo al máximo. Guárdalo 📌 ¿Cuál vas a probar primero? 👇

#ClaudeCode #ia #programacion
```

## Por qué importa para medir

Es la **primera serie** de carruseles (3 partes en días seguidos) y la primera con paleta monocromática
en Claude Code. Además de los números de cada parte, la lectura útil es la **caída de la parte 1 a la 3**:
si la 2 y la 3 se desploman, la serie no retiene; si se sostienen, el formato por partes funciona. Comparar
contra [[carrusel-mcp-nuevos]] y el resto de carruseles en [[estrategia-contenido-absadev]].

## Resultados (2026-12-21 / 2026-12-22 — YouTube Posts)

*Vida de estas cifras: corta.*

- **API (21-nov → 18-dic):** Parte 1/3 **24,326 vistas** · Parte 2/3 **14,916 vistas** · Parte 3/3 **16,237 vistas** (**55,479 vistas totales**). La caída de la parte 1 a la 2 fue ~39%, pero la parte 3 **rebotó por encima de la 2**: la serie por partes no se desplomó.
- **YouTube Studio + API (2026-12-22):** **Partes 1 y 2 salieron ambas el domingo 29-nov-2026** (no 29 y 30-nov como se planeó arriba) y **Parte 3 el martes 1-dic-2026**.
  - **Parte 1/3** (`Ugkx0MsQcGnGOV86fqCLLmQDnzjtozW6U7Hu`): **31,976 impresiones** · **25,139 vistas** (API al 19-dic) · **217 me gusta** (215 en 28d; 0.4%) · **2 comentarios**.
  - **Parte 2/3** (`UgkxoHed7d1EbTwiSfB7op0b6635EI5mwI2F`): **19,518 impresiones** · **15,290 vistas** (API) · **131 me gusta** (125 en 28d; 0.4%) · **0 comentarios**.
  - **Parte 3/3** (`Ugkx1XiTEM0GfsLWTq6akfbgGk50oRM7Pm-p`): **20,112 impresiones** · **16,638 vistas** (API) · **114 me gusta** (0.3%) · **0 comentarios**.
  - Total serie: **71,606 impresiones**, **57,067 vistas API**, **462 likes** y **2 comentarios**. Retuvo ~63% de las impresiones de la parte 1 hasta la 3.
- **Ask Studio / Gemini (22-dic):** destaca los trucos de Claude Code como uno de los 3 detonantes del tráfico en feed de Shorts y Búsqueda (+703%), y sugiere convertirlo en serie de Shorts/largo práctico (flujo real y ahorro de tokens). Ver [[estrategia-contenido-absadev]].
- Siguen faltando guardados y datos de TikTok/IG.

## Pendiente

- [x] Publicadas en YouTube Posts (29-nov y 1-dic) y resultados de YouTube capturados.
- [ ] Datos de TikTok/Instagram y confirmar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-mcp-nuevos]]
