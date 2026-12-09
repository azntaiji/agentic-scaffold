# Factory mode

Opt-in mode for several agents working one phase at once under an orchestrator. It
applies only when `.scaffold.json` has `"mode": "factory"` and `"account"` set to `work`
or `personal`; the scaffold check fails without both. In single mode, ignore this file.

`account` tells the coordinator which of the operator's model maps and agent
restrictions apply. The scaffold does not define those; the operator does.

Where this file and `AGENTS.md` or `gates.md` differ, this file wins in factory mode.
Everything else in them still applies, including the Simplicity section: add no role,
branch, or step beyond those here unless a named risk requires it.

Decision: S-04 in `docs/decisions/DECISIONS.md`.

## Before the first phase

- Protect `main`: require pull requests and the scaffold-check status.
- Set `git config user.name` and `user.email` to the repository owner in every
  worktree. Author and committer are always the owner.

## Roles

| Role | Does | Writes |
|---|---|---|
| Planner | Drafts phase tasks and proposed criteria; the human approves them | `docs/PLAN.md`, `docs/SPEC.md` drafts, on `phase/N` |
| Coordinator | Splits the phase into tasks, dispatches builders and reviewers, merges task branches, talks to the human | `STATUS.md` (sole writer), `phase/N` |
| Builder | Implements one task in its own worktree, reports to the coordinator | Its `task/N-slug` branch only |
| Reviewer | Fresh-context review of a task branch, or the pre-gate review in `review.md` | Findings to the coordinator; may flip `passes` |

One agent may hold more than one role, except that a reviewer never reviews its own
work.

## Branches

- `phase/N`: created from `main` when phase N starts. The coordinator pushes it once
  then, so task pull requests have a base, and pulls it after each task merge.
- `task/N-slug`: created from `phase/N`, one per task, for example `task/2-retry-logic`.
- A task branch reaches `phase/N` only by pull request. The coordinator merges it only
  after every check on it passed and a reviewer other than its builder passed it.
- `phase/N` reaches `main` by one pull request after the gate is approved.

## Plan approval

The coordinator dispatches no builder for a phase until the human has approved that
phase's tasks in `docs/PLAN.md` and its criteria in `docs/acceptance.json`.

## Rules for builders

- Never edit `STATUS.md`, `GATES.md`, or `docs/acceptance.json`. Report results,
  evidence lines, and handoff notes to the coordinator, who writes them.
- Commit with plain `git commit` (Conventional Commits) and push only your own task
  branch: `git push origin task/N-slug`. Never push any other branch, and never use
  `yeet`; it is for gate close only.
- Commits and merges carry no `Co-authored-by` or tool trailers. Turn off any trailer
  your tool adds.
- Stay inside your worktree.

## Acceptance criteria

Only the reviewer or the coordinator sets `passes` and `evidence`, and only after
seeing the `verify` step succeed.

## Escalation

The coordinator stops and asks the human when any of these happens:

- the same fix has failed twice;
- a task has gone through three review rounds without passing;
- the scope of a task or the phase would change;
- a new dependency is needed;
- a change would touch a protected path: `GATES.md`, `VERSION`, `AGENTS.md`,
  `CLAUDE.md`, `docs/PLAN.md`, `docs/SPEC.md`, `docs/acceptance.json`,
  `docs/process/`, `docs/decisions/`, `profiles/`, `.scaffold.json`, `.github/`, or
  `scripts/`;
- an agent needs to act outside its worktree.

These protected-path changes are expected and need no escalation: planner drafts the
human will approve; the reviewer or coordinator setting `passes` and `evidence` in
`docs/acceptance.json`; and the files the gate close routine changes after an
approved gate.

A builder or reviewer that hits one of these reports BLOCKED (below) instead of
deciding.

## Gates

- Gates are hand-signed. The human writes the `GATES.md` line and commits it on
  `phase/N`. Agents never append to `GATES.md`; the "By reply" route does not apply.
- Requesting a gate follows `gates.md` unchanged. End the request by asking the human
  to add the line by hand.

## Gate close

After the human's APPROVED line is on `phase/N`:

1. Run steps 1–6 of the gate close routine in `gates.md` on `phase/N`. The release
   commit goes on `phase/N`. Do not tag (skip step 7).
2. Invoke `yeet` as the last skill of the turn. It pushes `phase/N`.
3. The human opens and merges the `phase/N` pull request into `main`.
4. Tag the merge commit on `main`, at the start of the next session or by the human:
   `git fetch origin`, confirm `git tag --list vX.Y.Z` and
   `git ls-remote --tags origin vX.Y.Z` print nothing and that `VERSION` on the merge
   commit is `X.Y.Z`, then `git tag -a vX.Y.Z <merge commit> -m "vX.Y.Z"` and
   `git push origin vX.Y.Z`. Never move or delete a tag.

Until step 4 the scaffold check warns that the approved version has no tag.

## Low-risk check

On pull requests to `main`, the `classify` job in `.github/workflows/scaffold-check.yml`
runs after the scaffold check and always succeeds. A pull request is low-risk when it
touches no protected path (the list under Escalation) and is one of: Markdown-only,
whitespace-only, or a Dependabot patch bump (author `dependabot[bot]` and a title of
the form `from X.Y.Z to X.Y.W`). The `low-risk` job then passes; for any other pull
request it is skipped. Neither job approves or merges. If the project's CI runs in
another workflow, add those jobs to `needs:`, or move both jobs there.

Merge rule: the coordinator may merge a pull request to `main` without the human only
when `low-risk` passed (not skipped) and every other check on the pull request passed.
Every other pull request to `main` is merged by the human.

## Orchestration rules

Verified on Orca 1.4.273. They may change with later versions; recheck them after
upgrading.

- Only the coordinator stopping to ask reaches the human. Decision gates and worker
  questions send no notification. Every escalation ends with the coordinator stopping
  and asking the human.
- A worker uses the orchestration ask command only for questions the coordinator can
  answer from the plan without stopping. A waiting question does not survive the
  coordinator stopping: Orca tells the worker to decide for itself.
- For a decision that needs the human, a worker does not ask, wait, or choose. It sends
  `worker_done` with outcome `failed` and a body that starts with `BLOCKED:` followed by
  the question and options, then stops. If Orca tells it to decide for itself, it
  reports BLOCKED the same way and never picks.
- On a BLOCKED report the coordinator asks the human, then delivers the answer with
  `orchestration send --to dispatch:<blocked dispatch id>`. Orca starts a follow-up task
  on the same terminal and worktree. The original task stays failed, so the coordinator
  treats the follow-up as its replacement, including for any task that depends on the
  original. `worker-start --retry-of` cannot carry the answer.
- OpenCode workers: create the worktree first, then start the worker in it without
  `--model`. The model comes from OpenCode's default config.
- A start receipt does not prove which model ran. Confirm it from the tool's own
  session log or output.
- The Orca CLI name differs by platform (`orca-ide` on Linux). Resolve it as the Orca
  skills describe; do not hard-code it.
