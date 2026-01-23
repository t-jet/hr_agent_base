# Developer Story — Handling Algorithm

## Rules

- Use technical language for Developer Stories, e.g., "Implement OAuth2 authentication service", "Create PostgreSQL connection pool".
- Must finish in one sprint.
- Time reporting only in sub-tasks (not in story itself).
- Documentation in comments.md (Documentation-in-Comments Rule).
- Cannot skip stages - must progress through statuses in order.
- Each DEV sub-task requires a linked CodeReview sub-task.

## Status Transitions

**Allowed Transitions**:
- New → Open
- Open → Analysis, Blocked
- Analysis → Grooming
- Grooming → Development, Blocked
- Development → QA, Blocked
- QA → Deployment, Blocked
- Blocked → Open, Analysis, Grooming, Development, QA, Deployment (returns to previous status)
- Deployment → Resolved
- Resolved → Closed

**Terminal Statuses**: Closed

## Start

- IF status unknown THEN read frontmatter and select matching status section.

## Status: New

- **Stage goal**: Register the story and link it to the Feature/Epic.
- **Responsible roles**: Architect, Tech Lead.

- Set assignee to ticket creator.
- Review related documentation and linked Feature/Epic tickets.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Analyze and split into child tickets when needed.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- Perform actions needed to meet DoD to move to Open.

- IF ticket missing THEN create DEV-STORY-XXX under FEATURE-XXX.
- Fill required fields for the new Story (status, assignee, priority, dates).
- Add required links (Contains/is-contained-in, Epic-Link) and ensure links to tracker/.link-index.csv.
- IF required fields missing THEN complete them.
- IF link needs to be created THEN create it.
- Add Contains link to tracker/.link-index.csv (source_ticket=parent Feature Request, target_ticket=this Story ID, link_type=Contains).
- IF Epic Link missing THEN add Epic-Link field (inherit from Feature Request).
- Ensure Epic link exists in tracker/.link-index.csv (link_type=EpicLink).
- IF documentation exists THEN link in comments.md.

**DoD to move to Open stage**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Feature Request in Waiting for Implementation
- [ ] Epic link identified (if applicable)
- [ ] Technical scope defined
- [ ] Required fields validated (status, assignee, priority, dates)
- [ ] Links to Feature and Epic established

- THEN move to Open.

## Status: Analysis

- **Stage goal**: Clarify technical scope, constraints, and dependencies.
- **Responsible roles**: Architect, Tech Lead.

- Review requirements from parent Feature Request and linked Epic.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- ELSE clarify technical scope and constraints in comments.md.
- Identify technical components and dependencies.

**DoD to move to Grooming**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] DoD met for all BA-SUB and SA-SUB in parent Feature Request (DESIGN stage)
- [ ] Release Notes field filled with meaningful description
- [ ] Technical scope and constraints documented in comments.md
- [ ] Technical components and dependencies identified

- WHEN analysis complete THEN move to Grooming.

## Status: Grooming

- **Stage goal**: Decompose work, define sub-tasks, and estimate effort.
- **Responsible roles**: Tech Lead, Development Team, QA Lead.

- Decompose story into sub-tasks (assignee responsibility).
- Create DESIGN-XXX sub-task (required - for estimation and planning).
- Create DEV-XXX sub-task(s) (required - one or more for implementation).
- For each DEV-XXX, create CODEREVIEW-XXX sub-task(s) and add bidirectional relates-to links between DEV and CODEREVIEW.
- Assign CodeReview reviewers here (NOT implementer): Architect reviews developer work; UX/UI work requires two CodeReview tasks (BA + Architect).
- Set CodeReview status to New and block it on the DEV sub-task until DEV is Resolved.
- Create UNITTEST-XXX sub-task(s) (required - for unit testing).
- Create TESTCASE-XXX sub-task (required - for QA test cases).
- Create TESTEXEC-XXX sub-task (required - for QA execution).
- Create DEVOPS-XXX sub-task (if infrastructure changes needed).
- For each new sub-task, fill required fields (status, assignee, priority) and add links to tracker/.link-index.csv to the Story.
- Confirm story can complete in one sprint.
- IF story too large THEN split into multiple stories.

**DoD to move to Development**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Task description reviewed by all Team Leads (Dev, QA, DevOps)
- [ ] All team members understand task details
- [ ] ALL sub-tasks created (DESIGN, DEV, UNITTEST, CODEREVIEW, TESTCASE, TESTEXEC, DEVOPS as needed)
- [ ] ALL sub-tasks have clear definitions
- [ ] Acceptance criteria defined for all sub-tasks
- [ ] ALL sub-tasks estimated (story points for story, hours for sub-tasks)
- [ ] Story can complete in one sprint confirmed
- [ ] Execution plan created in comments.md
- [ ] Assignee set (required)

