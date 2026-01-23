# CodeReview Sub-Task — Handling Algorithm

## Rules

- Time reporting required in sub-task.

## Status Transitions

**Allowed Transitions**:
- New → Open, Blocked
- Open → Correction, Closed, Blocked
- Correction → Corrected, Blocked
- Corrected → Correction, Closed, Blocked
- Blocked → Open, Correction, Corrected (returns to previous status)

**Terminal Statuses**: Closed

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Create and prepare the review task and keep it blocked until development is ready.
- **Responsible roles**: Story Owner, Reviewer (Architect/Business Analyst).
- Set assignee to ticket creator.
- Review related Development sub-task and parent Story context.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.
- Move to Open when DoD to move to Open is met.

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to reviewer (Lead Developer/Architect/Business Analyst/..., NOT reviewed ticket implementer)
- [ ] Reviewer assignment follows policy (Architect/Lead Developer for dev work; BA + Architect for UX/UI)
- [ ] Related Development sub-task identified and linked
- [ ] Parent Story context reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)
- [ ] Development sub-task in Resolved status (code committed, PR created)

- IF ticket missing THEN create CODEREVIEW-XXX under DEV-STORY-XXX.
- Fill required fields for the new sub-task (status, assignee, priority, dates).
- Add relates-to links to tracker/.link-index.csv:
  - Link 1: source_ticket=this CODEREVIEW, target_ticket=related DEV sub-task, link_type=RelatesTo
  - Link 2: source_ticket=this CODEREVIEW, target_ticket=parent Story, link_type=RelatesTo
- Set status to New and Blocked by Development sub-task until Development is Resolved.

## Status: Open

- **Stage goal**: Perform the review and decide whether corrections are needed or approval can be granted.
- **Responsible roles**: Reviewer (Architect/Business Analyst).

**DoD to move to Correction or Closed**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Code/design reviewed thoroughly
- [ ] Review findings documented in comments.md
- [ ] Decision made (approve or request corrections)

- Review code/design and log findings in comments.md.
- Apply critical thinking
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- IF review requires changes THEN move to Correction and assign to implementer.
- IF review approved THEN move to Closed and return Development sub-task to its prior status.

## Status: Correction

- **Stage goal**: Apply corrective actions requested by the reviewer.
- **Responsible roles**: Implementer (Developer/UX Designer).

**DoD to move to Corrected**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All requested corrections implemented
- [ ] Corrective actions documented in comments.md
- [ ] Code/design updated and committed

- Assignee is the implementer of the Development sub-task.
- Apply critical thinking
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Implement corrective actions in the Development sub-task.
- Add comment summarizing fixes and responses.
- THEN move to Corrected and reassign to original reviewer.

## Status: Corrected

- **Stage goal**: Re-review corrections and decide on further changes or approval.
- **Responsible roles**: Reviewer (Architect/Business Analyst).

**DoD to move to Correction or Closed**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Corrections re-reviewed
- [ ] Re-review findings documented in comments.md
- [ ] Decision made (approve or request more corrections)

**DoD to move to Closed**:

- [ ] Review completed and approved by reviewer
- [ ] All review comments addressed or follow-up tasks created
- [ ] Code/design meets quality standards
- [ ] All links registered in tracker/.link-index.csv

- Reviewer re-checks implementation.
- IF further changes needed THEN move back to Correction and assign implementer.
- IF satisfied THEN remove blocking link from tracker/.link-index.csv (by link_id) to unblock Development sub-task and move to Closed.

## Status: Closed

- **Stage goal**: Finalize approval, return development to prior status, and archive the review.
- **Responsible roles**: Reviewer, Implementer.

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

