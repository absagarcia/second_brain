---
title: "Carrusel @absa.ai — App de iOS de $10K al mes"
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
  - path: raw/blackicelabs/medium-app-ios-10k-2027-2026-11-17.md
    fact_date: 2026-11-17
    ingest_date: 2026-12-03
    confidence: low      # opinión de un dev que aún no llega a los $10K ni conoce su retención
  - path: conversation (el usuario pide el carrusel el 2026-12-02 y fija la publicación el 2026-12-03)
    fact_date: 2026-12-03
    ingest_date: 2026-12-03
    confidence: high
---

# Carrusel @absa.ai — App de iOS de $10K al mes

**Estado (2026-12-03):** listo. **El usuario fijó la publicación para el jueves 4-dic-2026.**

- **PNG:** `~/Downloads/App iOS 10K - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/ios-app-10k/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai` con la paleta morada original, la misma de
  [[carrusel-mcp-nuevos]].

*Vida del contenido:* **mixta**. La cuenta (15% del Small Business Program, $6.99) y los nombres del stack
(Swift 6, SwiftData) cambian con Apple. Las ideas de fondo duran más: un problema aburrido bien resuelto,
ASO, rendimiento y retención.

## Estructura

1 portada "¿$10K al mes con una app? *Hazla aburrida.*" · 2 la cuenta · 3 el problema (agregar funciones
en vez de valor) · 4 la idea (apps aburridas, prueba de la frase) · 5 el stack (SwiftUI, SwiftData,
Swift 6, async/await) · 6 en código (`@Model`, `@MainActor @Observable`) · 7 lo que vende (ASO,
rendimiento, MVVM, Instruments) · 8 pruébalo (prompt para el agente y 3 cosas que medir) · 9 cierre
"¿Qué problema aburrido resolverías?".

## Qué se ajustó del artículo

- **La cuenta es nuestra.** El artículo dice "1700 users" sin aclarar si es suscripción o pago único. En la
  slide quedó $10,000 ÷ $5.94 ≈ 1,700 **pagos al mes**, sin impuestos, con la aclaración de que con pago
  único son 1,700 compradores nuevos cada mes.
- El 15% es el Small Business Program de Apple (menos de $1M al año). No se volvió a revisar contra la doc
  oficial el 2026-12-02; se recomendó revisarla antes de publicar.
- Se quitó "iOS 18" (desactualizado) y no se prometen resultados: el autor gana "menos que una buena
  comida al mes" y no conoce su retención, así que el carrusel se presenta como plan, no como caso de éxito.
- No se cita el artículo (regla de atribución del canal).

## Caption

```
¿$10K al mes con una app de iOS? 🤯 La cuenta real, el stack que usaría hoy (SwiftUI + SwiftData + Swift 6) y lo que de verdad vende. Spoiler: que sea aburrida. Guárdalo 📌 ¿Por qué app pagarías hoy? 👇

#ios #swiftui #indiehacker
```

## Por qué importa para medir

Es el primer carrusel **de opinión** sobre un tema (no una herramienta oficial, gratis y open source como
el de AWS). Cambian el tema y el tipo de gancho a la vez, así que un resultado distinto no se puede atribuir
a uno solo de los dos. Se compara contra [[carrusel-claude-code-27-trucos]], [[carrusel-mcp-nuevos]] y el
resto en [[estrategia-contenido-absadev]].

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el viernes 2026-12-04** (ID `UgkxPAvZmNkWboTubtdPCCCc2WQc1XWYAJCH`), un día después de [[carrusel-ios-2030]].
- **Métricas (Studio 24-nov → 21-dic + API 22-nov → 19-dic):** **914 impresiones**, **262 vistas** (API), **17 me gusta** (**1.1% tasa de like**, alta pese al alcance bajo) y **0 comentarios**. Quedó muy por debajo de `iOS 2030` en distribución.

## Pendiente

- [x] Publicado el 2026-12-04 y resultados de YouTube Posts capturados.
- [ ] Datos de TikTok/Instagram y confirmar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-claude-code-27-trucos]]
