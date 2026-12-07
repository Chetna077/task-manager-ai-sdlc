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

## Not captured in this folder
- Test results (backend 56 of 56, Playwright 15 of 15): see `tests/reports/` and `docs/test-and-build-report.md`.
- Token usage and the Jira and pull request pages (SCRUM-5, pull request #2): not captured in this set.
