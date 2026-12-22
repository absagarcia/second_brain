---
title: "Carrusel @absa.ai — 8 repos de GitHub para lo aburrido del trabajo"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-10
updated: 2026-12-10
sources:
  - path: raw/blackicelabs/medium-8-repos-github-tareas-aburridas-2026-12-04.md
    fact_date: 2026-12-04
    ingest_date: 2026-12-10
    confidence: medium   # listado de opinión; los 9 repos y sus comandos se verificaron en la API y los README de GitHub el 2026-12-10
---

# Carrusel @absa.ai — 8 repos de GitHub para lo aburrido del trabajo

**Estado (2026-12-10):** listo, sin publicar ni fecha fijada.

- **PNG:** `~/Downloads/GitHub 8 repos aburrido - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/github-8-repos-aburrido/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai`, paleta morada original, misma estructura de lista que [[carrusel-github-10-repos]].

*Vida del contenido:* **media**. Las herramientas son maduras, pero los comandos y las versiones cambian rápido
(Browser Use ya cambió de versión entre el artículo y la verificación). Las estrellas son de vida corta.

## Estructura

1 portada "¿No sabes programar? *No hace falta.*" · 2 el problema (PDF revuelto, volver a ver una llamada,
datos web a mano) + Python 3.10 · 3 documentos (MarkItDown, Docling) · 4 en tu laptop (Ollama,
faster-whisper) · 5 la web (yt-dlp, Scrapling) · 6 agentes (Browser Use, Skills de Anthropic) · 7 combínalos
(3 cadenas) · 8 la lista de los 8 + Stirling-PDF de extra · 9 cierre "¿Cuál te ahorra más horas?" con el
comando de MarkItDown de ejemplo. Cada repo lleva su ruta y su "pero" (servicios en línea, copyright,
términos de los sitios, costo de los modelos en la nube, skills solo educativas).

## Verificación (API y README de GitHub, 2026-12-10)

Los 9 existen, están activos y son open source (Stirling-PDF es open-core). Estrellas el 2026-12-10:
yt-dlp 214K, anthropics/skills 207K, markitdown 201K, ollama 190K, browser-use 123K, Scrapling 109K,
Stirling-PDF 99K, docling 72K, faster-whisper 27K.
**Corrección al artículo:** Browser Use ahora pide fijar `browser-use==1.0.12`, no `1.0.6`. No se usó en las
slides (no lleva comando), pero queda anotado. Su README confirma que la librería es gratis y la inferencia y
la nube se cobran aparte; con Ollama local no hay costo. No se cita el artículo ni al autor (regla de
atribución del canal).

## Caption

```
8 repos de GitHub que hacen por ti la parte aburrida del trabajo 🤯 PDFs a texto, juntas transcritas, páginas web guardadas y una IA que da los clics. Todos gratis. Guárdalo 📌 ¿Cuál te ahorra más horas? 👇

#github #opensource #ia
```

## Por qué importa para medir

Es el segundo carrusel de lista de repos de GitHub, con la misma plantilla y la misma estructura que
[[carrusel-github-10-repos]]. Cambia el tema (productividad en el trabajo en vez de "cosas geniales"), así
que comparar los dos dice algo sobre qué ángulo de lista engancha más. Tampoco tiene noticia detrás.
Contexto: [[estrategia-contenido-absadev]].

## Pendiente

- [ ] Fecha de publicación.
- [ ] Correr una vez el comando de MarkItDown de la slide 9 antes de publicar.
- [ ] Captura de resultados (TikTok, Instagram, YouTube Posts) en `raw/blackicelabs/`, y si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-github-10-repos]] · [[carrusel-skills-no-agentes]]
