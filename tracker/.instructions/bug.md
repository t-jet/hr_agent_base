# Bug (Production/UAT) — Handling Algorithm

## Rules

- Time reporting not allowed.

## Status Transitions

**Allowed Transitions**:
- New → Open
- Open → In Progress
- In Progress → Resolved
- Resolved → Closed

**Terminal Statuses**: Closed

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Triage the bug, ensure readiness, and move to Open.
- **Responsible roles**: Creator (Assignee).
- Set assignee to ticket creator.
- Review related documentation and similar defects.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Related documentation and similar defects reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)

- Move to Open.

## Status: Open

- **Stage goal**: Capture defect details and prepare to investigate.
- **Responsible roles**: QA Engineer, Developer (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Repro steps documented
- [ ] Environment identified
- [ ] Expected vs actual behavior described
- [ ] Application logs attached (when available)

- Apply critical thinking and ask questions.
- IF ticket missing THEN create BUG-XXX at tracker root.
- Fill required fields for the new Bug (status, assignee, priority, dates).
- Add required links (goes-to/comes-from, relates-to, blocks/is-blocked-by as applicable) and ensure links to tracker/.link-index.csv.
- IF required fields missing THEN complete them.
- IF link needs to be created THEN create it.
- IF bug leads to new capability THEN add goes to / comes from links to Feature.
- IF documentation exists THEN link in comments.md.

## Status: In Progress

- **Stage goal**: Investigate, implement fix, and document root cause.
- **Responsible roles**: Developer (Assignee).

- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF blocked by dependency THEN add blocking link to tracker/.link-index.csv (link_type: Blocks), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF lower-priority blocker blocks higher-priority Bug THEN raise blocker priority.
- ELSE investigate root cause and document in comments.md.
- Apply fix and document implementation.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Root cause identified and documented
- [ ] Fix implemented and documented
- [ ] Fix tested and verified

## Status: Resolved

- **Stage goal**: QA verification, manage blockers, and prepare for closure.
- **Responsible roles**: QA Engineer, Developer (Assignee).

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- QA verifies fix and records verification evidence.
- IF not blocked AND doesn't block others AND fix verified THEN ready to move to Closed.
- Set resolution: Done/Rejected/Canceled/Duplicated.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)
- [ ] Ticket doesn't block others (all dependent tickets unblocked or resolved)
- [ ] Fix verified by QA


## Status: Closed

- **Stage goal**: Archive the verified bug.
- **Responsible roles**: QA Engineer.

- Archive only; no edits.

