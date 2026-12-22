---
title: "Carrusel @absa.ai — ¿No sabes qué es un harness? No hace falta. (Harness²)"
type: entity
domain: [blackicelabs, swe]
created: 2026-12-17
updated: 2026-12-22
sources:
  - path: raw/blackicelabs/absadev-youtube-studio-posts-2026-12-22.md (YouTube Studio: Contenido → Publicaciones y Estadísticas → Publicaciones)
    fact_date: 2026-12-21
    ingest_date: 2026-12-22
    confidence: high
  - path: raw/blackicelabs/medium-recursive-agent-harness2-2026-11-15.pdf
    fact_date: 2026-11-15
    ingest_date: 2026-12-17
    confidence: medium   # artículo de Medium que resume un paper real; el título ("10x", "99%") exagera lo que dice el paper
  - path: conversation (búsqueda web del 2026-12-17: arXiv 2610.14224 y el README de google-research/harness2)
    fact_date: 2026-10-09
    ingest_date: 2026-12-17
    confidence: medium   # paper y repo son la fuente primaria, pero las cifras son autorreportadas por los autores y sin réplica independiente
---

# Carrusel @absa.ai — ¿No sabes qué es un harness? No hace falta. (Harness²)

**Estado (2026-12-17):** listo. **Se publica el 2026-12-19** en redes (decisión del usuario), un día después
de [[carrusel-ios-27-3]].

- **PNG:** `~/Downloads/Harness2 - Carrusel-png/` (9 slides, 2160×2700).
- **HTML editable:** `media/carruseles/harness2/carrusel.html` (fuera de git).
- **Diseño:** plantilla de la skill `carrusel-absa-ai`. Se partió del HTML de [[carrusel-skills-no-agentes]],
  así que usa la paleta Premiere × Obsidian (azul marino + lavanda), no la morada original.

*Vida del contenido:* **mixta.** Las cifras de los benchmarks y los requisitos del repo (Linux, Python 3.12,
uv) son de vida corta. La idea de fondo dura más: un agente mejora cambiando su entorno (instrucciones,
herramientas, memoria) y no solo con modelos nuevos, y las lecciones de sus errores se guardan en archivos.

## Qué es Harness² (verificado el 2026-12-17)

- Paper **arXiv 2610.14224**, "Harness²: Recursive Agent Harnessing for an Open World", publicado el
  2026-10-09 por Northwestern University y Google Cloud AI Research. El código está en
  `github.com/google-research/harness2` con licencia Apache 2.0. El README aclara que **no es un producto
  oficial de Google**; por eso el chip de la slide 4 dice "Research" y no "Oficial".
- Mejora el *harness* (instrucciones, herramientas, memoria y orquestación alrededor del modelo) sin tocar los
  pesos. Funciona en dos niveles. **Por tarea:** propone cambios, los prueba en la misma tarea comparando con
  la corrida base, sin necesitar una respuesta correcta, y combina los que sirvieron. **Entre tareas:** un
  "experience reflector" guarda las lecciones en `EXPERIENCE.md`.
- Cifras que reporta el paper: GLM-5 en OpenCode pasa de 64.2 a 75.7 en WorkBuddy-Bench (+11.5); hasta +4.5 en
  JobBench y hasta +11.8 en LAB, el benchmark legal de Harvey. También mejora cuando el mismo modelo
  (p. ej. Claude Opus 5) es el que edita su propio harness. **Ninguna de estas cifras tenía réplica
  independiente** al momento de la búsqueda.
- Costo: cada ronda repite la tarea varias veces. Correr en paralelo baja el tiempo de espera, no el costo
  total.

**Lo que no se usó del artículo:** el "10x" y el "99% Accuracy" del título y la portada, porque el paper no
los respalda, y la figura de 71.75% → 81.36% (Oolong-Synthetic), porque no se encontró en el paper. No se
cita al autor del artículo, por la regla de atribución del canal.

## Estructura

1 portada "¿No sabes qué es un harness? *No hace falta.*" con la píldora "en la slide 8 está el prompt" ·
2 el problema: tu agente repite el error y tú lo corriges a mano · 3 qué es un harness: "el modelo es el
caballo; el harness, la silla y las riendas", con sin harness / con harness · 4 el kit: Harness², con los chips
Research / Apache 2.0 / GitHub · 5 cómo funciona: Propone, Prueba, Combina, Anota · 6 los números (+11.5,
+11.8, +4.5) con el aviso de que no hay réplica · 7 la letra chica: tokens, requisitos y que es investigación ·
8 pruébalo, con el prompt "Revisa qué hiciste mal en esta sesión, explica por qué pasó y guarda la lección en
CLAUDE.md para la próxima" · 9 "¿Tu agente aprende o solo repite?" + el link al repo.

**Desvío de la fórmula de AWS:** **no hay slide de instalación.** Harness² pide Linux, Python 3.12 y uv, y
la audiencia mayoritaria no programa. En su lugar va "La letra chica", y la slide 8 aplica la idea a mano con
un prompt. Claude tomó esa decisión sin preguntar y se avisó al entregar.

## Caption

```
Tu agente de IA puede aprender de sus errores 🤯 Google publicó Harness²: la IA mejora su propio entorno sin entrenar un modelo nuevo. Gratis y open source. Guárdalo 📌 ¿Qué error repite tu agente? 👇

#ia #ClaudeCode #agentesIA
```

## Por qué importa para medir

Sigue el gancho "¿No sabes nada de X? No hace falta." de la fórmula, pero cambian dos cosas a la vez: el
**tema es un paper de investigación**, no una herramienta para instalar, y la **paleta es Premiere × Obsidian**.
Si le va distinto a [[carrusel-skills-no-agentes]], que usa la misma paleta, la diferencia apunta al tema. El
riesgo de alcance prestado es alto: es una novedad técnica, y la palabra "harness" puede no enganchar a
quien no es dev.

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el lunes 2026-12-21** (dos días después del 19-dic planeado arriba; ID `Ugkx5_-hz0QOChNkdUJbGPFaGzMOThk1Aq_O`), el mismo día que [[carrusel-certificacion-claude-developer]].
- **Primeras cifras (24 h, ventana incompleta):** **1,080 impresiones**, **30 me gusta** (0.8% tasa de like al 21-dic) y **0 comentarios**. Reevaluar a los 7 días (~28-dic).

## Pendiente

- [ ] A los 7 días (~28-dic): captura de resultados asentados (TikTok + YouTube Posts) en `raw/blackicelabs/`, y anotar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-skills-no-agentes]] · [[carrusel-ai-evals]] · [[carrusel-ios-27-3]]
