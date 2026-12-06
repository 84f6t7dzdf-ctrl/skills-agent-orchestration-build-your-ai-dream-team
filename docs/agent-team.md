# Project Pulse agent team

The Project Pulse dashboard is built by a coordinated team of custom agents running through GitHub Copilot CLI in this Codespace.

| Agent | Configured model | Responsibility | Profile |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialists, divides the work into phases, manages file ownership and dependencies, and verifies that the integrated result works together. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and relevant documentation, identifies requirements, risks, edge cases, dependencies, and validation needs, then produces the implementation plan. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the assigned application logic and support configuration, follows repository patterns, handles errors explicitly, and validates runnable changes. | `.github/agents/coder.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Designs the Project Pulse user experience, including information hierarchy, accessibility, interaction flow, responsive behavior, visual clarity, project cards, status badges, and dashboard styling. | `.github/agents/designer.agent.md` |

## How they work together

1. The **Orchestrator** asks the **Planner** to inspect the Codespace and create a practical, file-scoped plan.
2. The Orchestrator turns that plan into phases. The **Designer** and **Coder** may work in parallel when their file scopes do not overlap; dependent work runs sequentially.
3. The **Coder** implements the dashboard and any assigned run/preview configuration, while the **Designer** provides or implements the visual and accessibility direction for the frontend.
4. The Orchestrator integrates the results, checks that the dashboard is coherent, and reports validation status and remaining risks.

This workflow keeps planning, implementation, and design responsibilities clear while Copilot CLI coordinates the agents directly inside the Codespace. Git operations remain under the learner's control.
