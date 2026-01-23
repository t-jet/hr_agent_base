# Development Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.
- Comments must include list of created/modified/deleted files.
- Development sub-task can move to Closed only after linked CodeReview sub-task is Closed.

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

- **Stage goal**: Start implementation work once prerequisites are satisfied.
- **Responsible roles**: Developer (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Design sub-task resolved
- [ ] Implementation plan created in comments.md
- [ ] Related documentation linked in comments.md (when exists)
- [ ] Acceptance criteria prepared
- [ ] List of deliverables defined in the Acceptance Criteria

- IF ticket missing THEN create DEV-XXX under DEV-STORY-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Story (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- create plan in comments.md.
- IF scope too large THEN split into additional DEV sub-tasks.
- IF related docs exist THEN link in comments.md.
- Ensure corresponding CodeReview sub-task exists and is linked via bidirectional relates-to.

## Status: In Progress

- **Stage goal**: Implement changes and document progress and decisions.
- **Responsible roles**: Developer (Assignee).

- Implement changes; update tests as needed.
- Record decisions in comments.md.
- List created/modified/deleted files in comments.md.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All code committed to repository
- [ ] Implementation complete and ready for review
- [ ] Code follows project standards
- [ ] All external connections has configurable timeout
- [ ] Test coverage as per project requirements
- [ ] Unit tests are really unit tests (no external connections)
- [ ] All unit tests passed
- [ ] List of created/modified/deleted files documented in comments.md
- [ ] Time reported in subtask frontmatter
- [ ] All required deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] All links registered in tracker/.link-index.csv
- [ ] CodeReview sub-task created and relates-to link established

## Status: Resolved

- **Stage goal**: Manage blockers, trigger code review, and prepare for closure.
- **Responsible roles**: Developer (Assignee).

- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Block Development sub-task on CodeReview: add is-blocked-by/blocks links between DEV and CODEREVIEW.
- Move CodeReview sub-task to Open and assign reviewer.
- Ensure review readiness.
- IF not blocked THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)


## Status: Closed

- **Stage goal**: Archive the completed development sub-task.
- **Responsible roles**: Developer (Assignee).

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

