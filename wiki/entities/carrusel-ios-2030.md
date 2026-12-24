---
title: "Carrusel @absa.ai — iOS en 2030: se va el tecleo, se queda el criterio"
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
  - path: raw/blackicelabs/medium-ios-2030-predicciones-2026-11-10.md
    fact_date: 2026-11-10
    ingest_date: 2026-12-03
    confidence: low      # artículo de opinión en Medium, sin fuentes; las predicciones son eso
  - path: conversation (el usuario pide el carrusel el 2026-12-02 y confirma que se publicó el 2026-12-03)
    fact_date: 2026-12-03
    ingest_date: 2026-12-03
    confidence: high
---

# Carrusel @absa.ai — iOS en 2030

**Estado (2026-12-03):** **publicado hoy en las 3 redes: Instagram, TikTok y YouTube (Posts)**, según el
usuario. Todavía no hay números.

- **PNG:** `~/Downloads/iOS 2030 - Carrusel-png/` (9 slides de 2160×2700).
- **HTML editable:** `media/carruseles/ios-2030/carrusel.html` (fuera de git).
- **Hecho con** la skill `carrusel-absa-ai`, con la estructura fija de 9 slides, pero **con otra paleta**:
  la pidió el usuario a partir del último logo que pasó (amarillo de fondo, rojo para acentos y marco,
  verde para las etiquetas, texto café oscuro). Solo se usaron los colores, sin el logo ni la marca.

*Vida del contenido:* **mixta.** Las predicciones para 2030 son opinión de un solo autor (confianza baja)
y se pueden revisar contra la realidad con el tiempo. El mensaje central ("la IA escribe el borrador; el
criterio, el profiling y los fundamentos siguen siendo tuyos") es de **vida larga**.

## Slides

1. **Portada:** "¿La IA va a acabar con las apps nativas? No. Pero cambia todo." + píldora "Guárdalo: en
   la slide 7 está lo que no va a cambiar".
2. **El problema:** antes una tarde por una pantalla de ajustes, hoy segundos; la duda de si te reemplazan.
3. **Lo que ya cambió:** SwiftUI, Swift 6 (errores de hilos al compilar), Apple Intelligence.
4. **Predicción 1:** los hilos se vuelven invisibles; qué es un `actor` y el código de `ImageCache`.
5. **Predicción 2:** guardar datos se vuelve aburrido; SwiftData `@Model` + `@Query`.
6. **Predicciones 3 y 4:** las apps como Intents, adiós Combine, la IA hace el 80% (el boilerplate).
7. **Lo que no cambia:** el "caso típico" de la capa de red que compila pero bloquea el hilo principal, y
   4 habilidades (por qué va lento, Instruments, memoria y concurrencia, producto y App Store).
8. **Pruébalo:** prompt para que la IA revise qué corre en el hilo principal; tratarla como "un junior rápido".
9. **Cierre:** "Se va el tecleo. Se queda el criterio." + "¿qué parte de tu trabajo ya hace la IA?".

## Decisiones al adaptar el artículo

- **No se cita el artículo ni al autor**, por la regla de atribución del canal.
- Las anécdotas del autor (la pantalla en 40 s y la capa de red) **no se atribuyen al usuario**. Van en
  segunda persona o como "caso típico", porque el usuario programa en Flutter y no confirmó haberlas vivido.
- No hay herramienta oficial que enlazar, así que no hubo verificación contra documentación. El código es
  una versión recortada del que trae el artículo.

## Caption

```
¿La IA va a acabar con las apps nativas? 🤯 No. Pero va a cambiar cómo las haces: 4 predicciones para iOS en 2030 y lo que te sigue haciendo valioso. Guárdalo 📌 ¿Qué parte de tu trabajo ya hace la IA? 👇

#iOS #Swift #ia
```

## Por qué importa para medir

Este carrusel **rompe la fórmula ganadora** del de AWS en dos cosas a la vez: el tema es de **opinión y
predicciones** (no una herramienta oficial, gratis y open source) y la **paleta es nueva** (amarilla en
vez de la oscura de la plantilla). Si el resultado sale distinto a los demás, no se va a poder saber cuál
de los dos lo causó. Es el mismo problema que con [[carrusel-mcp-nuevos]] y con la paleta monocromática de
[[carrusel-claude-code-27-trucos]]. Además es el primer carrusel de iOS/Swift en un canal cuya audiencia es
mayoritariamente no dev.

**Va pegado a otro carrusel de iOS:** [[carrusel-app-ios-10k]] (opinión, paleta morada original) está fijado
para el **jueves 4-dic**, un día después. Son dos carruseles de iOS seguidos, y ese también es de opinión.
Al compararlos, el de mañana sirve de control de paleta: tienen tema parecido y colores distintos. Pero
la audiencia del segundo ya habrá visto el primero, así que la comparación no es limpia.

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el jueves 2026-12-03** (ID `UgkxsjW8QyI7X4TBTatZ12kf6FgdXjhMqUE8`), el mismo día que [[carrusel-skills-no-agentes]].
- **Métricas (Studio 24-nov → 21-dic + API 22-nov → 19-dic):** **14,245 impresiones** (#12 de la ventana), **13,958 vistas** (API), **92 me gusta** (0.2% tasa) y **0 comentarios**. Superó ×15 en impresiones a [[carrusel-app-ios-10k]] (914 impr. el día siguiente con paleta morada), aunque con menor tasa de like.

## Pendiente

- [x] Resultados en YouTube Posts capturados.
- [ ] Datos de TikTok/Instagram y confirmar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-app-ios-10k]] · [[carrusel-mcp-nuevos]] · [[carrusel-claude-code-27-trucos]]
