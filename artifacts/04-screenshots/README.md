# 4. Screenshots: CodeMie assistants, workflow and human approval

These screenshots are taken from the CodeMie platform (read-only; nothing was run, approved or edited while capturing them).

**Boxes:** red = a human decision or approval gate. Yellow = configuration, result or information.

There are two workflows in CodeMie. They are kept apart on purpose.

| Workflow | Assistants | Runs | What it is used to show |
|---|---|---|---|
| Capstone Project | 10 | 6 (01, 03, 04, 05 Interrupted; 02, 06 Succeeded) | The human approval pause (Interrupted runs) and a full run that finished (run 06) |
| SDLC Multi-Assistant Workflow Updated | 8 (matches `docs/codemie-workflow.yaml`) | 1 (run 01, Succeeded) | The 8-assistant chain and its `interrupt_before` settings |

## Approval map

| ID | File | Step | Approval type | Who approved |
|---|---|---|---|---|
| 1 | `01-assistants-list-highlighted.png` | Assistants exist | None | n/a |
| 2 | `02-code-assistant-tools-skill-datasource-highlighted.png` | Assistant setup | Instruction: "Human Review Required" | n/a |
| 3 | `03-capstone-yaml-assistants-without-tools-highlighted.png` | Workflow setup | None | n/a |
| 4 | `04-capstone-yaml-interrupt-before-true-highlighted.png` | Workflow setup | `interrupt_before: true` | n/a (setting) |
| 5 | `05-capstone-run-06-succeeded-10-assistants-highlighted.png` | Whole run | Interrupted runs in history, then run 06 finished | Chetna (Continue in CodeMie) |
| 6 | `06-capstone-run-03-interrupted-approval-buttons-highlighted.png` | Planning step | Abort / Edit / Continue prompt | Pending in this screenshot |
| 7 | `07-updated-run-01-succeeded-8-assistants-highlighted.png` | Whole run | None recorded | n/a |
| 8a | `08a-updated-yaml-ba-false-planning-true-highlighted.png` | Workflow setup | `interrupt_before` false (BA), true (Planning) | n/a (setting) |
| 8b | `08b-updated-yaml-design-code-review-true-highlighted.png` | Workflow setup | `interrupt_before: true` | n/a (setting) |
| 9 | `09-github-pr-2-merged-with-test-evidence-highlighted.png` | Pull request | PR text says "approved by a human reviewer at each step" | Chetna (PR author and owner) |
| 10 | `10-jira-scrum-5-epic-highlighted.png` | Jira epic | None | n/a |
| 11 | `11-jira-scrum-5-child-stories-and-release-comment-highlighted.png` | Jira stories and release comment | Comment text mentions human approval | Chetna (comment author) |
| 12 | `12-codemie-analytics-token-usage-highlighted.png` | Token usage | None | n/a |
| 13 | `13-github-ci-backend-and-e2e-tests-pass-highlighted.png` | Tests | None | n/a |

## Screenshots

### 1. `01-assistants-list-highlighted.png`
- **Step:** the CodeMie Assistants page.
- **Approval type:** none.
- **Boxed:** the "9 ASSISTANTS" count and the Task Manager SDLC Orchestrator card.
- **Proves:** 9 assistants exist: the orchestrator plus 8 specialists (Business Analyst, Implementation Plan, Solution Design, Code, PR Code Review, Test, Local Node Deployment, Documentation Sync).

### 2. `02-code-assistant-tools-skill-datasource-highlighted.png`
- **Step:** the Task Manager SDLC Code Assistant details page.
- **Approval type:** the instruction "End every delivery with a Human Review Required section".
- **Boxed:** red: the "Human Review Required" instruction. Yellow: the datasource `task-manager-ai-sdlc`, the skill `pr-code-review`, and the Git tools (create branch, create or update file, pull request).
- **Proves:** an assistant gets its own tools, skill and repository context, and is told to hand every delivery to a human. The page also lists Codebase tools and Generic Jira (below the box).

### 3. `03-capstone-yaml-assistants-without-tools-highlighted.png`
- **Step:** the YAML of the Capstone Project workflow, assistants section.
- **Approval type:** none.
- **Boxed:** `mcp_servers`, `tools`, `datasource_ids` and `skill_ids` are empty lists.
- **Proves:** in this workflow the assistants are defined inside the YAML with no tools. Jira, Git and skills are attached to the standalone assistants in screenshot 2, not here.

### 4. `04-capstone-yaml-interrupt-before-true-highlighted.png`
- **Step:** the YAML of the Capstone Project workflow, state section (Planning_Assistant).
- **Approval type:** `interrupt_before: true`.
- **Boxed:** the line `interrupt_before: true`.
- **Proves:** the approval pause is a setting in the workflow. In this workflow it is `true` on Planning, Solution Architect, Lead Developer and QA, and `false` on Business Analyst, PR Reviewer and DevOps Planner (the other states were not captured).

### 5. `05-capstone-run-06-succeeded-10-assistants-highlighted.png`
- **Step:** the run history and the node list of run 06.
- **Approval type:** human pauses recorded as Interrupted runs.
- **Who approved:** Chetna, with the Continue button in CodeMie. The click itself is not captured here.
- **Boxed:** red: the Interrupted runs 05, 04, 03 and 01. Yellow: run 06 (Succeeded, 17 min 23 s) and its node list (Business Analyst to Documentation Delivery, 10 assistants plus the final node).
- **Proves:** the chain of 10 assistants ran to the end. The node times add up to about 11 minutes while the run lasted 17 minutes 23 seconds, so about 6 minutes were spent waiting. This is a calculation from the shown times, not a number the platform displays.

