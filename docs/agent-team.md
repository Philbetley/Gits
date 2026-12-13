# Agent team

I will build Mona's Project Pulse dashboard with a coordinated team of custom agents, orchestrated through GitHub Copilot CLI in a Codespace.

- **Orchestrator** — coordinates the specialist team, turns the Planner's work into ordered phases, assigns non-overlapping file scopes, and verifies the integrated result. It uses **Claude Opus 5.5 (copilot)** and is defined in [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md).
- **Planner** — researches the repository, project requirements, dependencies, and edge cases, then produces an ordered implementation plan with file assignments and validation expectations. It uses **Claude Opus 5.5 (copilot)** and is defined in [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md).
- **Designer** — owns the dashboard's user experience and visual direction, including accessibility, information hierarchy, responsive behavior, project cards, status badges, priority treatment, and consistent visual hooks. It uses **Gemini 3.7 Flash (copilot)** and is defined in [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md).
- **Coder** — implements the application structure and behavior, creates assigned support configuration such as `.vscode/launch.json`, and validates that the dashboard is runnable and testable. It uses **GPT-5.5 (copilot)** and is defined in [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md).
