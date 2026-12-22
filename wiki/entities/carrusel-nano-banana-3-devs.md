---
title: "Carrusel @absa.ai — Nano Banana 3 para los assets de tu app"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-10
updated: 2026-12-22
sources:
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones y Estadísticas → Publicaciones)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/medium-nano-banana-3-product-designers-2026-12-09.md
    fact_date: 2026-12-09
    ingest_date: 2026-12-10
    confidence: medium   # artículo de opinión para diseñadores; el modelo, la CLI, la skill y los precios se verificaron en la doc oficial el 2026-12-10
---

# Carrusel @absa.ai — Nano Banana 3 para los assets de tu app

**Estado (2026-12-10):** listo, sin publicar ni fecha fijada.

- **PNG:** `~/Downloads/Nano Banana 3 Devs - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/nano-banana-3-devs/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai`, con la paleta morada original.

*Vida del contenido:* **corta a media**. Es una novedad (el modelo salió el 2026-12-08), y los precios, el ID
del modelo y los comandos de una CLI en beta pueden cambiar pronto.

## Ángulo

El artículo original es para **product designers** (storyboards de UX, pósters). El usuario pidió reenfocarlo
a **developers y los assets de sus apps**. Se quedó con lo que le sirve a quien programa: transparencia
nativa, capas, SVG editable, consistencia de marca y la integración con Claude Code (empty state del inbox).
Se quitaron los storyboards de UX y el póster con logo.

⚠️ **Cambian dos variables a la vez:** la audiencia (devs, no principiantes no-dev como pide la skill) y el
gancho ("¿No sabes diseñar?"). Al comparar con otros carruseles, este no es una prueba limpia de la plantilla.
Además es una novedad, con el riesgo de alcance prestado.

## Estructura

1 portada "¿No sabes diseñar? *No hace falta.*" · 2 el problema (la app se ve de plantilla: stock, quitar
fondos, estilos distintos, empty state vacío) · 3 "De generar a editar" (antes JPG plano / ahora PNG
transparente, capas, SVG) · 4 el kit: Nano Banana 3 + su CLI, con chips Oficial / Open source (la CLI y la
skill) / **De pago** · 5 qué gana tu app (transparencia, 3–6 capas, SVG editable, hasta 14 referencias) ·
6 desde Claude Code, con el aviso de la API key fuera del chat y de CLAUDE.md · 7 instalación (curl de la
CLI, `export GEMINI_API_KEY`, `gemini-api install-skill --agent claude-code`) · 8 prompt del empty state ·
9 cierre "¿Qué pantalla de tu app se ve más genérica?" + repo de la CLI.

## Verificación (doc oficial, 2026-12-10)

- **Modelo:** `gemini-nano-banana-3`. Blog de Google del 2026-12-08: "rolling out globally". Lo pueden usar
  devs en la Gemini API (**paid tier**), AI Studio y Antigravity.
- **Capacidades confirmadas:** PNG RGBA transparente (`background: transparent`), descomposición en 3 a 6
  capas, SVG por capas con `<text>` editable, edición con máscara, hasta 14 imágenes de referencia, salida en
  1K/2K/4K/8K (nativa en 1K y 2K, 4K y 8K por upscale). Todas las imágenes llevan SynthID y C2PA.
- **Precio:** sin free tier. $0.0336 por imagen 1K, $0.0504 en 2K, $0.113 en 4K y $0.3402 en 8K (la mitad en batch).
  **Corrección al ángulo del canal:** la skill pide "oficial, gratis y open source", pero el modelo no es
  gratis. Por eso el chip dice "De pago ~$0.03 por imagen" y "Open source" aplica solo a la CLI y la skill
  (Apache-2.0).
- **CLI:** `google-gemini/gemini-api-cli` (Google LLC, Apache-2.0, **beta/experimental**). El instalador por
  curl existe. El comando es `gemini-api` y su modelo de imagen por defecto es `gemini-nano-banana-3`.
- **Skill:** el artículo usa `npx skills add google-gemini/gemini-skills --skill gemini-api-cli`. El README
  de gemini-skills muestra ese patrón con otra skill, pero no imprime ese comando exacto. En la slide se usó
  `gemini-api install-skill --agent claude-code`, que sí aparece en el README de la CLI. El README de
  gemini-skills dice "not an officially supported Google product".
- No se cita el artículo ni al autor (regla de atribución del canal).

## Caption

```
Tu app funciona, pero se ve de plantilla 🤯 Nano Banana 3, el nuevo modelo de imágenes de Google, le hace a tu agente los assets: PNG con fondo transparente, capas y SVG editable. Claude Code + la CLI oficial gemini-api. La CLI es open source; el modelo cuesta ~$0.03 por imagen. Guárdalo 📌 ¿Qué pantalla de tu app se ve más genérica? 👇

#nanobanana #ClaudeCode #ia
```

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el sábado 2026-12-19** (ID `UgkxbJjXBf4Em-7cDWeei48FFJtzHeIhUOqc`).
- **Primeras cifras (al 21-dic, ventana incompleta de ~2 días):** **2,651 impresiones**, **41 me gusta** (35 en Modo Avanzado al 21-dic, **0.8% tasa de like**) y **0 comentarios**. Reevaluar a los 7 días (~26-dic).

## Pendiente

- [x] Fecha de publicación confirmada: 2026-12-19.
- [ ] A los 7 días (~26-dic): capturar resultados asentados en YouTube Posts, TikTok e Instagram y anotar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-skills-no-agentes]] · [[carrusel-github-8-repos-aburrido]]
