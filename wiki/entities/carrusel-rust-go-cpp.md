---
title: "Carrusel @absa.ai — ¿Solo sobreviven Rust, Go y C++?"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-10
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
  - path: raw/blackicelabs/absadev-youtube-posts-2026-12-21.txt (YouTube Analytics API v2, 21-nov → 18-dic)
    fact_date: 2026-12-18
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/youtube-ask-studio-28d-2026-12-22.md (Ask Studio / Gemini, 28d al 21-dic)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: low
  - path: raw/blackicelabs/medium-only-rust-go-cpp-survive-2026-12-05.md
    fact_date: 2026-12-05
    ingest_date: 2026-12-10
    confidence: low      # artículo de opinión deliberadamente provocador, sin fuentes; varias afirmaciones no verificadas
  - path: conversation (búsqueda web del 2026-12-10 para contrastar la tesis con datos)
    fact_date: 2026-12-10
    ingest_date: 2026-12-10
    confidence: medium   # Octoverse 2025 y el blog de Google vienen de la fuente oficial; las cifras de Stack Overflow 2026 vienen de cobertura secundaria
---

# Carrusel @absa.ai — ¿Solo sobreviven Rust, Go y C++?

**Estado (2026-12-10):** listo, sin publicar ni fecha fijada.

- **PNG:** `~/Downloads/Rust Go C++ - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/rust-go-cpp/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai`, paleta morada original. Partió del HTML de
  "Front-end 2027", que también contrastaba una opinión con datos.

*Vida del contenido:* **mixta.** Las cifras (encuestas, % de vulnerabilidades) son de vida corta y se
actualizan cada año. La idea de fondo (la IA cambia qué lenguaje conviene, pero el ecosistema, la revisión y
el costo de reescribir no desaparecen) es de vida larga.

## Ángulo

El artículo dice que la IA vuelve innecesarios los lenguajes "fáciles" (Python, JS/TS, PHP, Ruby, Java, C#,
Kotlin, Swift) y SQL, y que solo quedan Rust, Go y C++. **Se decidió no repetir la tesis como hecho**, sino
presentarla como debate: la tesis, lo que sí es cierto y lo que dicen los datos. Ese ángulo lo eligió Claude
sin preguntar; si el usuario quiere la versión puramente polémica, se cambia.

**Afirmaciones del artículo que no se usaron** porque no se verificaron y suenan dudosas: "Laravel Rust" y
"Next.js Go" como migraciones reales, "DHH se pasó a Rust", la vulnerabilidad "PHP2Shell", el "10% del
rendimiento" de Node y "nadie elige Ruby o Rust para proyectos nuevos" (que además se contradice con la tesis).

## Estructura

1 portada "¿Solo sobreviven Rust, Go y C++? *Hay quien dice que sí.*" · 2 la tesis (antes / según la tesis) ·
3 compilado vs interpretado explicado como "traducir el libro o traducir en vivo" · 4 la lista negra (Python
maqueta, JS adorno, Java/C# "nuevo COBOL", SQL "muerto") · 5 lo que sí es cierto: Rust en Android · 6 los
"muertos" son los más usados (Stack Overflow 2026 + TypeScript #1 en GitHub) · 7 lo que se le olvida
(revisión, ecosistema, costo de reescribir) · 8 qué aprender hoy + prompt "¿qué gano y qué pierdo si lo
reescribo en Go?" · 9 "¿Exageración o futuro?" + "¿qué lenguaje salvarías?".

## Verificación (2026-12-10)

- **GitHub Octoverse 2025** (blog oficial, 2025-10-28): TypeScript pasó a Python y JavaScript en agosto de
  2025 como el lenguaje con más contribuidores en GitHub; GitHub lo atribuye en parte a la programación con IA.
  Contradice directamente "TypeScript nunca estuvo vivo".
- **Stack Overflow Developer Survey 2026** (publicada 2026-10-06, ~30,903 respuestas): JavaScript 62%, SQL,
  HTML/CSS y Python 58% cada uno. ⚠️ Cifras tomadas de cobertura secundaria, no de la página de resultados;
  conviene confirmarlas en survey.stackoverflow.co/2026 antes de publicar. Contradice "SQL está muerto".
- **Google Security Blog, "Rust in Android: move fast and fix things"** (2025-11-13): en 2025 los errores de
  memoria bajaron de 20% del total de vulnerabilidades de Android por primera vez, y Rust tiene ~1000× menos
  densidad de vulnerabilidades de memoria que el C/C++ de Android. Es la parte de la tesis que sí se sostiene.
- No se cita el artículo ni al autor (regla de atribución del canal).

## Caption

```
¿Solo van a sobrevivir Rust, Go y C++? 🤯 Hay quien dice que la IA va a enterrar a Python, JavaScript, Java y SQL. Revisamos la tesis contra los datos: qué sí es cierto y qué no. Guárdalo 📌 ¿Qué lenguaje salvarías? 👇

#rust #programacion #ia
```

## Por qué importa para medir

Es otro carrusel de **opinión/debate** (como [[carrusel-ios-2030]] y [[carrusel-app-ios-10k]]), no de
herramienta oficial y gratis, pero **con la paleta morada original**, así que solo cambia el tipo de tema
respecto a la fórmula de AWS. El gancho polémico puede generar comentarios; la audiencia mayoritariamente
no dev puede no reconocer los lenguajes, por eso la slide 3 explica compilado vs interpretado.

## Resultados (2026-12-21 / 2026-12-22 — YouTube Posts)

*Vida de estas cifras: corta.*

- **Ya publicado — fecha confirmada el 2026-12-13** (ID `UgkxelONMX3c-GvEDLeXkKEUroo6T85iifu-`; actualiza el estado "sin publicar" del 10-dic, que se conserva arriba).
- **Métricas en YouTube (API 22-nov → 19-dic + Studio 24-nov → 21-dic):** **21,971 vistas** (API; 21,045 al 18-dic), **18,684 impresiones**, **119 me gusta** (0.4% tasa) y **21 comentarios** — **#1 absoluto en comentarios del canal en la ventana** (la mitad exacta de los 42 comentarios acumulados en los 37 posts del mes). Confirma que el ángulo de debate con datos dispara Activation mucho mejor que las listas de herramientas.
- **Ask Studio / Gemini (22-dic):** lo señala como uno de los 3 temas que detonaron el tráfico en el feed de Shorts y la Búsqueda (+703%), y recomienda grabar una versión en Short/video largo para convertir audiencia nueva en recurrente. Ver [[estrategia-contenido-absadev]].
- Siguen faltando guardados y datos de TikTok/IG.

## Pendiente

- [ ] Confirmar las cifras de Stack Overflow 2026 en la página oficial antes de grabar la versión en video.
- [ ] Datos de TikTok/IG y anotar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-ios-2030]] · [[carrusel-nano-banana-3-devs]]
