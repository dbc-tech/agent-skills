---
description: Implement tasks incrementally — build, test, verify, commit. Add "auto" to run the whole plan in one approved pass.
---

Invoke the agent-skills:incremental-implementation skill alongside agent-skills:test-driven-development.

## Modes

- **`/build`** — implement the *next* pending task, then stop (careful, one slice at a time).
- **`/build auto`** — generate the plan if needed, get a single approval, then implement *every* task without stopping between them.

`$ARGUMENTS` selects the mode. Treat `auto` (canonical) or `all` as autonomous mode; anything else (or empty) is the default single-task mode. Note: autonomous mode is not faster *per task* — it runs the same test-driven loop — it only removes the human stepping *between* tasks.

## Default: one task

Pick the next pending task from the plan. Then:

1. Read the task's acceptance criteria
2. Load relevant context (existing code, patterns, types)
3. Write a failing test for the expected behavior (RED)
4. Implement the minimum code to pass the test (GREEN)
5. Run the full test suite to check for regressions
6. Run the build to verify compilation
7. Commit the code and task-status update together: edit the task's `- [ ]` checkbox to `- [x]` in the todo file (`/specs/<feature>/tasks/todo.md` or `tasks/todo.md`), stage that file alongside the code files, and commit them in a single commit with a descriptive message. Every commit is self-describing — the diff shows which task it closed.

## Autonomous: the whole plan (`/build auto`)

Use this once a spec exists and you want to collapse plan + build into one run. It removes the manual stepping between tasks — **not** the verification. Every task still earns a passing test and its own commit.

1. **Require a spec.** Look for a spec at a known path: `/specs/**/SPEC.md` (preferred), or the deprecated fallbacks `SPEC.md` at the repo root, `docs/SPEC.md`, or a file under `spec/`. A README or arbitrary doc does **not** count. If none exists, stop and tell the user to run `/spec` first — do not invent requirements.
2. **Establish a clean baseline.** Run `git status --porcelain`. If there are uncommitted changes outside the expected planning artifacts (`/specs/**/SPEC.md`, `/specs/**/tasks/plan.md`, `/specs/**/tasks/todo.md`, or the deprecated `SPEC.md`, `docs/SPEC.md`, `spec/*`, `tasks/plan.md`, `tasks/todo.md`), stop and ask the user to commit, stash, or confirm how to handle them. Autonomous per-task commits must not absorb unrelated local work, or the clean-rollback guarantee breaks.
3. **Plan if needed.** If there is no plan (`/specs/**/tasks/plan.md` or `tasks/plan.md`), invoke agent-skills:planning-and-task-breakdown to generate one.
4. **Single checkpoint.** Present the full plan and wait for an unambiguous affirmative (e.g. "approve", "go", "yes"). Treat hedged responses ("looks reasonable", "I guess") as **not** approved. This is the only human gate — after approval, run autonomously. If you generated `tasks/plan.md`, commit it as a single preparatory commit now so it doesn't bleed into the first task's commit.
5. **Execute every task in dependency order.** Use each task's declared dependencies; if they aren't explicit, execute in the order the plan lists them. For each task, run the full default loop above (RED → GREEN → regression → build → commit). The commit must include the task-status update: edit the task's `- [ ]` checkbox to `- [x]` in the todo file (`/specs/<feature>/tasks/todo.md` or `tasks/todo.md`), update the plan's task status if the plan tracks status, stage that file alongside the code files, and commit them together — never `git add -A` blindly. Make one commit per task so any point is a clean rollback.
6. **Review-gate every task before starting the next.** Autonomous mode delegates review — it never skips it. For each task, in order:
   - run a local delegate review over the task's diff (the `/delegate-review` command: preview → rules → diff → review → report); fix every Critical/High and Medium finding through the same RED → GREEN loop, and dismiss a finding only by citing evidence — never silently drop one (fold Low/nit findings into a count)
   - re-run the gates: full test suite, build, lint
   - publish the task as its own reviewable unit: one focused commit (code plus the task-status checkbox together), pushed, opened as a **draft** PR — or a stack layer on the previous task's branch — whose description links the governing spec, task number, phase, dependencies, acceptance criteria, and verification evidence
   - while CI runs you may start the next task (subject to the stop rules below); when CI is green, run one more delegate review round over the pushed diff, fix or dismiss-with-evidence the same way, then mark the PR ready for review and stop touching that layer — a human reviewer owns it from here, and you never merge it yourself
7. **Stop and ask the user** (do not push through) when:
   - a test can't be made to pass or the build breaks without an obvious fix → follow agent-skills:debugging-and-error-recovery
   - the spec is ambiguous, or a task needs a decision the spec doesn't cover
   - a task is high-risk or irreversible — auth/permission changes, destructive data migrations, payments, deletions, deploys, anything touching secrets, **or anything you can't undo with `git revert`** → follow agent-skills:doubt-driven-development and get explicit sign-off before continuing
   - any lower stack layer has unaddressed review feedback → **hard stop**: never start or push a new layer while feedback below is open
   - a second layer would finish while a lower one still awaits human review → **soft cap**: keep at most one work-in-progress layer above the lowest awaiting-review layer; once your current layer is ready for review and one below is still waiting, stop and surface the stack for humans instead of starting the next task
   - a phase boundary is reached → **absolute stop**: Phase N+1 tasks never start before the Phase N checkpoint has explicit human approval and the phase's layers are merged

   After the user resolves a blocker, they re-invoke `/build auto` — it resumes from the next pending task.
8. **Summarize at the end:** tasks completed, tests added, commits made, PRs/layers and their review state, and anything skipped, flagged, or left for the user.

If any step fails, follow the agent-skills:debugging-and-error-recovery skill.
