---
name: publicar-video
description: Paquete de publicación en español para TikTok, YouTube Shorts e Instagram (título, caption, hashtags, comentario fijado, subtítulos) y revisión de búsqueda del video. Úsala cuando el usuario pida descripción, caption, título, hashtags, SEO, posicionar o publicar un video, o hable de llegar a 10K. Dice cuáles skills de terceros leer y qué ignorar de ellas.
---

# Publicar un video

> Copia del skill de `/Volumes/DATA/video-agent-lab` (2026-12-21), donde se editan los videos. Los cambios no se pasan solos de un repo al otro. Antes de recomendar temas, lee `wiki/concepts/estrategia-contenido-absadev.md`.

Canal: Absadev (dev en español de México, tono directo). Metas: 10K en YouTube y en TikTok.

## Orden

1. **Frase de búsqueda.** Una por video. Sale del autocompletado de YouTube y Google (`suggestqueries.google.com/complete/search?client=firefox&hl=es&gl=mx&ds=yt&q=...`; sin `ds=yt` es Google). Nunca inventar volúmenes. Guía: `social-seo/references/keyword-research-and-technique.md`.
2. **Triple mención, antes del render final:** la frase dicha, en pantalla y al inicio del caption. Si la voz tarda en decirla, el texto en pantalla la pone desde el primer cuadro.
3. **Textos por plataforma** (no pegar el mismo en las tres):
   - TikTok: `tiktok-growth`, `caption-writer`. Frase de búsqueda primero, algo fácil de contestar al final.
   - YouTube Shorts: `youtube-publishing-and-metadata`, `youtube-shorts`. Frase en los primeros 40 caracteres del título; descripción natural; subir el .srt.
   - Instagram: `ig-caption-writer`, `instagram-seo`. Gancho y frase en los primeros 125 caracteres; texto alternativo; sin marca de agua de TikTok.
4. **Hashtags:** 3 a 5, exactos. `ig-hashtag-strategist`. El tamaño de cada uno se verifica en la app; aquí no se puede.
5. **Comentario fijado:** una pregunta que conteste cualquiera, no solo quien ya sabe.
6. Si el video vive en video-agent-lab, guardar todo en su `notas.md`, "Paquete de publicación".
7. **¿Sirve también como publicación de imágenes?** Entre el 21-nov y el 18-dic de 2026 las publicaciones dieron 341,540 vistas en YouTube y los Shorts 4,909. El carrusel se hace con `carrusel-absa-ai` (plantilla visual fija; el caption, hashtags, SEO y comentario fijado se generan por defecto con las skills de este flujo por plataforma). `carousel-writer`, `hook-writer` y `tiktok-photo-mode` sirven para revisar el gancho y el orden.

## Qué ignorar de las skills de terceros

- Publicar o medir con WoopSocial, Publora, Apify o DataForSEO: son servicios externos de paga o con cuenta. Publica el usuario.
- "Más de 15 hashtags y YouTube los ignora" (claude-youtube): la ayuda oficial dice 60.
- Cifras de algoritmo sin fuente (75% viewed, 70% completion, "13 o 60 segundos"): orientan, no se citan como hechos.
- Los datos del canal salen de `youtube-analytics`, no de suposiciones.
- Regla de la casa sobre todas: nada de "te leo en los comentarios", y no se inventan cifras ni resultados.
