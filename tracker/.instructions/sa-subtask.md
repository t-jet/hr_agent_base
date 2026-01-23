# SA Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.
- Use parent component and priority.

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
- Review related documentation and parent Feature context.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Parent Feature context reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)

- Move to Open.

## Status: Open

- **Stage goal**: Start architecture analysis/design work once prerequisites are met.
- **Responsible roles**: Solution Architect (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Business requirements available
- [ ] Acceptance criteria prepared
- [ ] Architecture plan created in comments.md
- [ ] Related documentation linked in comments.md (when exists)
- [ ] List of deliverables defined in the Acceptance Criteria

- IF ticket missing THEN create SA-SUB-XXX under FEATURE-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Feature (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- create plan in comments.md.
- IF scope too large THEN split into additional SA-SUB at same level.
- IF related documentation exists THEN link in comments.md.

## Status: In Progress

- **Stage goal**: Define architecture approach, risks, and dependencies.
- **Responsible roles**: Solution Architect (Assignee).

- Review state and comments of BA-SUB and UX-SUB.
- Study documentation changes introduced by BA/UX sub-tasks.
- Collaborate with BA/UX via Question sub-tasks when needed.
- Document architecture approach, risks, and dependencies in comments.md.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All required deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] Architecture approach documented in comments.md with links to deliverables when applicable
- [ ] Time reported in subtask frontmatter

**For ANALYSIS Stage (SA-SUB-001)**:

- [ ] Affected services and interfaces identified
- [ ] General implementation approach formulated
- [ ] Technology stack defined
- [ ] General migration approach defined
- [ ] BA-SUB-001 and UX-SUB-001 created and in In Progress or later (if UX-SUB exists)

**For DESIGN Stage (SA-SUB-002)**:

- [ ] All API endpoints identified with required changes
- [ ] Architectural approach for each Use Case defined
- [ ] Non-functional requirements defined for developers
- [ ] Infrastructure changes identified and documented
- [ ] Migration procedure described step-by-step
- [ ] BA-SUB-002 and UX-SUB-002 created and in In Progress or later (if UX-SUB exists)

## Status: Resolved

- **Stage goal**: Wait for cross-sub-task resolution, manage blockers, verify approvals.
- **Responsible roles**: Solution Architect (Assignee), Project Owner.

- Create QUESTION tickets for each required approval (Project Owner, BA, and others as applicable)
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Wait for BA-SUB and UX-SUB (if exists) to reach Resolved status.
- Confirm approvals and completeness.
- IF not blocked AND BA/UX sub-tasks in Resolved THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)
- [ ] Ticket doesn't block others (all dependent tickets unblocked or resolved)
- [ ] BA-SUB and UX-SUB (if exists) in Resolved status
- [ ] All approvals obtained (all created QUESTION tickets in terminal status)


## Status: Closed

- **Stage goal**: Archive the completed SA sub-task.
- **Responsible roles**: Solution Architect (Assignee).

- Terminal status, Archive only; no edits.

## Status: Blocked

- **Stage goal**: Verify blocking condition remains, maintain blocker links and priorities, and return to prior status when unblocked.
- **Responsible roles**: Current assignee.

- Confirm blocker and prior status are documented in comments.md (include blocker ID and prior status).
- Verify blocking link exists in tracker/.link-index.csv (where target_ticket = this ticket, link_type = Blocks).
- Do not create new blocker links in this status; they must be created when the block is identified.
- IF blocking link missing THEN create QUESTION-XXX addressed_to appropriate role, add blocking link to this question, create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), and remain Blocked.
- Query tracker/.link-index.csv for blocking links (where target_ticket = this ticket, link_type = Blocks).
- For each blocker found, check blocker ticket status:
  - IF blocker status IN `Closed`, `Done`, `Canceled`, `Rejected`, `Duplicated` THEN remove blocking link from tracker/.link-index.csv (by link_id) and return to prior status.
  - IF blocker still active AND blocker priority lower than this ticket priority THEN raise blocker priority to match.
- IF all blocking links removed THEN return to prior status documented in comments.

