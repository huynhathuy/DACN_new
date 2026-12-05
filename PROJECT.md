# Component Model Studio

Component Model Studio is an HCMUT capstone that turns structured Solution Architect requirements into traceable UML component and deployment diagrams. The LLM proposes records. TypeScript code assigns IDs, validates references, and derives coverage. Review decisions are recorded per revision.

## First milestone

Reproduce the shipped baseline and prepare Chapter 5 evidence. Stages 4.2 and 4.3 are released in the UI, and stages 4.4 through 4.8 are integrated previews. The 5 December 2026 whole-pipeline evaluation covers `clinic`, `mama-crm`, and `biking2`. It uses scripted review decisions, and all three examples produced a single quantum. The integration results therefore provide evidence for the zero-connector path. See [Evaluation](README.md#evaluation) and [the project notes](CLAUDE.md#đo).

| ID | Work and owner | Required evidence |
| --- | --- | --- |
| A1 | Reproduce the baseline. Testing lead | Candidate SHA and results for the three CI checks below. |
| A2 | Reproduce or audit the evaluation. Implementer and Evaluation lead | Case and run IDs, inputs and reviewer type, traceability and coverage metrics, and a reproducible report or named prerequisite. |
| A3 | Define the next evaluations for Chapter 5. Orchestrator and Evaluation lead | Scope seeded-gap recall, repeated-run stability, and a fixture with multiple quanta that exercises inter-quantum connectors. Note style-scoring dimensions with missing evidence. |
| A4 | Rehearse the local demo. Deployment lead | Candidate SHA, built web app, local smoke evidence on a shipped example, and cleanup steps. |

## Entry points and checks

- [Design report](docs/report.pdf) and [integration and deployment ADR](docs/adr/0007-integration-and-deployment-stages.md) define the pipeline.
- `src/steps/` owns stage logic, `src/pipeline/` owns orchestration and revisions, and `src/server/` and `web/` expose the workflow. See the [developer guide](README.md#developer-guide).
- [Evaluation scripts](eval/) and [shipped cases](cases/) support reproducibility. `pnpm tsx eval/pipeline-report.ts` reads stored runs. Use the README commands to create runs when the evidence is missing.

Use Node.js 24 or later, the pnpm version in `package.json`, and Java with PlantUML and Graphviz as documented in [CI](.github/workflows/ci.yml). Run from the child repository root.

```sh
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test
pnpm exec vite build web
```

## Release authorization

Use the [quick start](README.md#quick-start) for a local rehearsal on shipped data. The full UI requires a local PostgreSQL database. Live LLM calls require an approved endpoint, test inputs, and budget. Obtain owner authorization before any hosted deployment, GitHub release, or promotion of preview stages. For rehearsal rollback, stop the local service and restart from the previous reviewed SHA with its rehearsal database.
