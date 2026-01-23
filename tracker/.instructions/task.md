# Task — Handling Algorithm

## Rules

- Use Task for user-requested ad-hoc work.
- No time reporting (use sub-tasks in Stories instead).
- If implementation work is needed, create a Developer Story instead.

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

- **Stage goal**: Register the task and capture required metadata and links.
- **Responsible roles**: Requester, Assignee.
- Set assignee to ticket creator.
- Review related documentation and similar tasks.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Analyze and split into child tickets when possible.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.
- Move to Open when DoD to move to Open is met.

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Related documentation and similar tasks reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)
- [ ] Task scope clearly defined

- IF ticket missing THEN create TASK-XXX at most specific parent (else root).
- Fill required fields for the new Task (status, assignee, priority, dates).
- Add required links (relates-to, blocks/is-blocked-by, goes-to/comes-from as applicable) and ensure links to tracker/.link-index.csv.
- IF required fields missing THEN complete them.
- IF link needs to be created THEN create it.
- IF related tickets exist THEN add links to tracker/.link-index.csv.
- IF documentation exists THEN link in comments.md.

## Status: Open

- **Stage goal**: Plan the work and prepare to start execution.
- **Responsible roles**: Assignee.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Clear request and scope defined
- [ ] Acceptance criteria prepared
- [ ] Execution plan created in comments.md
- [ ] Work items created (if work > 2-4 hours)
- [ ] Related documentation linked in comments.md (when exists)
- [ ] List of deliverables defined in the Acceptance Criteria

- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- ELSE create execution plan in comments.md.
- IF work too large (> 4-8 hours) THEN decompose into WORK-XXX sub-tasks.
- For each new Work Item, fill required fields (status, assignee, priority) and add links to tracker/.link-index.csv to the Task.
- IF work needs Developer Story (implementation) THEN create Developer Story instead.
- Assign owner (required).

## Status: In Progress

- **Stage goal**: Execute task work and report progress.
- **Responsible roles**: Assignee.

- Execute work and update comments.md.
- IF work items exist THEN monitor their progress.
- IF ALL work items Closed THEN prepare for resolution.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Acceptance criteria met and documented
- [ ] All required deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] All work items (if any) Closed
- [ ] Work results documented in comments.md

## Status: Resolved

- **Stage goal**: Manage blockers and prepare for closure.
- **Responsible roles**: Assignee.

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Verify acceptance criteria and work items completion.
- IF not blocked AND doesn't block others THEN ready to move to Closed.
- Set resolution.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)
- [ ] Ticket doesn't block others (all dependent tickets unblocked or resolved)


## Status: Closed

- **Stage goal**: Archive the completed task.
- **Responsible roles**: Assignee.

- Archive only; no edits.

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

