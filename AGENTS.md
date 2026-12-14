# Repository Guidance

## Why

- Effiq is planned as a productivity environment for an AI agent working with Jira, calendar events, and tasks.
- The product goal is to improve day-to-day productivity by helping plan, track, and coordinate work across those systems.

## What

- The repo now contains a Tauri v2 desktop app for the Effiq review runner plus repository documentation.
- `README.md` owns the project overview and current product intent.
- `docs/tauri-review-runner.md` owns durable app usage, validation, and security notes.
- `docs/repo-documentation-guide.md` owns documentation maintenance rules.
- `.idea/workspace.xml` is local IDE state and should not be used as architecture or setup documentation.

## How

- Use `$effiq-dispatch` for independent Paseo launches, lookup and follow-ups. Confirm the launch card before creation. Check progress only on request. See [Paseo dispatch](docs/paseo-dispatch.md).
- For AG launches, propose one coordinator in `ag-meta-repo` per shared outcome unless the user explicitly directs the launch to another repository. Show related tasks and confirm group membership. The coordinator decides component worktrees.
- Communicate with the user in Russian by default; keep English technical terms, commands, API names, file paths, class names, and common engineering slang in English when that is clearer.
- Verify framework, package manager, and command facts from `package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`, and lockfiles.
- For factual code review from this repo, use `$effiq-code-review` or `.agents/skills/effiq-code-review/scripts/run-codex-review.sh`; keep `effiq-review-triage` for ranking review work only.
- For an on-demand personal daily plan, use `$effiq-daily-focus` with `effiq-plan` (the default permission profile for new sessions); select `effiq-dev` for development. Launch commands, the read-only swarm, and runtime gates are documented in `docs/codex-subagents.md`.
- For Jira, use a connected skill that supports the operation within current permissions. Use it directly without probing or reporting alternatives. Respect read-only workflows. Confirm exact changes and verify results per the [Jira workflow](docs/ag-workflow-guide.md).
- Only for semantic Jira issue mentions in user-visible Markdown, read `.local/effiq.settings.json` once. Use `jira.baseUrl` for `[AG-123]({baseUrl}/browse/AG-123)`. Otherwise use only a canonical URL already in trusted structured metadata for the same issue on the intended Jira instance. Never use free-text URLs or query just for links. For unresolved links keep plain keys and suggest `JIRA_URL=... npm run config:jira` once. Preserve code, commands, JQL, raw snippets and internal handoffs.
- AG CMS code review cwd targets are configurable through `--backend-path`, `--frontend-path`, `EFFIQ_AG_CMS_BACKEND_PATH`, and `EFFIQ_AG_CMS_FRONTEND_PATH`; do not commit machine-local absolute paths.
- When source/config files are added, update docs from executable sources first: manifests, workspace config, lockfiles, task runners, CI, and test/lint/typecheck configs.
- Keep this file compact and universally applicable; move task-specific or detailed guidance into named docs and link to them instead of copying it here.
