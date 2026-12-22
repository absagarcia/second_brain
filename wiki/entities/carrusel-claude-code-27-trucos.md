---
title: "Serie de carruseles @absa.ai — 27 trucos de Claude Code (3 partes)"
type: entity
domain: [blackicelabs, swe]
created: 2026-11-27
updated: 2026-11-27
sources:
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

## Pendiente

- [ ] Programar las 3 partes antes del sábado 28-nov.
- [ ] Captura de resultados por parte (TikTok: vistas, guardados, shares, seguidores; YouTube: likes e
  impresiones) en `raw/blackicelabs/`, y si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-mcp-nuevos]]
