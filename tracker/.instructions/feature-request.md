# Feature Request — Handling Algorithm

## Rules

- Use business language for Feature Requests (business capabilities), e.g., "View Agreement", "Edit Agent Prompt", "Calculate Tax".
- Time reporting not allowed (use sub-tasks in Dev Stories).
- Documentation in comments.md (Documentation-in-Comments Rule).
- BA-SUB and SA-SUB created in pairs (2 pairs total: Analysis + Design stages).
- UX-SUB is optional and created alongside BA/SA when the Feature includes at least one of the following:
  - New or changed user-facing screens, flows, or interaction steps
  - UX/UI design updates (layouts, components, style guide, or visual assets)
  - User-facing content changes requiring UX review (labels, messages, microcopy)
  - New or modified accessibility or usability requirements
- Cannot skip stages - must progress through all statuses in order.
- Epic links must be bidirectional and consistent.

## Status Transitions

**Allowed Transitions**:
- New → Open
- Open → Analysis
- Analysis → In Development
- In Development → Waiting for Implementation
- Waiting for Implementation → Resolved
- Resolved → Closed

**Terminal Statuses**: Closed

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Register the feature request and capture initial metadata.
- **Responsible roles**: Project Owner, Business Analyst.
- Set assignee to ticket creator.
- Review related documentation and similar feature requests.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Analyze and split into child tickets (BA/SA sub-tasks, Epics) when applicable.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.
- Move to Open when DoD to move to Open is met.

**DoD to move to Open**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Assignee set to creator
- [ ] Related documentation reviewed
- [ ] Similar feature requests reviewed
- [ ] Blockers identified and recorded (links or question)
- [ ] Required fields validated (status, assignee, priority, dates)
- [ ] Feature scope defined in business terms

- IF ticket missing THEN create FEATURE-XXX at tracker root.
- Fill required fields for the new Feature (status, assignee, priority, dates).
- Add required links (Epic links, relates-to, goes-to/comes-from if applicable) and ensure links to tracker/.link-index.csv.
- IF required fields missing THEN complete them.
- IF link needs to be created THEN create it.
- IF documentation exists THEN link in comments.md.
- THEN move to Open.

## Status: Open

- **Stage goal**: Plan analysis work and establish initial links.
- **Responsible roles**: Business Analyst, Solution Architect.

- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- ELSE plan work in comments.md.
- IF Epic known THEN add bidirectional Epic link (is-contained-in-Feature / Feature-Contains).
- IF Feature created from Bug THEN add goes-to / comes-from links.
- Validate Epic link bidirectional consistency.

**DoD to move to Analysis stage**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Business Case defined
- [ ] Acceptance and Evaluation Criteria prepared by Project Owner
- [ ] Epic links established (bidirectional, if Epic known)
- [ ] Work plan documented in comments.md

- IF DoD to move to Analysis met THEN create BA-SUB-001 and SA-SUB-001 sub-tasks for ANALYSIS stage.
- IF Feature meets UX-SUB criteria THEN create UX-SUB-001 sub-task for ANALYSIS stage.
- For each new sub-task, fill required fields (status, assignee, priority) and add links to tracker/.link-index.csv to the Feature.
- THEN move to Analysis.

## Status: Analysis

- **Stage goal**: Perform requirements analysis and produce analysis deliverables.
- **Responsible roles**: Business Analyst, Solution Architect.

- Study documentation and related tickets.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF BA-SUB-001 or SA-SUB-001 not Closed THEN wait for completion.
- IF UX-SUB-001 exists AND not Closed THEN wait for completion.
- IF blocked by dependency THEN add blocking link to tracker/.link-index.csv (link_type: Blocks), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF lower-priority blocker blocks higher-priority Feature THEN raise blocker priority.

**DoD to move to In Development**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] BA-SUB-001 (ANALYSIS) Closed with:
  - Finite set of business requirements defined
  - Impact to end-to-end business processes analyzed
  - Changes in access restrictions defined
  - Assumptions and risks documented
  - Request rate and data size changes evaluated
  - All requirements approved by SA and Project Owner
