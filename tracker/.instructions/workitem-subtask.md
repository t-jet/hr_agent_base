# Work Item Sub-Task — Handling Algorithm

## Rules

- Time reporting REQUIRED in work item (both estimated_hours and time_spent_hours).
- Use parent Task component and priority (inheritance).
- Can assign to different agent than parent Task.
- Work item must complete independently or have clear dependencies.
- Document execution details in comments.md (Documentation-in-Comments Rule).
- NO separate execution plan or summary files.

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

- **Stage goal**: Triage the work item, validate readiness, and move to Open.
- **Responsible roles**: Creator (Assignee).
- Set assignee to ticket creator.
- Review related documentation and parent Task context.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Parent Task context reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)

- Move to Open.

## Status: Open

- **Stage goal**: Start work on the task item once prerequisites are met.
- **Responsible roles**: Assigned contributor.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Parent Task in Open status
- [ ] Work item scope clearly defined
- [ ] Dependencies identified
- [ ] Estimated hours reasonable (< 8 hours)
- [ ] Execution plan created in comments.md
- [ ] Related documentation linked in comments.md (when exists)
- [ ] Acceptance Criteria prepared
- [ ] List of deliverables defined in the Acceptance Criteria

- IF ticket missing THEN create WORK-XXX under TASK-XXX.
- Fill required fields for the new Work Item (status, assignee, priority, dates).
- Add required links to parent Task (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Create execution plan in comments.md.
- IF scope too large (> 8 hours) THEN split into additional WORK sub-tasks.
- IF related documentation exists THEN link in comments.md.
- Assign owner (can differ from parent Task assignee).

## Status: In Progress

- **Stage goal**: Execute work and record progress and time spent.
- **Responsible roles**: Assigned contributor.

- Execute work and update comments.md with progress.
- Record decisions and technical details.
- Update time_spent_hours as work progresses.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] All completion criteria met
- [ ] Time spent recorded
- [ ] Work documented in comments.md
- [ ] All links registered in tracker/.link-index.csv

## Status: Resolved

- **Stage goal**: Manage blockers and prepare for closure.
- **Responsible roles**: Assigned contributor.

- Verify all completion criteria met.
- Confirm time spent recorded accurately.
- IF this ticket blocks any other tickets with the source_role=Blocks link(s) THEN remove these links from tracker/.link-index.csv.
- IF not blocked THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] All completion criteria met.
- [ ] Time spent recorded accurately.
- [ ] Ticket not blocked (no active is-blocked-by links)


## Status: Closed

- **Stage goal**: Archive the completed work item.
- **Responsible roles**: Assigned contributor.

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

