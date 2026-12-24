---
title: "Carrusel @absa.ai — Skills, no agentes (Skill Creator)"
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
  - path: raw/blackicelabs/medium-anthropic-skills-no-agentes-2026-11-30.md
    fact_date: 2026-11-30
    ingest_date: 2026-12-03
    confidence: medium   # artículo de Medium que resume una charla de Anthropic; la tesis y el comando se confirmaron fuera
  - path: conversation (el usuario pide el carrusel y confirma que se publicó en redes el 2026-12-03)
    fact_date: 2026-12-03
    ingest_date: 2026-12-03
    confidence: high
---

# Carrusel @absa.ai — Skills, no agentes

**Estado (2026-12-03):** **publicado hoy en redes**, según el usuario. No dijo en cuáles ni hay números
todavía. Sale **el mismo día** que [[carrusel-ios-2030]].

- **PNG:** `~/Downloads/Skills no agentes - Carrusel-png/` (9 slides de 2160×2700).
- **HTML editable:** `media/carruseles/skills-no-agentes/carrusel.html` (fuera de git).
- **Hecho con** la skill `carrusel-absa-ai` y su estructura fija de 9 slides, pero **con otra paleta**.
  El usuario pasó los íconos de Premiere Pro y Obsidian y pidió sus colores: fondo azul marino casi negro
  (`#0b0b1e`), lavanda `#9999ff` (el "Pr") como acento principal y violetas de Obsidian (`#b794ff`,
  `#8b5cf6`, `#6c31e3`) en etiquetas, números y círculos. Se tomaron solo los colores, sin logos ni marcas.

*Vida del contenido:* **mixta.** La idea central (un agente generalista + skills con la experiencia del
dominio, en vez de un agente por tarea) es de **vida media-larga**. El comando de instalación y el nombre
del marketplace son de **vida corta**: pueden cambiar con cualquier versión de Claude Code.

## Slides

1. **Portada:** "¿No sabes crear agentes de IA? No hace falta." + "Anthropic dejó de construir agentes y
   empezó a construir skills" + píldora "en la slide 7 está el comando".
2. **El problema:** un agente para cada tarea (presentaciones, reportes, correos) y a todos les explicas lo mismo.
3. **¿Qué es una skill?:** una receta, una carpeta con `SKILL.md`, "el manual de un empleado nuevo";
   sin skill = un genio sin experiencia en impuestos, con skill = el contador.
4. **El kit:** Skill Creator, con los chips Oficial (Anthropic), Gratis (plugin $0) y Estándar abierto.
5. **Qué gana tu agente:** tu proceso, tu formato, tu criterio y tus apps (conectores, ej. Google Slides).
6. **¿Y los agentes?:** no murieron; sirven para delegar, aislar contexto, trabajar en paralelo y dar
   permisos distintos. "¿Nada de eso? Una skill te basta."
7. **Instalación:** `/plugin install skill-creator@claude-plugins-official` y, si no lo encuentra,
   `/plugin marketplace add anthropics/claude-plugins-official`.
8. **Pruébalo:** "Entrevístame sobre cómo hago mis presentaciones y crea una skill con Skill Creator";
   tip de comparar con y sin la skill (el A/B del artículo).
9. **Cierre:** "¿Qué tarea harías skill?" + `code.claude.com/docs/en/skills` + "¿qué tarea repites cada semana?".

## Decisiones al adaptar el artículo

- **No se cita a Nick Babich ni a Medium**, por la regla de atribución del canal. Sí se nombra a Anthropic,
  que es la fuente original de la tesis.
- **Verificado (2026-12-03):** la charla existe ("Don't Build Agents, Build Skills Instead", Barry Zhang y
  Mahesh Murag, AI Engineer Code 2025, ~dic-2025). El comando de instalación coincide en varios directorios,
  pero no se encontró en una página de documentación oficial de Anthropic. Por eso se agregó en la slide 7
  el comando del marketplace como respaldo.
- **Quedaron fuera:** skills.sh, el pro tip de revisar skills de terceros antes de instalarlas y el "hook"
  para disparar Skill Creator. Este último en realidad es un prompt, no un hook.
- **"Gratis" se refiere al plugin.** Claude Code requiere un plan de pago; puede salir en comentarios.
- **No hay noticia nueva:** la charla tiene ~1 año; el artículo es reciente, pero la idea no.

## Caption

```
Anthropic dejó de construir agentes 🤯 Ahora le enseña a su IA con "skills": recetas que siguen tu forma de trabajar. Claude Code + Skill Creator. Plugin oficial y gratis. Guárdalo 📌 ¿Qué tarea repites cada semana? 👇

#skills #ClaudeCode #ia
```

## Por qué importa para medir

- **Vuelve a la fórmula del de AWS en el tema** (herramienta oficial de Anthropic + Claude Code +
  instalación), pero **cambia la paleta**. Si le va igual de bien que a los de herramienta con paleta
  original, sería una señal débil de que la paleta no pesa tanto.
- **Comparte día con [[carrusel-ios-2030]]**, que también estrena paleta. Dos carruseles el mismo día se
  pueden quitar alcance entre sí; si los dos salen bajos, el calendario puede ser la causa.
- Sin noticia detrás: prueba el riesgo de **alcance prestado**, igual que [[carrusel-github-10-repos]].

## Resultados en YouTube Posts (2026-12-22) — ⚠️ dato de vida corta

- **Publicado el jueves 2026-12-03** en YouTube Posts (ID `Ugkxdtkdgim5tv8-grZPwDO0QVidb5yaCN0a`), el mismo día que [[carrusel-ios-2030]].
- **Métricas (Studio 24-nov → 21-dic + API 22-nov → 19-dic):** **28,511 impresiones** (#3 de la ventana), **20,020 vistas** (API), **187 me gusta** (186 en 28d; #4 en likes, 0.4% tasa) y **0 comentarios**. Salir el mismo día que `iOS 2030` y estrenar paleta Premiere × Obsidian no frenó el alcance.

## Pendiente

- [x] Resultados en YouTube Posts capturados.
- [ ] Datos de TikTok/Instagram y confirmar si hubo promoción pagada.

Relacionado: [[absadev]] · [[estrategia-contenido-absadev]] · [[carrusel-ios-2030]] · [[carrusel-claude-code-27-trucos]] · [[carrusel-github-10-repos]]