- [ ] SA-SUB-001 (ANALYSIS) Closed with:
  - Affected services and interfaces identified
  - General implementation approach formulated
  - Technology stack defined
  - General migration approach defined
- [ ] UX-SUB-001 (ANALYSIS) Closed with (if UX-SUB-001 exists):
  - UX analysis complete and documented
  - UX requirements consistent with business requirements
  - UX analysis consistent with solution architecture
  - UX artifacts stored/linked (flows, wireframes, personas as applicable)
  - BA-SUB-001 and SA-SUB-001 in Resolved status
- [ ] All links registered in tracker/.link-index.csv

- WHEN DoD met AND all required sub-tasks Closed THEN move to In Development.

## Status: In Development

- **Stage goal**: Complete detailed design activities and prepare implementation artifacts.
- **Responsible roles**: Business Analyst, Solution Architect.

- Create BA-SUB-002 and SA-SUB-002 sub-tasks for DESIGN stage (if not exist).
- IF Feature meets UX-SUB criteria THEN create UX-SUB-002 sub-task for DESIGN stage (if not exist).
- For each new sub-task, fill required fields (status, assignee, priority) and add links to tracker/.link-index.csv to the Feature.
- IF BA-SUB-002 or SA-SUB-002 not Closed THEN wait for completion.
- IF UX-SUB-002 exists AND not Closed THEN wait for completion.
- IF blocked by dependency THEN add blocking link to tracker/.link-index.csv (link_type: Blocks), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- IF lower-priority blocker blocks higher-priority Feature THEN raise blocker priority.

**DoD to move to Waiting for Implementation**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] BA-SUB-002 (DESIGN) Closed with:
  - Detailed requirements: logic flow, UI mocks, API specs, data structures
  - Migration procedure described in detail
  - Epics created and linked
  - Developer Stories created and linked
  - All requirements approved by Project Owner, SA, Lead Developers
- [ ] SA-SUB-002 (DESIGN) Closed with:
  - All API endpoints identified with required changes
  - Architectural approach for each Use Case defined
  - Non-functional requirements defined for developers
  - Infrastructure changes identified and communicated
  - Migration procedure described step-by-step
- [ ] UX-SUB-002 (DESIGN) Closed with (if UX-SUB-002 exists):
  - UX design complete and documented
  - UX design consistent with business requirements and solution architecture
  - UI specifications and graphics completed (screens, components, style guide)
  - UX assets linked in comments.md
  - BA-SUB-002 and SA-SUB-002 in Resolved status
- [ ] All links registered in tracker/.link-index.csv

- WHEN DoD met AND all required sub-tasks Closed THEN move to Waiting for Implementation.

## Status: Waiting for Implementation

- **Stage goal**: Create and assign Developer Stories for implementation.
- **Responsible roles**: Business Analyst, Architect, Tech Lead.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All Developer Stories created and nested under FEATURE-XXX
- [ ] All Developer Stories assigned to appropriate developers
- [ ] Epic links set in all Developer Stories
- [ ] All links registered in tracker/.link-index.csv
- [ ] ALL linked Developer Stories reach Closed status (automatic)

- IF Developer Stories missing THEN create and nest them under FEATURE-XXX.
- For each new Developer Story, fill required fields (status, assignee, priority) and add bidirectional Contains/is-contained-in links.
- FOR each Developer Story created ADD bidirectional Contains/is-contained-in links.
- Ensure Epic links are set in Developer Stories (inherit from Feature).
- Assign each Developer Story to appropriate developer.
- WHEN all Developer Stories created THEN monitor their progress (stay in this status).

## Status: Resolved

- **Stage goal**: Confirm all linked stories are closed and finalize resolution.
- **Responsible roles**: Project Owner, Architect.

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.
- Automatically entered when ALL linked Developer Stories reach Closed status.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- IF resolution not set THEN set Done/Canceled/Duplicated.
- THEN move to Closed when ready to archive.

## Status: Closed

- **Stage goal**: Archive the feature request.
- **Responsible roles**: Project Owner.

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

