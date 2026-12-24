---
title: "Carrusel @absa.ai — 10 habilidades para antes de 2027"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-03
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
  - path: raw/blackicelabs/medium-10-skills-antes-2027-2026-11-28.md
    fact_date: 2026-11-28
    ingest_date: 2026-12-03
    confidence: low      # listado de opinión; solo se verificaron los recursos dudosos
  - path: conversation (el usuario pide el carrusel el 2026-12-02 y fija la publicación el 2026-12-03)
    fact_date: 2026-12-03
    ingest_date: 2026-12-03
    confidence: high
---

# Carrusel @absa.ai — 10 habilidades para antes de 2027

**Estado (2026-12-03):** listo. **El usuario fijó la publicación para el lunes 7-dic-2026** (no dijo en qué
redes).

- **PNG:** `~/Downloads/10 Habilidades 2027 - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/habilidades-10-2027/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai` con la paleta morada original.

*Vida del contenido:* **larga** para las habilidades (criterio, comunicar, terminar); **corta-media** para
los cursos: n8n Academy seguía en "soft launch" el 2026-12-02 y las rutas de los cursos cambian.

## Estructura

1 portada "¿No sabes qué aprender? *No hace falta adivinar.*" · 2 el problema (guardas 10 cursos y no
terminas ninguno) · 3 las de IA (usar IA, verificar, automatizar) · 4 las de tecnología (datos, bases de
programación, seguridad digital) · 5 las que no caducan (pensamiento crítico, comunicar, aprender a
aprender, terminar) · 6 la regla "no las 10, escoge 2 o 3" · 7 un curso gratis por habilidad · 8 plan de
esta semana · 9 cierre "¿Cuáles son tus 3?".

## Decisiones al adaptar el artículo

- **Se reagrupó en 3 bloques** (IA / tecnología / no caducan) en lugar del orden 1–10 del artículo.
- **Recursos:** se dejaron 7 cursos (Elements of AI, n8n Academy, SQLBolt, Harvard CS50P, Cisco Intro to
  Cybersecurity, Google Technical Writing One, PMI KICKOFF). **"THINK" se quitó** porque no se encontró
  ningún recurso con ese nombre; la "guía de Stanford" también, por ser demasiado vaga.
- **Las combinaciones de la slide 6** (no programas / programas / freelance) son propuesta de Claude, no del
  artículo; el artículo solo dice "2 o 3 que se complementen".
- No se cita el artículo ni al autor (regla de atribución del canal).

## Se parece a otro carrusel

Comparte tema con el carrusel "5 habilidades de IA antes de 2027" (`media/carruseles/habilidades-ia-2027/`,
del 2026-11-24, **sin página en el wiki ni fecha de publicación conocida**). Repite "verificar" y
"automatizar"; lo distinto aquí son las 10 habilidades y los cursos gratis. Si el de 5 ya salió, la
comparación de los dos dice algo sobre si el tema se gasta.

## Caption

```
10 habilidades para antes de 2027 🤯 Y dónde aprender casi todas gratis: IA, automatización, datos, seguridad y las que no caducan. No las 10: escoge 3. Guárdalo 📌 ¿Con cuál empiezas? 👇

#habilidades #ia #aprendizaje
```

## Por qué importa para medir

Otro carrusel **sin noticia detrás**, como [[carrusel-github-10-repos]] (5-dic): sirve para probar el
riesgo de "alcance prestado". Es el más alejado de dev de la serie de diciembre, pensado para la audiencia
no-dev. Contexto: [[estrategia-contenido-absadev]].

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el lunes 2026-12-07** según lo planeado (ID `UgkxzVAQ-XJn_EIxPEUIlQwJQytT5c8FOXrO`).
- **Métricas (Studio 24-nov → 21-dic + API 22-nov → 19-dic):** **3,635 impresiones**, **3,093 vistas** (API), **81 me gusta** (**1.1% tasa de like**) y **0 comentarios**. Comparado con *"5 habilidades antes de 2027"* (24-nov: 4,619 impr., 60 likes, 0.6%), el tema no se gastó y casi duplicó la tasa de me gusta.

## Pendiente

- [x] Publicado el 2026-12-07 y resultados de YouTube Posts capturados.
- [ ] Datos de TikTok/Instagram y confirmar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-github-10-repos]] · [[carrusel-app-ios-10k]]
