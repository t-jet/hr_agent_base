# UX Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.
- Use parent component and priority.
- UX sub-task is optional and created only when the Feature includes at least one of the following:
  - New or changed user-facing screens, flows, or interaction steps
  - UX/UI design updates (layouts, components, style guide, or visual assets)
  - User-facing content changes requiring UX review (labels, messages, microcopy)
  - New or modified accessibility or usability requirements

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

- **Stage goal**: Start UX analysis/design work once prerequisites are met.
- **Responsible roles**: UX Designer (Assignee).

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Business case defined
- [ ] Acceptance criteria prepared
- [ ] UX plan created in comments.md
- [ ] Related documentation linked in comments.md (when exists)
- [ ] List of deliverables defined in the Acceptance Criteria

- IF ticket missing THEN create UX-SUB-XXX under FEATURE-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add required links to parent Feature (in tracker/.link-index.csv).
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Move to In Progress.

## Status: In Progress

- **Stage goal**: Produce UX specifications and design artifacts aligned with requirements and architecture.
- **Responsible roles**: UX Designer (Assignee).

- Review state and comments of BA-SUB and SA-SUB.
- Study documentation changes introduced by BA/SA sub-tasks.
- Collaborate with BA/SA via Question sub-tasks when needed.
- Document UX findings, flows, and design decisions in comments.md.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All required deliverables completed
- [ ] Related documents in the `docs/document-index.md` analyzed and modified to incorporate ticket results
- [ ] `docs/document-index.md` updated for changes in deliverables
- [ ] All document changes documented in comments.md
- [ ] UX findings documented in comments.md with links to deliverables when applicable
- [ ] Time reported in subtask frontmatter

**For ANALYSIS Stage (UX-SUB-001)**:

- [ ] UX analysis complete and documented
- [ ] UX requirements consistent with business requirements
- [ ] UX analysis consistent with solution architecture
- [ ] UX artifacts stored/linked (flows, wireframes, personas as applicable)
- [ ] BA-SUB-001 and SA-SUB-001 created and in In Progress or later

**For DESIGN Stage (UX-SUB-002)**:

- [ ] UX design complete and documented
- [ ] UX design consistent with business requirements and solution architecture
- [ ] UI specifications and graphics completed (screens, components, style guide)
- [ ] UX assets linked in comments.md
- [ ] BA-SUB-002 and SA-SUB-002 created and in In Progress or later

## Status: Resolved

- **Stage goal**: Wait for cross-sub-task resolution, manage blockers, verify approvals.
- **Responsible roles**: UX Designer (Assignee), Business Analyst, Solution Architect.

- Create QUESTION tickets for each required approval (Project Owner, BA, SA, and others as applicable)
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Wait for BA-SUB and SA-SUB to reach Resolved status.
- Confirm approvals and completeness.
- IF not blocked AND BA/SA sub-tasks in Resolved THEN ready to move to Closed.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)
- [ ] Ticket doesn't block others (all dependent tickets unblocked or resolved)
- [ ] BA-SUB and SA-SUB in Resolved status
- [ ] All approvals obtained (all created QUESTION tickets in terminal status)


## Status: Closed

- **Stage goal**: Archive the completed UX sub-task.
- **Responsible roles**: UX Designer (Assignee).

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
