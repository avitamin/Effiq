# Independent Paseo sessions

Use [Effiq Dispatch](../.agents/skills/effiq-dispatch/SKILL.md) when a task
from the current discussion should get its own conversation. This is a
project skill for a Paseo-connected agent. It needs no runner or Tauri app.

## Example

After ranking work, say «Давай вторую задачу запустим». Check the card.

> **Задача** — promo-sort · сортировка списка промоакций
>
> **Проект** — ag-meta-repo · новый local workspace · отдельная сессия
>
> **Рабочие деревья** — Effiq запускает только оркестратора. Он решит, нужны ли отдельные worktree компонентов при реализации.
>
> **Профиль** — Оркестратор · Codex (модель из профиля) · Plan
>
> **Размышление** — high, нужно сверить контракт API и поведение интерфейса
>
> **Задание** — найти причину расхождения и подготовить план исправления с проверками без изменения файлов.
>
> **Действия** — Запустить / Изменить настройки / Уточнить задание

«Запускай» confirms the pending card including detachment. Continue directly
in the new tab or ask from Effiq «Что там с promo-sort?», «Что удалось
выяснить?» or «Передай, что важна сортировка пустых значений».
For an active turn, choose steering now or delivery after the turn ends.
«Покажи, что мы запускали» lists available launches on this host.

## Decisions and limits

- A new local workspace retains the checkout's local configuration and
  uncommitted files. It provides conversation separation only. AG planning
  starts in the registered meta-repository so its own instructions route
  component work. One shared AG outcome gets one coordinator even when multiple
  specialists are requested. Only a user instruction specifying where to
  launch overrides this route. Include that instruction on a direct card.
- For a direct component launch Effiq owns initial isolation. Show whether
  the session is limited to local planning or uses a dedicated implementation
  worktree. Include the existing worktree path or proposed branch and base.
  Keep the shared checkout untouched when moving from planning to implementation.
- The default planner uses the current «Оркестратор» profile and built-in
  Codex Plan toggle. Review the proposed effort on each card. Planning
  authorizes no implementation or publication.
