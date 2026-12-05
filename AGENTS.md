# Component Model Studio agent instructions

Read [PROJECT.md](PROJECT.md), the active issue or task, and [CONTRIBUTING.md](CONTRIBUTING.md). Use the design report and ADRs for the affected stage. [CLAUDE.md](CLAUDE.md) records project history, conventions, and the current capstone evaluation gaps.

## Project rules

- Preserve requirement provenance, code-assigned IDs, and immutable revisions. Keep unanswered assumptions and unknown facts explicit. Only the authorized reviewer can record a human approval.
- Keep pipeline changes within their step where possible. Use existing gold fixtures and deterministic tests. Follow the live-check guidance in CONTRIBUTING.md for prompt or contract changes and record any missing evidence.
- Keep credentials, raw LLM responses, private case inputs, and raw chat transcripts out of Git. Use the shipped examples for shared test and rehearsal work unless the owner approves other data.

## Multi-agent workflow

The initiating Codex chat is the orchestrator. For independent tasks, delegate using the project roles in `.codex/agents/`. Give each agent the task, acceptance criteria, base or candidate SHA, worktree path, owned paths, and expected evidence.

| Role | Assignment |
| --- | --- |
| Orchestrator | Own scope, shared edits, integration, and the final handoff. |
| Implementer | Use one instance per independent change. Work in an assigned Git worktree on its own branch and report the commit and checks. |
| Testing | Run the project's checks on the integrated candidate and report results by criterion and SHA. |
| Evaluation | Review the same candidate independently and distinguish fixture, scripted, live, and human-reviewed evidence. |
| Deployment | Build and verify the authorized local rehearsal and record how to restore the prior candidate. |

Assign one writer per worktree. Route overlapping edits through the orchestrator. Integrate implementer commits before Testing and Evaluation. Resolve findings and have the leads verify the revised SHA before handing it to Deployment. Use the release scope in PROJECT.md and record the final result in the child pull request or the portfolio handoff.
