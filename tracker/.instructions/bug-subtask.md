# Bug Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.
- Link to related test evidence in comments.md.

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

- **Stage goal**: Validate defect details and prepare to fix.
- **Responsible roles**: Developer (Assignee), QA Engineer.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Specific unsatisfied requirement identified OR detailed error message provided
- [ ] Steps to reproduce documented
- [ ] Expected vs actual behavior described
- [ ] Environment details captured
- [ ] Application logs attached
- [ ] Fix plan created in comments.md

- IF ticket missing THEN create BUG-SUB-XXX under DEV-STORY-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Story (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- ELSE create plan in comments.md.
- IF scope too large THEN split into additional BUG-SUB sub-tasks.
- IF test evidence exists THEN link in comments.md.

## Status: In Progress

- **Stage goal**: Implement fix and document root cause.
- **Responsible roles**: Developer (Assignee).

- Implement fix; document root cause in comments.md.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Fix implemented and tested
- [ ] Root cause documented
- [ ] Regression test performed
- [ ] Time reported in subtask frontmatter
- [ ] All links registered in tracker/.link-index.csv

## Status: Resolved

- **Stage goal**: QA verification and blocker management.
- **Responsible roles**: QA Engineer, Developer (Assignee).

- QA verifies fix and records evidence.
- IF this ticket blocks any other tickets with the source_role=Blocks link(s) THEN remove these links from tracker/.link-index.csv.
- IF not blocked THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Fix verified by QA
- [ ] Ticket not blocked (no active `blocks` links)


## Status: Closed

- **Stage goal**: Archive the completed bug sub-task.
- **Responsible roles**: QA Engineer.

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