- Validate all sub-tasks created and ready.
- Apply critical thinking and ask questions.
- IF questions unresolved THEN do not start work.
- ELSE create execution plan in comments.md.
- IF work too large THEN split into additional Developer Stories.
- Assignee must be set (required).
- WHEN DoD to move to Development met THEN move to Development.

## Status: Open

- **Stage goal**: Triage the story and prepare for analysis.
- **Responsible roles**: Tech Lead, Architect.

**DoD to move to Analysis**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] Story triage completed
- [ ] Related documentation reviewed
- [ ] Blockers identified and documented

- Review documentation and related tickets.
- Apply critical thinking and ask questions.
- IF you need to clarify any question with other team members listed in the `resources/available_resources.md` THEN create QUESTION-XXX, add blocking link to tracker/.link-index.csv (link_type: Blocks), create Question link in tracker/.link-index.csv (source_ticket=QUESTION-XXX, target_ticket=this ticket, link_type=Question, source_role='Asks About', target_role='Has Question'), set status to Blocked until resolved, and record blocker ID and prior status in comments.md.
- Identify blockers and add blocking link to tracker/.link-index.csv (link_type: Blocks).
- WHEN triage complete THEN move to Analysis.

## Status: Development

- **Stage goal**: Implement and review code to reach QA readiness.
- **Responsible roles**: Developers, Reviewer (Architect/BA).

**DoD to move to QA**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] DESIGN sub-task Closed
- [ ] All DEV sub-tasks Closed
- [ ] All UNITTEST sub-tasks Closed
- [ ] All CODEREVIEW sub-tasks Closed (approved)

- Execute DESIGN sub-task first (must close before DEV starts).
- Execute DEV sub-task(s) - implementation work.
- Execute UNITTEST sub-task(s) - unit testing.
- Execute CODEREVIEW sub-task - peer review.
- WHEN all DEV, UNITTEST, and CODEREVIEW sub-tasks Closed THEN move to QA.

## Status: QA

- **Stage goal**: Execute test cases and resolve defects.
- **Responsible roles**: QA Engineer, Developers.

**DoD to move to Deployment**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] All TESTCASE sub-tasks Closed
- [ ] All TESTEXEC sub-tasks Closed
- [ ] All BUG-SUB sub-tasks Closed (if any exist)
- [ ] No open defects

- Execute TESTCASE sub-task - create/update test cases.
- Execute TESTEXEC sub-task - run QA tests.
- IF defects found THEN create BUG-SUB-XXX sub-tasks.
- IF BUG-SUB exists THEN wait for resolution.
- WHEN all TESTCASE, TESTEXEC, and BUG-SUB (if any) Closed THEN move to Deployment.

## Status: Deployment

- **Stage goal**: Deploy changes and validate in target environment.
- **Responsible roles**: DevOps Engineer, Tech Lead.

**DoD to move to Resolved**:

- [ ] Studied related documentation from the `docs/document-index.md`
- [ ] Critical thinking applied
- [ ] All required questions asked and answered
- [ ] DEVOPS sub-task Closed (if exists)
- [ ] Deployment successful and validated
- [ ] Deployment steps documented
- [ ] Target environment verified

- Execute DEVOPS sub-task (if exists).
- Apply deployment and configuration changes.
- Verify deployment successful.
- Document deployment steps in DEVOPS comments.
- WHEN deployment complete AND verified THEN move to Resolved.

## Status: Resolved

- **Stage goal**: Verify completion and prepare for closure.
- **Responsible roles**: Tech Lead, Project Owner.

- Review answers from linked QUESTION tickets: Query tracker/.link-index.csv (WHERE target_ticket = this ticket AND link_type = Question). For each linked QUESTION ticket found: Read QUESTION-XXX/subtask.md Answer section and comments.md. Incorporate findings/decisions into current work.

**DoD to move to Closed**:

- [ ] All sub-tasks Closed
- [ ] Code reviewed and tested
- [ ] Backward compatibility guaranteed OR new major version number increased
- [ ] All acceptance criteria met
- [ ] Deployed to Production successfully
- [ ] Release Notes completed
- [ ] All links registered in tracker/.link-index.csv

- Validate all sub-tasks are Closed.
- IF blocker link exists AND blocker resolved THEN remove blocking link from tracker/.link-index.csv (by link_id).
- Confirm all acceptance criteria met.
- Set resolution (Done/Canceled).
- WHEN DoD to move to Closed met THEN move to Closed.

## Status: Closed

- **Stage goal**: Archive the completed story.
- **Responsible roles**: Project Owner.

- Archive only; no edits.
- All work complete and verified.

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

