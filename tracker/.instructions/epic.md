# Epic (Use Case) — Handling Algorithm

## Rules

- Use business language for Epics (end-to-end scenarios), e.g., "Check room availability", "Sign new agreement with client", "Process customer refund".
- Time reporting not allowed (tracked in Dev Story sub-tasks).
- Documentation in comments.md (Documentation-in-Comments Rule).
- Epics live at root level (NOT nested in Feature Requests).
- Epic links to Feature Request must be bidirectional.
- Epic status automatically advances based on linked Developer Stories.
- One Epic can span multiple Feature Requests (many-to-many).

## Status Transitions

**Allowed Transitions**:
- New → Open
- Open → In Progress
- In Progress → Resolved
- Resolved → Done

**Terminal Statuses**: Done

**Note**: Status transitions are often automatic based on linked Developer Stories.

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Register the epic and link it to its Feature Request.
- **Responsible roles**: Business Analyst, Architect.
- Set assignee to ticket creator.
- Review related documentation and linked Feature Requests.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.
- Move to Open when DoD to move to Open is met.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Business requirement (Feature Request) exists requiring this use case
- [ ] Epic scope clearly defined (end-to-end business scenario)
- [ ] Epic linked to Feature Request (bidirectional FeatureContains links)
- [ ] Required fields validated (status, assignee, priority, dates)
- [ ] First linked Developer Story enters Development (automatic)

- IF ticket missing THEN create EPIC-XXX at tracker root (during Feature Request Analysis).
- Fill required fields for the new Epic (status, assignee, priority, dates).
- Add required links (Feature-Contains/is-contained-in-Feature) and ensure links to tracker/.link-index.csv.
- IF required fields missing THEN complete them.
- IF link needs to be created THEN create it.
- Add link to tracker/.link-index.csv (source_ticket=Feature Request ID, target_ticket=this Epic ID, link_type=FeatureContains, source_role=Feature Contains, target_role=Is Contained In Feature).
- IF documentation exists (requirements/architecture) THEN link in comments.md.
- Validate link exists in tracker/.link-index.csv for Feature Request relationship.
- Monitor linked Developer Stories for status changes.

## Status: Open

- **Stage goal**: Validate epic readiness and await execution start.
- **Responsible roles**: Architect, Business Analyst.

**DoD to move to In Progress**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Linked Developer Stories reviewed
- [ ] Dependencies identified and documented
- [ ] Blockers resolved
- [ ] First linked Developer Story enters Development (automatic)

- Review linked Developer Stories and dependencies.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- WHEN first linked Developer Story enters Development THEN move to In Progress.

## Status: In Progress

- **Stage goal**: Track delivery progress across linked Developer Stories.
- **Responsible roles**: Architect, Tech Lead.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All linked Developer Stories monitored
- [ ] All blockers resolved
- [ ] All linked Developer Stories reach Resolved (automatic)

- Monitor all linked Developer Stories progress.
- IF blocked by dependency THEN add blocking link to tracker/.link-index.csv (link_type: Blocks), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF lower-priority blocker blocks higher-priority Epic THEN raise blocker priority.
- WHEN all linked Developer Stories reach Resolved THEN move to Resolved.

## Status: Resolved

- **Stage goal**: Confirm all linked stories are resolved and prepare to finalize.
- **Responsible roles**: Architect, Project Owner.

**DoD to move to Done**:

- [ ] All linked Developer Stories are Closed
- [ ] All links registered in tracker/.link-index.csv
- [ ] Epic objectives achieved

- Validate all linked Developer Stories are Resolved or Closed.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- IF resolution not set THEN set Done/Canceled/Duplicated.
- WHEN all linked Developer Stories reach Closed THEN move to Done.

## Status: Done

- **Stage goal**: Archive the completed epic.
- **Responsible roles**: Project Owner.

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Archive only; no edits.
- All objectives achieved and verified.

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

