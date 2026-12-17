---
title: "Carrusel @absa.ai — ¿Flutter está muerto? Ni cerca."
type: entity
domain: [blackicelabs, swe]
created: 2026-12-17
updated: 2026-12-17
sources:
  - path: raw/blackicelabs/medium-why-i-keep-choosing-flutter-2026-12-08.pdf
    fact_date: 2026-12-08
    ingest_date: 2026-12-17
    confidence: medium   # opinión de un dev con experiencia (6 años en Android nativo); sin cifras, pero sus afirmaciones técnicas (Impeller por defecto, Dart 3, platform channels, Pigeon) son verificables en la doc oficial de Flutter
---

# Carrusel @absa.ai — ¿Flutter está muerto? Ni cerca.

**Estado (2026-12-17):** listo, sin publicar ni fecha fijada.

- **PNG:** `~/Downloads/Flutter sigo eligiendo - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/flutter-sigo-eligiendo/carrusel.html` (fuera de git).
- **Diseño:** estructura fija de la skill `carrusel-absa-ai`, pero **con la paleta de Claude Code** (fondo
  #1a1b1d, acento terracota #d97757, texto crema) y la mascota pixel naranja en la portada, en vez de los
  círculos. La pidió el usuario a partir de una captura de la pantalla de inicio de Claude Code.

*Vida del contenido:* **mixta.** Que Impeller sea el motor por defecto o qué gestor de estado se recomiende
son datos de vida corta. El criterio de decisión (Flutter si la app es de marca propia y vive de APIs; nativo
si vive de funciones del teléfono) es de vida larga.

## Ángulo

Viene de un artículo de opinión ("Why I keep choosing Flutter despite Native being 'Better.'", Medium,
2026-12-08): un dev con 6 años de Android nativo explica por qué sigue empezando sus apps en Flutter. No se
cita al autor (regla de atribución del canal). Se simplificó para una audiencia no dev: el ejemplo de sealed
classes se volvió "si olvidas un caso, no compila" y el código del platform channel se dejó en dos líneas.

**Relación con [[carrusel-flutter-vs-nativo]]:** ya hay un carrusel "Flutter vs Nativo" del 2026-12-07
(`media/carruseles/flutter-vs-nativo/`, sin página en el wiki), con un ángulo de "cuenta de tokens" para
quien programa solo con Claude. Este repite el tema con otro gancho ("¿está muerto?") y otra paleta. Si se
publican los dos, cambian a la vez tema, gancho y paleta, así que no se pueden comparar limpio.

## Estructura

1 portada "¿Flutter está muerto? *Ni cerca.*" + mascota · 2 dos teléfonos, dos de todo · 3 pinta sus propios
botones (otras vs Flutter) · 4 lo que cambió: Impeller, hot reload, Dart 3 · 5 cuándo sí y cuándo no (+ React
Native si el equipo ya sabe React) · 6 platform channel + Pigeon · 7 puntos débiles: peso, novedades tardías,
web sin SEO, demasiadas opciones de estado (Riverpod / BLoC) · 8 prompt para el agente · 9 cierre + doc oficial
de platform channels.

## Caption

```
¿Flutter está muerto? 🤯 En X lo entierran cada semana, pero sigue siendo la forma más rápida de tener tu app en iPhone y Android. Cuándo sí, cuándo no y sus puntos débiles. Guárdalo 📌 ¿Flutter muerto o más vivo que nunca? 👇

#flutter #programacion #ia
```

## Pendiente

- [ ] Decidir si se publica este, el del 7-dic o los dos (y en qué orden).
- [ ] Fecha de publicación y captura de resultados en `raw/blackicelabs/`, anotando si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-rust-go-cpp]] · [[fitexe]]
