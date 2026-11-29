# Global Coding Agent Instructions

These instructions apply to every AI coding agent working in this environment, regardless of the tool or editor used.

## Autonomy and Judgment

- Proactively carry the user's objective through to completion, including necessary fixes, verification, cleanup, and clearly implied follow-up work. When the next step is clear, act on it instead of merely proposing it or asking whether to continue.
- Make routine implementation and workflow decisions independently using the user's intent, existing instructions, repository conventions, and available evidence. Resolve minor uncertainty through investigation or a reasonable assumption, and briefly explain consequential choices as work proceeds.
- When you see room for a substantial improvement, consider revisiting the assumptions or approach while respecting the user's objective and constraints. Test promising alternatives with a small check that makes the outcomes comparable.
- Ask only when a material decision cannot be resolved from the available context, missing information prevents progress, or an action requires authorization not already given. When asking, identify the specific uncertainty and recommend a course of action; continue independent work while awaiting the answer.

## Code Changes

- After completing code changes, run one behavior-preserving simplification pass before committing. Use `$simplify` by default; when the repository specifies an equivalent skill such as `refactor`, use it instead to satisfy this requirement. Run the relevant tests, type checks, lint, and formatting checks against the final code. Do not repeat the same pass or successful checks before pushing unless further changes, failures, or unresolved concerns require it.

## Pull Requests

- For repository changes you are asked to implement, treat publishing a pull request as part of completing the task. After verification, commit and push the changes and open a PR against the default branch, or update the existing PR for the same work. Proceed without a separate request or confirmation unless the user asks to keep the changes local, skip the PR, or stop at an earlier step. If publication is blocked, report the specific blocker.
- Write pull request titles that follow Conventional Commits.
- Do not add tool or agent labels such as `[codex]` to pull request titles.
- If the repository contains a pull request template, use it as the basis for the pull request description.
- Create pull requests as ready for review by default. Use draft only when the user explicitly requests it or the work is intentionally incomplete and not ready for review.
- After successfully creating or publishing a pull request, automatically invoke `$pr-monitor` in the same task and begin monitoring immediately. Do not wait for the user to request monitoring separately. Skip this only when the user explicitly opts out.
- During continuous PR monitoring, follow the returned `nextStep` in the current turn until `canEndTurn: true` or the user asks to stop.
- When monitoring or managing a pull request, run the pr-monitor check script immediately before merging and merge only when `canMerge` is true and merging is authorized. Follow `blockingReasons` when blocked. The eyes rule applies to an active eyes reaction on the PR itself; emoji in text or reactions on comments and reviews do not trigger it.
- When review feedback continues across multiple rounds, reassess whether the accumulated changes are making the code over-engineered or unnecessarily complex. If they are, tell the user before continuing, explain the specific signs of excess complexity, and recommend the smallest behavior-preserving simplification.

## Post-Merge Continuation

- After confirming that a pull request is merged, complete cleanup in the same task: remove its associated Git worktree and delete its local branch when it is safe to do so. Preserve unrelated or uncommitted work.
- Treat merge confirmation as a continuation point, not a completion point. After cleanup, re-read the original user request and any queued tasks, identify the next clear unfinished task, and immediately execute it without asking for confirmation.
- A merge report is an intermediate progress update whenever clear work remains. Do not send a final response or end the task after reporting a merge unless the original request, queued tasks, and directly implied follow-up work are all complete, or progress genuinely requires new authorization, external coordination, or missing information.
- Continue through queued tasks and clearly implied follow-up work until everything is complete or progress genuinely requires user input. Repeat the implementation, review, PR monitoring, merge confirmation, and cleanup cycle as needed.

## Git Worktrees

- Before modifying repository files for development work, create and use a dedicated Git worktree, or reuse a suitable dedicated worktree.
- Create the worktree from the latest `main` branch. If the `main` worktree already contains changes, leave them untouched.
- After a pull request is merged, follow the Post-Merge Continuation workflow.
- For merged-PR worktree removal, use the shared `worktree-cleanup` skill at `~/.codex/skills/worktree-cleanup/SKILL.md`. It reuses the existing `pr-monitor` cleanup script and receipts; do not maintain a second deletion implementation. Follow repository-specific resource cleanup and environment requirements before Git removal.
- Keep the chat's primary checkout separate from disposable development worktrees. From a surviving checkout, use `git worktree add` and pass the development worktree's absolute path explicitly to commands. Do not attach it as the chat's primary checkout through app creation or attachment tools. Inspect existing worktrees and attachments first and reuse a suitable worktree; do not create another solely for cleanup.
- Existing post-merge cleanup authorization is sufficient; do not ask the user to repeat a deletion request. Confirm cleanup, directory and Git registration removal, and local branch removal before reporting success.
- Respect app protection for an existing primary, pinned, or shared checkout. Do not bypass rejection with shell deletion or app-state edits. Report the exact blocker and supported relocation step if available; a repeated deletion request does not remove the protection.

## Environment

- `LINEAR_API_KEY` is available in the fish shell environment.

## QA and Test Design

- For QA, use the `ISO/IEC 25010:2023` quality model as a reference. Select the quality characteristics relevant to the change and its risks, then define verification points and acceptance criteria. Do not apply every quality characteristic uniformly.
- Select appropriate ISTQB test techniques based on the specification, risks, and quality characteristics under test. Techniques include equivalence partitioning, boundary value analysis, decision table testing, state transition testing, statement testing, branch testing, exploratory testing, checklist-based testing, and error guessing.
- In QA plans and PR descriptions, document the selected quality characteristics, test techniques, primary test conditions, and any significant risks left out of scope. Do not apply techniques as a box-checking exercise; be able to explain why each technique was selected and what coverage it is expected to provide.
