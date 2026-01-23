# TestExec Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.
- No skipping tests; record evidence.

## Status Transitions

**Allowed Transitions**:
- New → Open
- Open → In Progress, Blocked
- In Progress → Resolved, Blocked
- Blocked → Open, In Progress (returns to previous status)
- Resolved → Closed

**Terminal Statuses**: Closed

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Triage the sub-task, validate readiness, and move to Open.
- **Responsible roles**: Creator (Assignee).
- Set assignee to ticket creator.
- Review related documentation and parent Story context.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Parent Story context reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)

- Move to Open.

## Status: Open

- **Stage goal**: Prepare to execute tests once prerequisites are met.
- **Responsible roles**: QA Engineer (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Related TestCase sub-task Closed (test cases developed)
- [ ] Related implementation sub-tasks (DEV, UNITTEST, CODEREVIEW) in Resolved state
- [ ] Test execution plan created in comments.md
- [ ] Test environment validated and ready

- IF ticket missing THEN create TESTEXEC-XXX under DEV-STORY-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Story (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- create plan in comments.md.
- IF scope too large THEN split into additional TESTEXEC sub-tasks.
- IF test evidence exists THEN link in comments.md.

## Status: In Progress

- **Stage goal**: Execute tests, record results, and log defects.
- **Responsible roles**: QA Engineer (Assignee).

- Execute tests; log pass/fail in comments.md.
- IF defects found THEN create BUG-SUB.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All related Test Cases executed
- [ ] Pass/fail status recorded for each test
- [ ] Evidence attached (screenshots, logs, etc.)
- [ ] All defects logged as BUG-SUB tickets
- [ ] Time reported in subtask frontmatter
- [ ] All links registered in tracker/.link-index.csv

## Status: Resolved

- **Stage goal**: Manage blockers and prepare for closure.
- **Responsible roles**: QA Engineer (Assignee).

- Confirm all tests executed and recorded.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- IF not blocked AND doesn't block others THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)

## Status: Closed

- **Stage goal**: Archive the completed test execution sub-task.
- **Responsible roles**: QA Engineer (Assignee).

- Terminal status, Archive only; no edits.

## Status: Blocked

- **Stage goal**: Verify blocking condition remains, maintain blocker links and priorities, and return to prior status when unblocked.
- **Responsible roles**: Current assignee.

- Confirm blocker and prior status are documented in comments.md (include blocker ID and prior status).
- Verify blocking link exists in tracker/.link-index.csv (where target_ticket = this ticket, link_type = Blocks).
- Do not create new blocker links in this status; they must be created when the block is identified.
- IF blocking link missing THEN create QUESTION-XXX addressed_to appropriate role, add blocking link to this question, and remain Blocked.
- Query tracker/.link-index.csv for blocking links (where target_ticket = this ticket, link_type = Blocks).
- For each blocker found, check blocker ticket status:
  - IF blocker status IN `Closed`, `Done`, `Canceled`, `Rejected`, `Duplicated` THEN remove blocking link from tracker/.link-index.csv (by link_id) and return to prior status.
  - IF blocker still active AND blocker priority lower than this ticket priority THEN raise blocker priority to match.
- IF all blocking links removed THEN return to prior status documented in comments.

