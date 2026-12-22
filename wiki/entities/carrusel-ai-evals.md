---
title: "Carrusel @absa.ai — ¿No sabes nada de evals? No hace falta."
type: entity
domain: [blackicelabs, swe]
created: 2026-12-17
updated: 2026-12-22
sources:
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones y Estadísticas → Publicaciones)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/medium-ai-evals-full-course-2026-12-06.pdf
    fact_date: 2026-12-06
    ingest_date: 2026-12-17
    confidence: medium   # guía larga (43 min) que dice basarse en 40+ fuentes y cita libros y papers; sin revisión por pares; algunos datos (p. ej. "más de la mitad de las vacantes de AI engineer piden evaluación") vienen de un análisis que no se identifica
  - path: conversation (búsqueda web del 2026-12-17 sobre qué hace que la gente guarde un carrusel)
    fact_date: 2026-12-17
    ingest_date: 2026-12-17
    confidence: low      # blogs de marketing y de vendedores de plantillas; Instagram no publica los pesos de su algoritmo
---

# Carrusel @absa.ai — ¿No sabes nada de evals? No hace falta.

**Estado (2026-12-17):** listo. **Publicación fijada: 18-dic-2026** (el usuario dijo "sábado 18", pero el 18 cae en viernes; falta confirmar el día). Lo acompaña la [[serie-evals]] de 5 shorts, que apunta a este carrusel como el material para guardar.

- **PNG:** `~/Downloads/AI Evals - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/ai-evals/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai`, **paleta morada original** (no la terracota de Claude
  Code de [[carrusel-flutter-sigo-eligiendo]]).

*Vida del contenido:* **larga en su mayoría.** El método (leer trazas, definir fallas, automatizar de lo
barato a lo caro, validar al juez contra personas) es un patrón. Lo de vida corta: las herramientas
nombradas (Arize Phoenix, Langfuse) y el "2027" del gancho.

## Pedido y ángulo

El usuario pidió un carrusel "donde la gente sí o sí guarde la información", y que se investigara qué hace
que la gente guarde. La búsqueda (fuentes de confianza baja) coincide en tres cosas, y se aplicaron así:

1. **Lo que se guarda es material de referencia**: listas, frameworks, comparaciones. Por eso el carrusel es
   una chuleta: la slide 5 es una tabla de "qué examen usar según la tarea" y la slide 7 es un checklist de
   7 pasos con el título "Guarda este checklist".
2. **La prueba de la captura**: cada slide tiene que servir sola si alguien le toma captura. Por eso cada
   slide trae su título completo y no depende de la anterior.
3. **Pedir el guardado explícitamente**: la portada promete el checklist de la slide 7 y el cierre repite
   "Guárdalo".

A diferencia de la fórmula de AWS, **no es una herramienta oficial con comandos**, sino un concepto. Se
mantuvo el gancho "¿No sabes nada de X? No hace falta." y la estructura de 9 slides, pero las slides 4–7
cambian de función (ciclo, tabla, escalera de costo y checklist en vez de kit, compatibilidad e instalación).
Esa adaptación la decidió Claude sin preguntar.

## Estructura

1 portada "¿No sabes nada de evals? *No hace falta.*" + píldora al checklist · 2 por qué falla en silencio
(muchas respuestas correctas, busca mal y aun así responde bonito, no repetible ni con temperatura 0) ·
3 qué es un eval: un examen que repites (sin / con) · 4 el ciclo: observa, define, automatiza, mejora ·
5 qué examen usar: respuesta exacta, abierta, subjetiva o un agente · 6 del más barato al más caro
("código donde puedas, jueces donde los necesites") · 7 el checklist de 7 pasos · 8 prompt para que el
agente haga el análisis de errores ("lo que no se delega: decidir qué es *bien*") · 9 "¿Mides tu IA… o
cruzas los dedos?" + Arize Phoenix y Langfuse.

**Qué se dejó fuera** del artículo (por densidad o por ser para devs avanzados): kappa de Cohen, McNemar,
métricas de retrieval (MRR, nDCG), TPR/TNR, sesgos del juez, MAST para multiagentes, CI y guardrails. Si
el carrusel funciona, cualquiera de esos da para una segunda parte ("los 4 sesgos del juez IA" es el más
visual).

No se cita a la autora ni a los libros como origen (regla de atribución del canal).

## Relación con otras páginas

El usuario ya se topó con evals en el trabajo: Daniel propuso calibrar su skill con evals contra 3 PRs ya
revisados (ver [[prs-a-la-primera]] y [[daniel]]). Si eso se corre, da una línea propia para la slide 8; no
se puso porque no consta que se haya hecho.

## Caption

```
¿No sabes nada de evals? No hace falta 🤯 La habilidad de IA que más van a pedir en 2027, en 9 slides: por qué tu app con IA falla en silencio, qué examen usar y el checklist completo. Guárdalo 📌 ¿Qué app con IA quieres evaluar? 👇

#ia #inteligenciaartificial #ClaudeCode
```

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el domingo 2026-12-20** (no el 18-dic planeado arriba; ID `Ugkx-QlBAdCak1Mz5MtNMxNgOTlMK7E0GMGF`).
- **Primeras cifras (al 21-dic, ventana incompleta):** **2,850 impresiones**, **35 me gusta** (0.8% tasa de like en Modo Avanzado) y **0 comentarios**. Reevaluar a los 7 días (~27-dic). Nota: en Studio existe además un post anterior sobre evals (*"¿Tu agente mejoró o solo se siente mejor?"*, 3,664 impr., 35 likes).

## Pendiente

- A los 7 días (~27-dic), registrar guardados, shares, vistas y seguidores nuevos (TikTok) y likes/impresiones asentados (YouTube Posts). Anotar si hubo promoción pagada.
- Es el primer carrusel pensado explícitamente para guardados: compararlo en **guardados / vistas** contra
  los de herramienta.
