# Design Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.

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

- **Stage goal**: Start design work once prerequisites are satisfied.
- **Responsible roles**: Designer/Architect (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Acceptance criteria prepared
- [ ] Developer Story in Grooming
- [ ] Design plan created in comments.md
- [ ] Related documentation linked in comments.md (when exists)
- [ ] List of deliverables defined in the Acceptance Criteria

- IF ticket missing THEN create DESIGN-XXX under DEV-STORY-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Story (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- create plan in comments.md.
- IF scope too large THEN split into additional DESIGN sub-tasks.
- IF design docs exist THEN link in comments.md.

## Status: In Progress

- **Stage goal**: Produce design notes and estimates.
- **Responsible roles**: Designer/Architect (Assignee).

- Analyze requirements and work done in the BA-SUB, SA-SUB and UX-SUB sub-tasks
- Identify best available resources for implementation, if there are no matches, create a new RESOURCE-REQ ticket to get new resource, add blocking link to tracker/.link-index.csv (link_type: Blocks), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Produce design notes and estimates in comments.md.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All required resources available
- [ ] All required deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] ALL sub-tasks created for parent Story with proper responsible persons identified from `resources/available_resources.md`
- [ ] Review sub-task assigned to different responsible person (not implementer)
- [ ] Implementation approach documented
- [ ] Estimates completed (story points + hours for each sub-task)
- [ ] Design notes recorded
- [ ] Time reported in subtask frontmatter
- [ ] All links registered in tracker/.link-index.csv

## Status: Resolved

- **Stage goal**: Manage blockers and prepare for closure.
- **Responsible roles**: Designer/Architect (Assignee).

- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Confirm completeness and handoff.
- IF not blocked AND doesn't block others THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)

## Status: Closed

- **Stage goal**: Archive the completed design sub-task.
- **Responsible roles**: Designer/Architect (Assignee).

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

