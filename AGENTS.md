# Reglas del workspace — Absalon's Second Brain

Lee y sigue siempre [CLAUDE.md](CLAUDE.md) para el mantenimiento del wiki (`raw/`, `wiki/`, dominios, ingest, query, lint e integridad temporal).

## Skills del proyecto

Todas las skills del repositorio viven en `.claude/skills/` y están registradas en `.agents/skills.json`.

## Regla permanente: carruseles y captions

Cada vez que el usuario pida crear un carrusel (o slides para un post de `@absa.ai` / Black Ice Labs):

1. Sigue `.claude/skills/carrusel-absa-ai/SKILL.md` (plantilla visual fija de 9 slides, render con `render.sh` a `~/Downloads/<Tema> - Carrusel-png/` y revisión visual de las 9 PNG con `read_file`).
2. **Inmediatamente después de revisar las 9 PNG, genera siempre el paquete completo de publicación por plataforma usando las skills del repo** (nunca entregues un solo caption genérico ni pegues el mismo texto en todas las redes):
   - **Orden y reglas de la casa:** `publicar-video` (sin "te leo en los comentarios", sin inventar volúmenes ni cifras, ignorando herramientas externas de pago como WoopSocial, Publora, Apify o DataForSEO).
   - **SEO / frase de búsqueda:** `social-seo` + autocompletado real de YouTube y Google MX (`suggestqueries.google.com/complete/search?client=firefox&hl=es&gl=mx&ds=yt&q=...` y sin `ds=yt`).
   - **Instagram:** `ig-caption-writer` + `instagram-seo` + `ig-hashtag-strategist` (gancho + frase de búsqueda en los primeros 125 caracteres, 1 solo CTA, 3–5 hashtags dimensionados por tamaño y texto alternativo coherente con las slides).
   - **TikTok (Photo Mode):** `caption-writer` + `tiktok-photo-mode` + `hashtag-strategy` (frase de búsqueda al inicio, texto breve que complemente las slides, 1 pregunta fácil al final y 3–5 hashtags exactos sin `#fyp`).
   - **YouTube Posts (Comunidad):** `caption-writer` + `social-seo` (gancho + frase de búsqueda en las primeras 2 líneas y 1 pregunta fácil de responder para generar comentarios).
   - **Comentario fijado:** 1 pregunta que pueda contestar cualquiera, no solo quien ya programa (`publicar-video`).
3. Guarda el paquete de publicación en `media/carruseles/<tema-slug>/captions.md` además de mostrarlo en la entrega.
