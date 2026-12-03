# 27 Tricks to Level Up Claude Code in 16 Minutes

- Autor: Jerry PM (Medium), 4-jun-2026, 7 min. Resume un video de Nate Herk con 27 trucos de Claude Code.
- Pegado por el usuario en la conversación del 2026-11-27 como tema para una serie de 3 carruseles de @absa.ai.
- Confianza: baja-media (artículo de segunda mano; varios datos corregidos contra la doc oficial, ver `claude-code-27-trucos-verificacion-docs-2026-11-27.md`).
- Texto: la lista tal como viene en el artículo (sin imágenes ni enlaces promocionales).

---

## Beginner Hacks: Laying the Foundation
1. Project Initialization with /init — Run /init at the start of a project. Claude generates a claude.md file that captures architecture, conventions, and key context.
2. Status Line Setup — Configure /statusline to turn your terminal into a live dashboard (session metrics, token usage, model info).
3. Voice Input — Enable voice commands. Hands-free coding.
4. Token Analysis with /context — Use /context to inspect what's eating your token budget. Trim anything unnecessary.
5. Conversation Compression — Run /compact when context usage passes 60%. Use /clear between unrelated tasks.
6. Plan Mode First — Start every session in plan mode. Outline the work before executing it.
7. Treat Claude Like a Junior Dev — Present problems, not commands.
8. Make Claude Ask Questions — Prompt Claude to ask clarifying questions before starting.
9. Self-Verification in To-Dos — Bake quality checks into the task list itself.

## Intermediate Hacks: Unlocking Advanced Features
10. Sub-Agents for Parallel Work — parallel tasks with isolated contexts.
11. Custom Skills (Reusable Prompts) — save reusable prompt files as skills.
12. Cost Efficiency with Lighter Models — Haiku for simple tasks; save Sonnet/Opus for work that needs them.
13. Dynamic claude.md Updates — refresh claude.md as the project evolves. "Stale context is worse than no context."
14. File Routing from claude.md — link claude.md to external files instead of stuffing everything inline.
15. Early Exit and Re-Prompt — the moment Claude drifts off-path, stop it and re-prompt with sharper constraints.
16. Iterative Output Refinement — challenge the first output ("what's weak here?").
17. Notification Hooks — hooks that ping you when a task completes.
18. Visual Analysis with Screenshots — feed screenshots to verify layouts and catch design errors.

## Pro Hacks: Pushing the Boundaries
19. Chrome DevTools Integration — let Claude interact with running apps via DevTools.
20. Claude Code Resume — `claude --resume <session-id>` reopens a previous session with its full history.
21. Parallel Sessions with Git Worktrees — multiple Claude sessions on different branches simultaneously.
22. API Optimization — replace MCP servers with direct API endpoints where possible (less overhead, fewer tokens).
23. Recurring Tasks with /loop — automate periodic checks; "Claude can run tasks for up to three days unattended."
24. Remote Control from Phone/Browser — manage local sessions remotely.
25. No-SQL Analytics via CLI — query databases in plain English; the tool writes the SQL ("No-SQL" means you don't write SQL, not a NoSQL database).
26. Ultrathink Mode — for hard problems, allocate maximum thinking.
27. Ultracode in Opus 4.8 — "ultracode" is a Claude Code setting, reached through /effort.
