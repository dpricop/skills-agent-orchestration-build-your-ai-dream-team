# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Agent definition |
|---|---|---|---|
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; breaks work into phases, assigns file scopes, delegates tasks, and integrates the result without implementing it directly. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the codebase and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan for the orchestrator. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements application code and logic within assigned file scopes, including required runnable-app support such as the Project Pulse launch configuration. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, styling, and interaction direction. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
