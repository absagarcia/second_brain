---
title: "Carrusel @absa.ai — iOS 27.3: Siri por fin hace cosas"
type: entity
domain: [blackicelabs]
created: 2026-12-17
updated: 2026-12-22
sources:
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones y Estadísticas → Publicaciones)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/absadev-yt-report-2026-12-22.txt (YouTube Analytics API v2, ventana 2026-11-22 → 2026-12-19)
    fact_date: 2026-12-19
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/medium-ios-27-3-17-novedades-2026-12-15.pdf
    fact_date: 2026-12-15   # "1 day ago" en el PDF; iOS 27.3 salió el 2026-12-14
    ingest_date: 2026-12-17
    confidence: medium      # reseña práctica con capturas propias del autor; Medium, con enlaces de afiliado
  - path: conversation (búsqueda web del 2026-12-17: notas de versión de Apple, MacRumors, 9to5Mac)
    fact_date: 2026-12-14
    ingest_date: 2026-12-17
    confidence: medium      # confirma el límite diario de Siri AI, las 1,000 cosas por petición y la app Salud
  - path: conversation (búsqueda web del 2026-12-17: support.apple.com/127901 y cobertura)
    fact_date: 2026-12-14
    ingest_date: 2026-12-17
    confidence: high        # página de soporte de Apple: multiplicadores de iCloud+ para Siri AI
---

# Carrusel @absa.ai — iOS 27.3: Siri por fin hace cosas

**Estado (2026-12-17):** listo. **Se publica el 2026-12-18 en redes sociales** (según el usuario).

- **PNG:** `~/Downloads/iOS 27.3 - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/ios-27-3/carrusel.html` (fuera de git).
- **Diseño:** estructura de la plantilla de la skill `carrusel-absa-ai`, con **paleta y estilo Apple que pidió el
  usuario**: fondo #F5F5F7, texto #1D1D1F, azul #0071E3, tarjetas blancas con sombra, títulos en Inter y el
  remate en el degradado tipo Apple Intelligence (azul → morado → rosa → naranja). Sin el marco de color.

*Vida del contenido:* **corta.** Es una noticia de versión: en semanas llega iOS 27.4 y los requisitos o
límites pueden cambiar.

## Estructura

1 portada "iOS 27.3 ya salió. *Siri por fin hace cosas.*" · 2 la app Salud regresó y en español (Insights,
Longevidad/edad de salud, pruebas en casa con la cámara) · 3 Siri AI dentro de 14 apps, con 3 frases de
ejemplo · 4 hasta 1,000 cosas por petición + lee la página completa en Safari · 5 la letra chiquita: límite
diario, más iCloud+ = más Siri (2x/5x/10x/20x) · 6 Safari: modo oscuro adaptable y Global Privacy Control ·
7 detalles diarios (Calendario, StandBy, VPN en Centro de Control, app TV) · 8 cómo instalar + requisitos
(iPhone 11+ / iPhone 15 Pro+) · 9 "Más iCloud, más Siri. ¿Te parece justo?" + apple.com/ios.

Se dejaron fuera las novedades que piden hardware o suscripción que la audiencia probablemente no tiene
(iPhone Duo, pestañas verticales, Selfie Sing, Fitness+, Freeform con IA). Ese recorte lo decidió Claude.

## Verificación (2026-12-17)

- Notas de versión de Apple / MacRumors / 9to5Mac: límite diario de uso en Siri AI con más acceso en iCloud+,
  hasta 1,000 correos/mensajes/fotos/archivos por petición, Salud con Insights · Longevidad · Browse que pide
  iPhone con Apple Intelligence, Safari con modo oscuro adaptable.
- Multiplicadores de iCloud+: **confirmados el 2026-12-17** con la página de soporte de Apple
  (support.apple.com/127901) y cobertura (Macworld, 9to5Mac): 200 GB hasta 2x, 2 TB 5x, 6 TB 10x y 12 TB 20x
  del límite estándar (el estándar es el de 5 GB gratis y el de 50 GB). Primero se usa el límite de cada
  dispositivo y luego una bolsa compartida en la cuenta o en la familia. El acceso extra no aplica en la UE,
  el Reino Unido, Brasil ni Corea del Sur (México sí lo tiene).
- ⚠️ "Global Privacy Control viene apagado" era solo en el iPhone del autor; en la slide quedó "revisa que
  esté prendido".
- No se cita el artículo ni al autor (regla de atribución del canal).

## Caption

```
iOS 27.3 ya salió 🤯 Siri por fin hace cosas dentro de tus apps… pero ahora tiene límite diario. Salud nueva en español, Safari en modo oscuro para todo y cómo instalarla. Guárdalo 📌 ¿Pagarías más iCloud por más Siri? 👇

#iOS #iPhone #ia
```

## Por qué importa para medir

Rompe la fórmula de AWS en **tres cosas a la vez**: el tema es una **noticia de producto** (no herramienta
oficial, gratis y open source), la audiencia es **usuario de iPhone, no dev**, y la **paleta es nueva**
(Apple). Si funciona, no se va a poder separar qué lo causó. Además es alcance prestado casi seguro: vive de
la novedad de la actualización, así que conviene publicarlo pronto.

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el viernes 2026-12-18** según lo planeado (ID `Ugkxghfdq1MdqTg3X_XYrvKD2_f939n_3rVp`).
- **Primeras cifras (3 días, ventana incompleta):** **5,718 impresiones** (Studio al 21-dic), **1,398 vistas** (API al 19-dic), **33 me gusta** (0.4% tasa) y **0 comentarios**. Reevaluar a los 7 días (~25-dic).

## Pendiente

- [ ] A los 7 días (~25-dic): datos asentados de YouTube Posts, TikTok e Instagram y anotar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-ios-2030]] · [[carrusel-app-ios-10k]]
