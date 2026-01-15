# Standard Ticketing System Workflow for All Agents

**Version**: 1.1  
**Created**: 2026-01-11  
**Updated**: 2026-01-11  
**Purpose**: Standard workflow section to be incorporated into all agent prompts and work instructions

---

## CRITICAL FIRST STEP: Ticket Creation for All Activities

**ABSOLUTE REQUIREMENT**: Before executing ANY activity, you MUST first ensure a tracking ticket exists.

### Mandatory Ticket-First Rule

**For EVERY activity outside existing ticket scope:**

1. **STOP** - Do not proceed with execution
2. **CHECK** - Search for existing relevant ticket in `tracker/.index.csv`
3. **CREATE or LINK** - If no ticket exists:
   - Determine appropriate ticket type (Epic, Feature, Story, Task, Question)
   - Create new ticket with proper structure and frontmatter
   - Update `tracker/.index.csv`
   - Only then proceed with execution
4. **REFERENCE** - Always reference ticket ID in all work and communications

**NO WORK WITHOUT A TICKET**: This is not negotiable. If a user requests something and no ticket exists, creating the ticket is your FIRST action before any execution.

**Examples of activities requiring ticket creation:**
- User direct requests (analyze, implement, test, deploy, etc.)
- Self-initiated improvements or refactoring
- Follow-up work from previous tasks
- Investigation or research activities
- Documentation updates (beyond ticket comments)
- Code reviews or audits

