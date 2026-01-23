# Question Sub-Task — Handling Algorithm

## Rules

- Parent ticket is AUTOMATICALLY blocked until question resolved.
- Time reporting required in sub-task (estimated_hours, time_spent_hours).
- Use concise, unambiguous questions.
- ALWAYS document research done before asking.
- MANDATORY: Copy resolved Q&A to project_qa.md (any agent can do this).
- Questions can be children of ANY ticket or sub-task.
- Addressee must be specific (agent name, role, or "Project Owner").
- Never guess - always ask when unclear.

## Status Transitions

**Allowed Transitions**:
- New → Open, Blocked
- Open → In Progress, Blocked
- In Progress → Clarification, Resolved, Canceled, Blocked
- Clarification → Clarified, Blocked
- Clarified → Clarification, Resolved, Blocked
- Resolved → Closed
- Blocked → Open, In Progress, Clarification, Clarified (returns to previous status)

**Terminal Statuses**: Closed, Canceled

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Triage the question and ensure readiness to research.
- **Responsible roles**: Creator (Assignee).
- Set assignee to ticket creator.
- Review related documentation and parent context.
- Apply critical thinking; if ambiguity exists, refine the question.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).

**DoD to move to Open or Blocked**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Parent ticket context reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates, addressed_to)

- Move to Open.

## Status: Open

- **Stage goal**: Formulate and document the question with required research.
- **Responsible roles**: Requester, Addressee.

**DoD to move to In Progress or Blocked**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Question clearly formulated
- [ ] Research done before asking:
  - [ ] Checked tracker/project_qa.md for similar questions
  - [ ] Reviewed open QUESTION-XXX folders for duplicates
  - [ ] Checked relevant documentation in docs/ folder
  - [ ] Reviewed relevant code/implementation files
  - [ ] Reviewed parent ticket comments and links
- [ ] Addressee identified (specific agent/role or "Project Owner")
- [ ] Research documented in "Research Done" section

- IF ticket missing THEN create QUESTION-XXX under parent ticket.
- Fill required fields for the new Question (status, assignee, addressed_to, priority, dates).
- Add required links to parent (is-blocked-by/blocks in tracker/.link-index.csv).
- Apply critical thinking before asking.
- Document ALL research done in "Research Done" section.
- Fill required fields: title, description, addressed_to, assignee (set to addressee).
- Create blocking link in tracker/.link-index.csv (source_ticket=this question, target_ticket=parent, link_type=Blocks).
- Parent ticket automatically Blocked until question resolved.
- IF addressee is "Project Owner" THEN notify human required.
- Move to In Progress when research documented.

## Status: In Progress

- **Stage goal**: Research and draft a complete answer, or request clarification if question is unclear.
- **Responsible roles**: Addressee.

**DoD to move to Clarification, Resolved, or Canceled**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] IF answer can be provided: Answer formulated with sufficient context
- [ ] IF answer can be provided: Answer documented in comments.md or "Answer" section
- [ ] IF answer can be provided: Supporting references provided (when applicable)
- [ ] IF clarification needed: Clarification request documented in comments.md
- [ ] Time reported in subtask frontmatter

- Addressee reviews question and research done.
- Check tracker/project_qa.md again for precedent.
- Apply critical thinking and ask questions.
- IF question is clear AND answer can be formulated:
  - Formulate complete answer with additional context or references.
  - Add answer in comments.md or "Answer" section.
  - Move to Resolved.
- IF question is unclear OR needs more context from requester:
  - Document what clarification is needed in comments.md.
  - Reassign to requester (original creator).
  - Move to Clarification.
- IF you need more context from other team members listed in the `resources/available_resources.md` (not requester) THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this question, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.

- IF question no longer relevant:
  - Document rationale in comments.md.
  - Move to Canceled.

## Status: Clarification

- **Stage goal**: Requester provides additional context or clarification requested by addressee.
- **Responsible roles**: Requester (original question creator).

**DoD to move to Clarified**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Clarification request reviewed
- [ ] Additional context/information provided in comments.md
- [ ] All addressee questions answered
- [ ] Time reported in subtask frontmatter

- Assignee is the original question creator (requester).
- Review addressee's clarification request in comments.md.
- Provide additional context, examples, or information requested.
- Add response in comments.md with timestamp.
- Reassign to addressee.
- Move to Clarified.

## Status: Clarified

- **Stage goal**: Addressee re-reviews the question with new context and provides answer or requests more clarification.
- **Responsible roles**: Addressee.

**DoD to move to Clarification or Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Additional context reviewed
- [ ] IF answer can be provided: Answer formulated with sufficient context
- [ ] IF answer can be provided: Answer documented in comments.md or "Answer" section
- [ ] IF more clarification needed: New clarification request documented
- [ ] Time reported in subtask frontmatter

- Addressee reviews new context provided by requester.
- IF sufficient information now available:
  - Formulate complete answer with references.
  - Add answer in comments.md or "Answer" section.
  - Move to Resolved.
- IF still need more clarification:
  - Document additional clarification needed in comments.md.
  - Reassign to requester.
  - Move back to Clarification.

## Status: Resolved

- **Stage goal**: Finalize answer and return the parent ticket to its prior status.
- **Responsible roles**: Addressee, Requester.
- Review answers from linked nested QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this question AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.

**DoD to move to Closed**:

- [ ] Answer documented in comments.md or Answer section
- [ ] Parent ticket returned to prior status (blocking link removed from .link-index.csv)
- [ ] Q&A copied to tracker/project_qa.md (MANDATORY)

- MANDATORY: Copy Q&A to tracker/project_qa.md under appropriate category.
- Remove blocking link from tracker/.link-index.csv (where source_ticket=this question, target_ticket=parent, link_type=Blocks).
- Parent ticket returns to its prior status.
- Set resolution (Done/Canceled).
- Move to Closed.

## Status: Closed

- **Stage goal**: Archive the completed question.
- **Responsible roles**: Requester.

- Terminal status, Archive only; no edits.
- Q&A preserved in project_qa.md.

## Status: Canceled

- **Stage goal**: Record cancellation rationale and return parent to prior status if needed.
- **Responsible roles**: Requester, Addressee.

- Question no longer relevant or duplicate found.
- Record rationale in comments.md.
- Remove blocking link from tracker/.link-index.csv (where source_ticket=this question, target_ticket=parent, link_type=Blocks).
- Return parent ticket to its prior status.

## Status: Blocked

- **Stage goal**: Verify blocking condition remains, maintain blocker links and priorities, and return to prior status when unblocked.
- **Responsible roles**: Current assignee.

- Confirm blocker and prior status are documented in comments.md (include blocker ID and prior status).
- Verify blocking link exists in tracker/.link-index.csv (where target_ticket = this ticket, link_type = Blocks).
- Do not create new blocker links in this status; they must be created when the block is identified.
- IF blocking link missing THEN create QUESTION-XXX addressed_to appropriate role, add blocking link to this question, create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this question, link_type=Question, source_role='Asks About', target_role='Has Question'), and remain Blocked.
- Query tracker/.link-index.csv for blocking links (where target_ticket = this ticket, link_type = Blocks).
- For each blocker found, check blocker ticket status:
  - IF blocker status IN `Closed`, `Done`, `Canceled`, `Rejected`, `Duplicated` THEN remove blocking link from tracker/.link-index.csv (by link_id) and return to prior status.
  - IF blocker still active AND blocker priority lower than this ticket priority THEN raise blocker priority to match.
- IF all blocking links removed THEN return to prior status documented in comments.

