# Resource Request — Handling Algorithm

## Rules

- Use for skills not available in current agents.
- All decision notes in comments.md.

## Status Transitions

**Allowed Transitions**:
- New → Open, Blocked
- Open → Under Review, Blocked
- Under Review → Approved, Rejected, Blocked
- Approved → In Progress, Blocked
- In Progress → Resolved, Blocked
- Resolved → Closed
- Blocked → New, Open, Under Review, Approved, In Progress (returns to previous status)

**Terminal Statuses**: Closed, Rejected

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Register the resource need and complete request details.
- **Responsible roles**: Requester, Architect.
- Set assignee to ticket creator.
- Review related documentation and resource requests.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.
- Move to Open when DoD to move to Open is met.

**DoD to move to Under Review**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Role definition complete
- [ ] Responsibilities listed (minimum 3)
- [ ] Required skills defined with proficiency levels
- [ ] Expected deliverables defined
- [ ] Context explaining need documented

- IF ticket missing THEN create RESOURCE-REQ-XXX at tracker root.
- Fill required fields for the new request (status, assignee, priority, dates).
- Add required links (relates-to, requested-by) and ensure links to tracker/.link-index.csv.
- Use tracker/RESOURCE-REQ-TEMPLATE.md as base.
- IF link needs to be created THEN create it.
- IF request driven by parent ticket THEN add links to tracker/.link-index.csv.
- IF documentation exists THEN link in comments.md.

## Status: Open

- **Stage goal**: Validate readiness and prepare request for review.
- **Responsible roles**: Architect.

**DoD to move to Under Review**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Request completeness validated
- [ ] All required fields completed
- [ ] Blockers resolved

- Review request completeness and required fields.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- WHEN DoD to move to Under Review met THEN move to Under Review.

## Status: Under Review

- **Stage goal**: Validate request completeness and feasibility.
- **Responsible roles**: Architect, HR.

**DoD to move to Approved or Rejected**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Request feasibility assessed
- [ ] Resource requirements validated
- [ ] Approval decision documented in comments.md

- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- ELSE assign to HR or Architect and validate completeness.

## Status: Approved

- **Stage goal**: Confirm approval and delivery approach.
- **Responsible roles**: Architect, HR.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Scope and delivery approach confirmed
- [ ] Resource creation plan documented in comments.md

- Confirm scope and delivery approach.

## Status: In Progress

- **Stage goal**: Create/configure the requested resource.
- **Responsible roles**: HR.

- HR creates/configures resource.

**DoD to move to Resolved**:

- [ ] Resource created and configured
- [ ] Resource capabilities validated

## Status: Resolved

- **Stage goal**: Register the resource and prepare for closure.
- **Responsible roles**: HR, Architect.

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Register resource in available_resources.md.
- IF not blocked AND doesn't block others THEN ready to move to Closed.
- Set resolution.

**DoD to move to Closed**:

- [ ] Ticket not blocked (no active is-blocked-by links)
- [ ] Ticket doesn't block others (all dependent tickets unblocked or resolved)
- [ ] Resource registered in available_resources.md


## Status: Closed

- **Stage goal**: Archive the fulfilled request.
- **Responsible roles**: HR.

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

## Status: Rejected

- **Stage goal**: Record rejection rationale and close out request.
- **Responsible roles**: Architect, HR.

- Record rationale in comments.md.

