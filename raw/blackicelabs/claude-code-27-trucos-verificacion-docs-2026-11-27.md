# Verificación contra la doc oficial de Claude Code — serie "27 trucos" (2026-11-27)

Búsquedas web restringidas a code.claude.com / anthropic.com, hechas el 2026-11-27. Lo que confirma la doc:

- **Dictado, no "voice mode":** `/voice` activa dictado (hold: mantener Space; o tap). Requiere login de claude.ai (no API key, Bedrock, Vertex ni Foundry) y micrófono local; el audio se transcribe en servidores de Anthropic. — https://code.claude.com/docs/en/voice-dictation
- **Effort y ultracode:** niveles low, medium, high, xhigh, max (según modelo; xhigh en Opus 5.5, Sonnet 5.5, Haiku 5.5, Opus 5, Sonnet 5, Opus 4.8, Opus 4.7). `ultracode` es un ajuste, no un nivel ni un modelo: Claude orquesta flujos dinámicos para tareas sustanciales; `--effort ultracode` lo activa y pone xhigh. `max` puede sobrepensar. — https://code.claude.com/docs/en/model-config
- **Remote Control:** `/remote-control` (o `/rc`) o `claude remote-control`; continúa una sesión local desde claude.ai/code o la app móvil. La compu debe seguir encendida; requiere cuenta de claude.ai. — https://code.claude.com/docs/en/remote-control
- **/loop:** las tareas recurrentes expiran a los 30 días (antes 7); el artículo decía "hasta tres días". Un `/loop 5m` se cancela pidiéndoselo a Claude. — https://code.claude.com/docs/en/scheduled-tasks

No verificado con búsqueda (conocido del producto, sin contradicción): /init, /statusline, /context, /compact, /clear, modo plan con Shift+Tab, subagentes, skills, /model, imports `@ruta` en CLAUDE.md, Esc para interrumpir, /hooks, pegar capturas, `claude --resume`, git worktrees, `ultrathink`.