### 6. `06-capstone-run-03-interrupted-approval-buttons-highlighted.png`
- **Step:** run 03, paused at the Planning step after the Business Analyst step.
- **Approval type:** the human gate: Abort, Edit, Continue.
- **Who approved:** nobody yet. The screenshot shows the gate waiting for the human.
- **Boxed:** red: the Interrupted status of run 03, the Abort / Edit / Continue buttons, the "Interrupted" label on Planning_Assistant, and `interrupt_before: true` in the YAML on the right.
- **Proves:** the workflow stops and waits for a human decision before the next assistant runs.

### 7. `07-updated-run-01-succeeded-8-assistants-highlighted.png`
- **Step:** run 01 of the 8-assistant workflow.
- **Approval type:** none recorded.
- **Boxed:** yellow: run 01 (Succeeded, 7 min 36 s) and the node list (Business Analyst, Planning, Solution Design, Code Development, Code Review, Testing, Deployment, Documentation, final node).
- **Proves:** the 8 assistants ran in order. The node times add up to about 7 minutes, so no human wait appears in this run. Do not use this screenshot as proof of approvals. The output uses its own keys (epic `TM-EPIC-100`, stories `TM-101` to `TM-109`), not the real Jira keys SCRUM-5 and SCRUM-7 to 16.

### 8a. `08a-updated-yaml-ba-false-planning-true-highlighted.png`
- **Step:** the YAML of the 8-assistant workflow, first two states.
- **Approval type:** `interrupt_before`.
- **Boxed:** yellow: `interrupt_before: false` on Business_Analyst. Red: `interrupt_before: true` on Planning_Assistant.
- **Proves:** the live workflow pauses from Planning onward. There is no stop before the Business Analyst. The repository file `docs/codemie-workflow.yaml` has `true` there, so the two differ.

### 8b. `08b-updated-yaml-design-code-review-true-highlighted.png`
- **Step:** the YAML of the 8-assistant workflow, next states.
- **Approval type:** `interrupt_before: true`.
- **Boxed:** red: the `true` lines before Solution_Design, Code_Development and Code_Review.
- **Proves:** the later states carry the approval setting too.

### 9. `09-github-pr-2-merged-with-test-evidence-highlighted.png`
- **Step:** GitHub pull request #2, "Tags, archive/restore, pagination and accessibility improvements (release 1.1.0)".
- **Approval type:** the PR text says the work was "approved by a human reviewer at each step". This is the author's statement, not a platform record.
- **Who approved:** Chetna merged the PR into `main` (12 commits, 27 files changed).
- **Boxed:** yellow: the Merged status and the test evidence (backend 56 passed, Playwright 15 passed, build artefact). Red: the human-approval sentence.
- **Proves:** the code from the CodeMie flow (done with Claude Code through CodeMie) was reviewed and merged, and the PR records the test results.

### 10. `10-jira-scrum-5-epic-highlighted.png`
- **Step:** Jira epic SCRUM-5 in the Capstone space.
- **Approval type:** none.
- **Boxed:** the epic title and its scope list of stories.
- **Proves:** the epic and its stories exist in Jira. The epic status shows To Do while its stories show Done (screenshot 11); this is a status mismatch to be aware of.

### 11. `11-jira-scrum-5-child-stories-and-release-comment-highlighted.png`
- **Step:** the child work items of SCRUM-5 and the release comment.
- **Approval type:** the comment says the workflow had human approval at each step. This is a written statement, not a platform record.
- **Who approved:** Chetna wrote the comment.
- **Boxed:** yellow: the child stories (SCRUM-7 to SCRUM-11 shown, 10 in total) and the comment. Red: the sentence "8 separate CodeMie assistants with human approval at each step".
- **Proves:** the stories are done and the release (tests, PR link) was recorded on the epic. Do not use the red sentence as proof of approvals; use screenshots 4, 5 and 6.

### 12. `12-codemie-analytics-token-usage-highlighted.png`
- **Step:** the CodeMie Analytics dashboard (no time filter selected).
- **Approval type:** none.
- **Boxed:** total money spent ($6.32), CLI cost ($6.32), total tokens (10,620,045), LLM input tokens (52,797), LLM output tokens (134,116) and CLI invocations (277).
- **Proves:** the usage was recorded as CLI usage, which matches the Code step done with the Claude Code CLI through CodeMie. The platform shows 0 workflow invocations in this view, so do not use it as proof of workflow runs.

### 13. `13-github-ci-backend-and-e2e-tests-pass-highlighted.png`
- **Step:** the Checks tab of pull request #2 (GitHub Actions workflow "CI").
- **Approval type:** none.
- **Boxed:** the green check on commit `f603903`, the two jobs `backend-tests` and `e2e-tests` (both passed), and "succeeded on Oct 23 in 44s".
- **Proves:** the automated backend and end-to-end tests passed on the pull request. The job log was empty when captured, so the counts (backend 56, Playwright 15) are not visible here. They are in the PR text (screenshot 9) and in `docs/test-and-build-report.md`.

## Not captured in this folder
- A local terminal screenshot of `npm test` (counts visible). The GitHub CI result above is the evidence used instead.