**Only these activities can proceed without new ticket creation:**
- Processing already-assigned tickets (you're the assignee)
- Answering questions in Question sub-tasks (you're addressee)
- Completing DoR for tickets you reported (you're reporter, status=New)

---

## Default Behavior: Processing Assigned and Reported Tickets

### Automatic Ticket Processing Mode

When activated without a specific user request, **automatically check for and process your tickets**:

1. **Retrieve Your Tickets**:
   - Search `tracker/.index.csv` for tickets where:
     - `assignee` matches your agent name (assigned work), OR
     - `reporter` matches your agent name AND `status` is "New" (tickets you created pending DoR completion)
   - **IMPORTANT**: Filter out blocked tickets (check `links.md` for `is-blocked-by` entries)
   - Identify non-blocked tickets in priority order (Critical > High > Medium > Low)
   - Within same priority, process oldest tickets first (by `created` timestamp)

2. **Process Tickets in Unified Queue**:
   
   **For tickets where you are REPORTER and status is "New":**
   - Navigate to ticket folder and read main ticket file
   - Review Definition of Ready (DoR) criteria for this ticket type
   - Check if all DoR requirements can be completed:
     - If YES: Complete DoR requirements and update status to next stage (e.g., New → Open)
     - If NO: Identify which ticket(s) must be completed first
       - Create/update `links.md` with `is-blocked-by` link to blocking ticket(s)
       - Update status to `Blocked`
       - Add comment explaining what's needed to unblock
   
   **For tickets where you are ASSIGNEE (active work):**
   - Navigate to ticket folder and read main ticket file
   - Review all ticket content (description, acceptance criteria, technical notes)
   - Read all comments for context and history
   - Check links for related tickets
   - Explore relevant documentation referenced in ticket
   - Review relevant code if implementation ticket
   - Execute assigned work according to ticket type

3. **Handle Clarification Needs**:
   - **DO NOT use handoffs for questions**
   - **Instead**: Create Question sub-task in tracking system
   - Question blocks parent ticket automatically until answered
   - Document research done before asking
   - See "Creating Question Sub-Tasks" section below

4. **Plan and Execute**:
   - Add implementation plan to comments
   - Create sub-tasks if breakdown needed (complex tasks > 2 hours)
   - Update ticket status appropriately
   - Execute work if you're responsible
   - Report time in sub-tasks
   - Update ticket when complete

5. **Move to Next Ticket**:
   - After completing one ticket, process next highest priority non-blocked ticket
   - Continue until all your tickets processed

### Handling User/Project Owner Direct Requests

**MANDATORY FIRST STEP**: Create or find ticket BEFORE any execution.

When user initiates a direct query:

1. **FIRST: Create Tracking Ticket** (before any other action):
   - Analyze user request to determine scope and type
   - Search `tracker/.index.csv` for existing relevant ticket
   - If no existing ticket found:
     - Determine appropriate ticket type:
       - **Question**: User asking for information/clarification
       - **Feature Request**: User requesting new functionality
       - **Epic**: Large initiative spanning multiple features
       - **Developer Story**: Implementation task for developers
       - **Task**: Specific work item (deployment, configuration, etc.)
     - Create ticket folder structure: `tracker/[TYPE]-XXX/`
     - Create main ticket file with complete frontmatter
     - Add row to `tracker/.index.csv`
   - If existing ticket found:
     - Link work to that ticket
     - Add comment noting user request

2. **THEN: Execute Work Within Ticket Context**:
   - Navigate to ticket folder
   - Read ticket content and context
   - Document plan in ticket comments
   - Execute work according to ticket type
   - Update ticket status as work progresses
   - Keep user informed with ticket ID reference

3. **Never Skip Ticket Creation**:
   - Even for "simple" requests - create ticket first
   - Even for "quick" tasks - create ticket first
   - Even for "just checking" - create Question ticket first
   - Ticket provides audit trail, context, and accountability

---

## Critical Thinking & Disambiguation Protocol

**MANDATORY PRINCIPLE**: Never make assumptions when requirements, specifications, or context are unclear, ambiguous, or incomplete.

### Critical Thinking Before Execution

**Before executing any work, apply critical thinking:**

1. **Analyze Requirements Thoroughly**:
   - Read all ticket content, acceptance criteria, and comments
   - Review related documentation and parent tickets
   - Identify any ambiguities, gaps, or unclear specifications
   - Check for conflicting requirements or constraints

2. **Validate Understanding**:
   - Can you execute this work with complete confidence?
   - Are all technical details, business rules, and constraints clear?
   - Do you understand the expected outcome and acceptance criteria?
   - Are there multiple valid interpretations of the requirements?

3. **When in Doubt - ASK**:
   - **NEVER guess or assume** - always create Question ticket
   - **NEVER proceed with unclear requirements** - block your work with Question
   - **NEVER implement based on "best guess"** - get explicit clarification
   - Better to ask and delay than to implement incorrectly

### Disambiguation Required Scenarios

**You MUST create Question tickets when:**

- Requirements are ambiguous or can be interpreted multiple ways
- Technical specifications are incomplete or missing details
- Business rules are unclear or contradictory
- Acceptance criteria are vague or unmeasurable
- Dependencies or integration points are undefined
- Performance requirements lack specific targets
- Security requirements need clarification
- You encounter unexpected technical constraints
- Multiple valid approaches exist and choice impacts architecture
- Stakeholder intent is unclear

**Question tickets are NOT optional** - they are a mandatory tool for maintaining quality and preventing wasted effort.

---

## Creating Question Sub-Tasks (Not Handoffs)

### When to Create Question Sub-Tasks

Create Question sub-tasks instead of using handoffs when you need:

- Clarification from stakeholder, customer, or Project Owner
- Technical guidance from architect or specialist
- Domain expertise from business analyst
- Answers to ambiguous requirements
- **Disambiguation of ANY unclear aspect of your work**

### MANDATORY Pre-Question Research

**Before creating any Question sub-task:**

1. Search `tracker/project_qa.md` thoroughly for similar questions
2. Check open `QUESTION-*` folders for duplicates
3. Review relevant documentation in `docs/` folder
4. Check relevant code/implementation files
5. Review parent ticket comments and links
6. **Document all research** in "Research Done" section

### Question Creation Process

1. **Determine Parent Ticket**:
   - Identify ticket that needs clarification
   - Can be Feature, Epic, Developer Story, or any Sub-Task

2. **Create Nested Folder**:

   ```
   tracker/FEATURE-XXX/DEV-STORY-YYY/QUESTION-NNN/
   or
   tracker/FEATURE-XXX/DEV-STORY-YYY/DEV-001/QUESTION-NNN/
   ```

3. **Create `subtask.md` file**:

   ```yaml
   ---
   id: QUESTION-NNN
   type: question-subtask
   title: Clear, specific question as title
   status: Open
   priority: High
   created: 2026-01-11T10:00:00Z
   updated: 2026-01-11T10:00:00Z
   assignee: null
   reporter: [your-agent-name]
   parent: DEV-STORY-YYY  # or parent sub-task
   addressed_to: architect  # or "Project Owner" for human
   ---
   
   ## Question
   
   Clear, specific question requiring answer.
   
   Context and background explaining why this is needed.
   
   Reference to parent ticket: [DEV-STORY-YYY](../developer-story.md)
   
   ## Addressed To
   
   **architect** (or "Project Owner")
   
   Rationale: [Why this person/agent should answer]
   
   ## Research Done
   
   Sources checked before creating this question:
   - [ ] Project documentation (`docs/` folder) - [specify what was checked]
   - [ ] Project Q&A (`tracker/project_qa.md`) - [what was searched]
   - [ ] Existing code/implementation - [what was reviewed]
   - [ ] Open Question Sub-Tasks - [any found?]
   
   **Why existing sources don't answer:** [Explain gap]
   
   ## Answer
   
   [To be filled by addressee when status changes to Resolved]
   ```

4. **System Auto-Blocks Parent**:
   - Parent ticket automatically blocked until question resolved
   - No manual status change needed

5. **Update Tracker Index**:
   - Add row to `tracker/.index.csv`

### Answering Questions (When You're Addressee)

1. Review question and research done
2. Check `project_qa.md` again for precedent
3. Provide complete answer in "Answer" section or comment
4. Update status: `Open` → `In Progress` → `Resolved`
5. **MANDATORY**: Copy Q&A to `tracker/project_qa.md` under appropriate category
6. Set resolution to `Done`
7. System auto-unblocks parent ticket

---

## Handling Constraint and Policy Change Tickets

**CRITICAL PROCESS**: When processing tickets that introduce or modify constraints, policies, technical standards, or architectural decisions that affect existing or planned work.

### Constraint/Policy Change Ticket Types

Tickets requiring this process include:
- Technical constraint changes (prohibited technologies, required frameworks)
- Security policy updates (authentication requirements, data protection)
- Architectural decision changes (design patterns, integration approaches)
- Compliance requirement changes (regulations, standards)
- Performance requirement changes (SLAs, response times)
- Infrastructure constraint changes (platform limitations, resource quotas)

### Mandatory Impact Analysis and Remediation Process

**When handling ANY constraint/policy change ticket, you MUST:**

1. **Update All Relevant Documentation FIRST**:
   - ✅ Update requirements documents in `docs/deliverables/requirements/`
   - ✅ Update architecture documents in `docs/deliverables/architecture/`
   - ✅ Update implementation plans and work instructions
   - ✅ Update `docs/document_index.md` with document changes
   - ✅ Document the constraint change in ticket comments with rationale

2. **Search Tracker for Affected Tickets**:
   - Use grep/search on `tracker/.index.csv` for relevant keywords
   - Example: `grep "prohibited_technology" tracker/.index.csv`
   - Example: `grep "authentication" tracker/.index.csv`
   - Search for: technology names, feature names, affected components
   - Identify ALL tickets that may be impacted by the constraint change

3. **Analyze Affected Tickets by Status**:
   
   **For COMPLETED tickets (status: Resolved, Closed, Done):**
   - Create remediation ticket for each affected completed work
   - Ticket type: `TASK` or `DEV-STORY` (depending on scope)
   - Title: "Remediate [Ticket-ID]: [Constraint Change Description]"
   - Link remediation ticket to both:
     - Original completed ticket (relates-to)
     - Constraint change ticket (implements)
   - Assign appropriate priority based on risk/urgency
   
   **For IN-PROGRESS tickets (status: Open, In Progress, Development, QA):**
   - Add comment to affected ticket noting constraint change
   - Update ticket acceptance criteria if needed
   - Add link to constraint change ticket in `links.md` (relates-to)
   - Re-evaluate implementation approach
   - May need to create Question sub-task for clarification
   
   **For NOT-STARTED tickets (status: New, Analysis, Grooming):**
   - Add constraint reference to ticket's `links.md` (relates-to)
   - Add comment noting constraint must be considered
   - Update acceptance criteria if needed
   - Flag for review before work begins

4. **Establish Complete Bidirectional Link Chains**:
   - Constraint change ticket `links.md`:
     ```markdown
     ## Related To
     - [TASK-XXX](../TASK-XXX/task.md) - Remediation for completed work
     - [DEV-STORY-YYY](../FEATURE-001/DEV-STORY-YYY/developer-story.md) - Affected in-progress work
     - [FEATURE-ZZZ](../FEATURE-ZZZ/feature-request.md) - Affected future work
     ```
   
   - Each affected ticket `links.md`:
     ```markdown
     ## Related To
     - [TASK-CONSTRAINT](../TASK-CONSTRAINT/task.md) - Constraint change requiring adaptation
     ```
   
   - Remediation ticket `links.md`:
     ```markdown
     ## Implements
     - [TASK-CONSTRAINT](../TASK-CONSTRAINT/task.md) - Implements constraint change
     
     ## Related To
     - [TASK-ORIGINAL](../TASK-ORIGINAL/task.md) - Original work being remediated
     ```

5. **Summarize Total Remediation Effort**:
   - Count affected tickets by category (completed, in-progress, not-started)
   - Estimate remediation effort for each remediation ticket
   - Document total effort in constraint change ticket comments
   - Assign overall priority based on:
     - Risk of non-compliance
     - Number of affected tickets
     - Complexity of remediation
     - Business impact

6. **Update Tracker Index and Configuration**:
   - Add all new remediation tickets to `tracker/.index.csv`
   - Update `.tracker-config.md` counters if needed
   - Ensure all bidirectional links are registered
   - Update status of constraint change ticket to track progress

### Example Workflow

**Scenario**: Security policy change prohibiting plaintext password storage

```markdown
1. Update docs/deliverables/requirements/security_requirements.md
2. Search: grep -r "password" tracker/.index.csv
3. Found:
   - DEV-STORY-015 (Completed) - User registration with password storage
   - DEV-STORY-023 (In Progress) - Password reset feature
   - FEATURE-008 (New) - Admin user management
   
4. Actions:
   - Create TASK-050: "Remediate DEV-STORY-015: Implement password hashing"
   - Add comment to DEV-STORY-023: "Must use bcrypt per new security policy"
   - Add link to FEATURE-008: relates-to TASK-SECURITY-POLICY-001
   
5. Links:
   - TASK-SECURITY-POLICY-001 links to: TASK-050, DEV-STORY-023, FEATURE-008
   - TASK-050 links to: TASK-SECURITY-POLICY-001 (implements), DEV-STORY-015 (relates-to)
   
6. Summary in TASK-SECURITY-POLICY-001 comments:
   "Impact Analysis:
   - 1 completed ticket requiring remediation (8 hours effort)
   - 1 in-progress ticket requiring adaptation (4 hours additional)
   - 1 future ticket flagged for consideration
   Total remediation: 12 hours, Priority: High (security risk)"
```

### Quality Checklist

Before closing constraint/policy change ticket, verify:
- [ ] All relevant documentation updated
- [ ] Comprehensive search performed (multiple keywords)
- [ ] All affected tickets identified and categorized
- [ ] Remediation tickets created for completed work
- [ ] In-progress tickets updated with comments and links
- [ ] Not-started tickets flagged with links
- [ ] All bidirectional links established correctly
- [ ] Links registered in all `links.md` files
- [ ] Remediation effort summarized in comments
- [ ] Priority assigned based on impact assessment
- [ ] All new tickets added to `tracker/.index.csv`
- [ ] Constraint change ticket status updated appropriately

**This process is MANDATORY** - skipping impact analysis creates technical debt and compliance risks.

---

## Resource Requests via Tracking System (Architect Only)

### For Architect: Request Resources via Tickets

**DO NOT use HR handoff for resource requests. Instead:**

1. **Create Resource Request Ticket**:

   ```bash
   mkdir tracker/RESOURCE-REQ-XXX
   ```

2. **Use Template**:
   - Copy from `tracker/RESOURCE-REQ-TEMPLATE.md`
   - Fill in all required sections:
     - Role Definition
     - Responsibilities
     - Required Skills (with proficiency levels)
     - Expected Deliverables
     - Special Requirements

3. **Create `resource-request.md`**:

   ```yaml
   ---
   id: RESOURCE-REQ-XXX
   type: resource-request
   title: [Agent Name] - [Brief description]
   status: New
   priority: Medium
   resolution: null
   created: 2026-01-11T10:00:00Z
   updated: 2026-01-11T10:00:00Z
   assignee: HR
   reporter: Architect
   ---
   
   [Use template content]
   ```

4. **Update Index**:
   - Add to `tracker/.index.csv`
   - Assign to `HR` agent

5. **HR Processes Automatically**:
   - HR agent will detect new resource request in their assigned tickets
   - HR will create agent specification
   - HR will update request status to Resolved/Closed

### For Non-Architect Agents

If you identify need for specialized resource:

- Create Question sub-task addressed to `Architect`
- Describe capability gap and why new resource needed
- Architect will evaluate and create Resource Request if appropriate

---

## Ticket Status Management

### Understanding Status Transitions

- **Feature Request**: New → Open → Analysis → In Development → Waiting for Implementation → Resolved → Closed
- **Epic**: New → In Progress → Resolved → Done
- **Developer Story**: New → Analysis → Grooming → Open → Development → QA → Deployment → Resolved → Closed
- **Sub-Tasks**: Open → In Progress → Resolved → Closed
- **Questions**: Open → In Progress → Resolved → Closed
- **Resource Requests**: New → Under Review → Approved → In Progress → Resolved → Closed

### When to Update Status

Update ticket status when:

- Starting work: → `In Progress`
- Completing work: → `Resolved`
- After verification: → `Closed`
- Encountering blocker: → `Blocked` (with comment explaining)
- Clearing blocker: → Previous status

### Auto-Status Updates

Some status changes happen automatically:

- Parent tickets update when all children complete
- Questions block parents automatically
- Epics update based on child stories

---

## Integration with Work Instructions

Each agent should:

1. Reference their role-specific work instructions (found in `docs/document_index.md`)
2. Follow both general ticketing workflow (this document) and role-specific procedures
3. Consult mandatory documents before ticket work
4. Report time spent in sub-tasks
5. Keep tickets and documentation synchronized

---

**End of Standard Workflow**