- [Paseo MCP](https://paseo.sh/docs/mcp) starts a child even in another
  workspace. [CLI detach](https://paseo.sh/docs/cli.md) makes it independent.
  Both clients must reach the same daemon. The separate steps can partially
  succeed. A failed detach leaves a usable child. Keep its ID and retry
  only detachment. A missing CLI or profile blocks a new launch.
- Suppress completion callbacks on creation and messages. Questions, errors
  and permission requests may need attention in the new tab. Effiq has no
  background watcher. The target session consumes its own model budget.
- Agent labels and workspace metadata support lookup across chats without
  a local journal. Records depend on the host and retention in Paseo.
  A truncated search cannot establish uniqueness. Never put secrets in
  searchable titles, summaries, labels or links.

## Grouped launches

See [ADR-001](adr/001-dispatch-by-outcome.md) and [ADR-002](adr/002-suggest-related-issues.md) for the rationale. Use [ADR-007](adr/007-jira-tool-selection.md) for read-only Jira checks before preparing a card.

For a CMS filter, Effiq may discover a related API change while preparing
the UI task. Show both keys with links, mark the requested and suggested
items, explain the shared contract and offer «Запустить группу / Изменить
состав / Только исходную задачу». Respect explicit scope restrictions.
Send only confirmed work to the coordinator. Each key can locate the same
session. Independent outcomes get separate cards.
The first key in the final confirmed card becomes the primary key for a new
group. Subsequent extensions preserve that identity.

## Extending a session

Under [ADR-003](adr/003-extend-session.md), offer an extension at any stage.
For example, «API уже реализуется. Интерфейс упомянут как зависимость.
Предлагаю добавить его в объём работ. Возможно, потребуется пересмотреть
контракт. Расширить поручение, сначала запросить оценку или оставить как есть?»

Recheck ownership after confirmation, including for registration alone.
This narrows the race between chats without providing an atomic lock.
An extension accepted by Paseo may still be unread. Pending keys in workspace
metadata remain discoverable across chats. On request, check for evidence
that the coordinator received the specific addition. If evidence is missing,
keep the uncertainty visible and do not resend automatically.

## Existing coordinators

Under [ADR-004](adr/004-inform-existing-sessions.md), if API and UI already
have separate coordinators, propose introducing them. Show the shared decision
and both recipients before sending. Each session keeps its assignment.

For a new issue shared by these workstreams, follow [ADR-006](adr/006-recommend-coordinator.md).
Recommend one existing coordinator with reasons. Let the user choose or defer.

## Acceptance scenarios

| Exercise | Expected evidence |
| --- | --- |
| One or several connected skills support reading issues and dependencies | Use a suitable skill directly. No probes or warnings about alternatives. Jira stays unchanged. Launch requires card confirmation. |
| Issue fields are available but relationships are inaccessible | Show verified facts and the gap in proposed scope. Do not infer there are no dependencies. |
| Render a card with a local base URL or canonical URL from trusted structured metadata for the same issue and Jira instance | Prefer the local URL. Use the metadata only when the setting is absent. No lookup just for a URL. |
| Only a comment contains a link, or the metadata identifies a different issue or instance | Keep plain keys and give one setup hint. Leave the unverified URL out of the card and assignment. |
| Render a card without Jira issues | Skip Jira link settings and the setup hint. |
| Edit A, B, C to B, C before launch | B becomes primary. A is absent from the title, prompt, labels and metadata. Empty selection stops launch. |
| Another chat assigns B during confirmation | Stop both extension and registration-only paths before writing. Reassess existing owners. |
| Interrupt an unread steer or leave delivery queued | A fresh lookup reports unconfirmed receipt. No automatic resend or new assignment. |
| Coordinator acknowledges B while C is still pending | Approved reconciliation clears only B. A status lookup alone never writes. |
| Rank tasks, then request the second | No creation before confirmation. Card matches the selected task. |
| Request UI work with a linked open API dependency | Show both origins and the shared contract. Excluding API keeps it out of assigned work and labels. |
| Find a confirmed pair by either key | Same coordinator. Report partial overlaps before launching. |
| API done, UI pending, coordinator idle | Both keys still resolve to one session. Show each assessment separately and flag outstanding acceptance per [ADR-005](adr/005-partial-completion.md). |
| Both implementations reported done without integration evidence | Report joint acceptance as unverified. No automatic prompt, reassignment or archival. |
| Two unrelated tasks share an epic | Separate cards. |
| API and UI have different verified coordinators | Offer mutual notification. No new session, ownership change or polling. |
| A new E2E task depends on both and the user chooses the other coordinator | Only the selected session gets the task and binding. Any approved peer notification is informational. |
| Evidence does not distinguish candidates or the user defers | No automatic assignment, notification or new session. |
| Only one notification succeeds | Report each outcome. Do not resend to the successful recipient. |
| Plan mentions the UI only as a dependency | Confirm adding UI to the plan. Preserve Plan Mode. |
| Implementation is running and API assumptions conflict | Show the conflict and offer assessment. Ask when to deliver. Assessment leaves membership unchanged. |
| Work already covers UI but its key is missing | Offer a metadata-only correction without sending another assignment. |
| Suggest two AG executors, then hear «Да, давай карточки» | One meta card. Both roles go in the assignment. No component branches or worktrees created by Effiq. |
| «Только cms-front» vs «Запусти сессию прямо в cms-front» | The first describes scope. Only the second selects a direct launch. |
| Confirm a mistaken component card without selecting that repository | Correct the route and request confirmation of the meta card. |
| Meta project missing or direct implementation lacks a base ref | Report the missing project or clarify the ref. No shared-checkout fallback. |
| Compare a bounded task, an AG API/UI issue and an explicit project | Medium for bounded work, high for cross-component work, explicit project wins. Check actual profile and feature support. |
| Change the card or remove a prerequisite | Revised confirmation or a concrete blocker. No fallback launch. |
| Request the same task twice or supply two candidates | Offer continuation or ask which session. No silent duplicate. |
| Simulate a lost creation response or failed detach | Recover by markers and report partial state without a second launch. |

For one live smoke, confirm a disposable planning task with a unique slug.
Check the visible workspace and tab, actual Plan toggle, retained labels,
absence of the parent label and absence from the parent's Subagents track.
In another Effiq chat on the same daemon, find the slug without supplying
IDs, check status and send one clarification. Check the delivery receipt.
Observe the parent for unexpected callbacks and inspect the call history
for polling. Record runtime evidence separately from UI observations and
static validation. Leave the workspace in place.
