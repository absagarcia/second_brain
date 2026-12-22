---
title: "Carrusel @absa.ai — 10 repos de GitHub geniales"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-03
updated: 2026-12-21
sources:
  - path: raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt (YouTube Analytics API v2, ventana 2026-11-21 → 2026-12-18)
    fact_date: 2026-12-18
    ingest_date: 2026-12-21
    confidence: high   # API de primera parte; no reporta likes ni comentarios de posts
  - path: raw/blackicelabs/medium-10-repos-github-geniales-2026-11-30.md
    fact_date: 2026-11-30
    ingest_date: 2026-12-03
    confidence: medium   # listado de opinión, pero los 10 repos se verificaron en la API de GitHub el 2026-12-02
  - path: conversation (el usuario pide el carrusel el 2026-12-02 y fija la publicación el 2026-12-03)
    fact_date: 2026-12-03
    ingest_date: 2026-12-03
    confidence: high
---

# Carrusel @absa.ai — 10 repos de GitHub geniales

**Estado (2026-12-03):** listo. **El usuario fijó la publicación para el sábado 5-dic-2026, en las 3 redes**
(TikTok, Instagram y YouTube Posts).

- **PNG:** `~/Downloads/GitHub 10 repos geniales - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/github-10-repos/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai` con la paleta morada original.

*Vida del contenido:* **media**. Los proyectos son maduros (miles de estrellas), pero las rutas cambian: el
artículo ya traía una desactualizada (Sunshine). Las estrellas y el estado de cada repo son de vida corta.

## Estructura (formato lista, como [[carrusel-mcp-nuevos]] y [[carrusel-claude-code-27-trucos]])

1 portada "¿Nunca has usado GitHub? *No hace falta.*" · 2 qué es GitHub y open source · 3 computadoras
(v86, Ventoy) · 4 sin internet (Meshtastic, Kiwix) · 5 rescate y casa (Ruffle, ESPHome) · 6 IA y juegos
(llamafile, Sunshine) · 7 video y nube (LosslessCut, rclone) · 8 la lista de los 10 · 9 cierre "¿Cuál vas a
probar?". Cada repo lleva su ruta de GitHub y el aviso que da el propio artículo (radios LoRa, RAM, cortes
por keyframe, compatibilidad de Flash).

## Verificación (API de GitHub, 2026-12-02)

Los 10 existen, están activos (ninguno archivado) y son open source. **Corrección al artículo:** Sunshine
ya no está en `LizardByte/Sunshine`, se mudó a `SunshineStream/Sunshine`; la slide lleva la ruta nueva.
No se cita el artículo ni al autor (regla de atribución del canal).

## Caption

```
10 repos de GitHub que son pura genialidad 🤯 Una PC dentro de tu navegador, Wikipedia sin internet, mensajes sin señal y 7 más. Todos gratis y open source. Guárdalo 📌 ¿Cuál vas a probar primero? 👇

#github #opensource #ia
```

## Por qué importa para medir

Es un carrusel **sin noticia detrás**: herramientas viejas y conocidas, no un lanzamiento. Si rinde parecido
al de AWS, apunta a que funciona el formato y no la novedad (el riesgo de "alcance prestado" de la skill).
Pero también cambia la estructura (lista en vez de una herramienta con instalación), así que no es una
comparación limpia. Es la primera vez que se publica el mismo día en las 3 redes con fecha fijada de antemano.
Contexto: [[estrategia-contenido-absadev]].

## Resultado en YouTube Posts (2026-12-21) — ⚠️ dato de vida corta

**89,841 vistas** al 18-dic, el post más visto de los 31 de la ventana. Sin likes, guardados ni comentarios: la API no los da para posts. Comparación en [[estrategia-contenido-absadev]].

## Pendiente

- [ ] Publicar el sábado 5-dic-2026 en TikTok, Instagram y YouTube Posts.
- [ ] Captura de resultados (TikTok: vistas, guardados, shares, seguidores; Instagram; YouTube: likes e
  impresiones) en `raw/blackicelabs/`, y si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-mcp-nuevos]] · [[carrusel-app-ios-10k]]
