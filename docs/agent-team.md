# Agent team

The Mona's Project Pulse dashboard will be built by a four-agent team orchestrated through GitHub Copilot CLI in a Codespace:

- **Planner** — uses **Claude Opus 5.5 (copilot)** to research the repository, documentation, dependencies, risks, and edge cases, then produce an implementation plan with file ownership, dependencies, and validation expectations. Definition: `.github/agents/planner.agent.md`.
- **Orchestrator** — uses **Claude Opus 5.5 (copilot)** to coordinate the team, turn the plan into phases, delegate scoped work, manage dependencies, and verify that the integrated result works together. Definition: `.github/agents/orchestrator.agent.md`.
- **Coder** — uses **GPT-5.5 (copilot)** to implement the dashboard logic, fix bugs, create assigned runnable-app support files, and validate deterministic, testable behavior. Definition: `.github/agents/coder.agent.md`.
- **Designer** — uses **Gemini 3.7 Flash (copilot)** to shape the dashboard's UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and visual styling, including Project Pulse-specific dashboard affordances. Definition: `.github/agents/designer.agent.md`.

The Orchestrator delegates planning first, then assigns non-overlapping implementation and design work to the specialist agents, integrating and validating the final dashboard through GitHub Copilot CLI in the Codespace.
