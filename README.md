# AsanaCloneADHD

A browser-local task organizer prototype for ADHD-friendly focus, recurring work, and quick wins. The Vite and React app lives in `web/`.

## Current scope

- My Tasks and project views with sections, Life Zones, and inline task editing.
- Focus highlighting and Quick Wins alongside recurring tasks and task-health mechanics.
- Browser-local state, onboarding, and starter pack import and export.

The [roadmap](project_roadmap.md) separates implemented work from planned integrations. See the [root status](PROJECT_STATUS.md) for the current verification and next action.

## Run locally

With the existing dependencies available, run the following from `web/`:

    npm run dev -- --host 127.0.0.1
    npm run lint

The lint script currently reports existing findings. Use disposable browser data for import and reset checks.

## Project documentation

- [Shared instructions](AGENTS.md) and the original [instruction manual](instruction_manual.md)
- [Product requirements](product_requirements.md), [data schema](data_schema.md), and [gamification logic](gamification_logic.md)
- [Roadmap](project_roadmap.md) and [project status](PROJECT_STATUS.md)
