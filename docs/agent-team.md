# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate this custom agent team and build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists without implementing code itself; turns the plan into scoped phases, manages dependencies, and verifies the integrated result. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant documentation; creates an ordered implementation plan with file assignments, dependencies, edge cases, and validation expectations. Does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements dashboard code and logic within assigned files, handles errors explicitly, and validates changes. Creates runnable-app support such as `.vscode/launch.json` when assigned. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, information hierarchy, and responsive styling; gives Project Pulse polished project cards, status badges, clear priorities, and readable spacing. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

The Orchestrator gets a plan from the Planner, then assigns explicit file scopes to the Coder and Designer. Tasks run in parallel only when their files do not overlap and there are no data dependencies; dependent or overlapping work runs sequentially. The Orchestrator verifies the combined result and reports the outcome. All agents leave staging, committing, and pushing to the learner through Copilot CLI prompts.
