# Issue Tracking Storage System - Requirements Specification

**Version**: 2.2  
**Created**: 2026-01-04  
**Updated**: 2026-01-14  
**Status**: Draft - Pending Review  
**Purpose**: Text file-based issue tracking system for LLM agent collaboration  
**Source**: Based on customer workflow documentation (development_process.docx)

---

## 1. Overview

### 1.0 Table of Contents

| Section | Lines | Description |
| -------- | ----- | ----------- |
| [1. Overview](#1-overview) | 12-70 | Purpose, goals, non-goals, and document navigation |
| [2. Architecture & Structure](#2-architecture--structure) | 72-454 | Folder hierarchy, naming conventions, file formats, business vs technical terminology, Task ticket type, User activity tracking, documentation-in-comments rule |
| [3. Ticket Attributes](#3-ticket-attributes) | 456-679 | Core metadata (YAML frontmatter), required/optional fields, content sections |
| [4. Status Workflow](#4-status-workflow) | 681-1177 | 16-stage workflow, status transitions, DoR/DoD criteria for all ticket types |
| [5. Comments System](#5-comments-system) | 1179-1228 | Comment file format, timestamps, threading, execution documentation requirements |
| [6. Links Between Tickets](#6-links-between-tickets) | 1230-1413 | Bidirectional link types, link management, consistency validation |
| [7. Time Reporting System](#7-time-reporting-system) | 1415-1575 | Time tracking rules, estimation vs actual, sub-task-only reporting |
| [8. Labels and Components](#8-labels-and-components) | 1577-1603 | Categorization system, component hierarchy |
| [8. Assignment System](#8-assignment-system) | 1605-1652 | Agent assignment rules, workload management, Open state requirements |
| [9. LLM Agent Operations Guide](#9-llm-agent-operations-guide) | 1654-1991 | Practical guide for agents: create, read, update, delete, link, search operations |
| [10. System Configuration](#10-system-configuration) | 1993-2117 | .tracker-config.md structure, ID counters, workflow settings |
| [11. README and Documentation](#11-readme-and-documentation) | 2119-2153 | Tracker README requirements, user guide content |
| [12. Data Integrity Rules](#12-data-integrity-rules) | 2155-2241 | Validation rules, consistency checks, referential integrity |
| [13. Search and Reporting](#13-search-and-reporting) | 2243-2375 | Fast search index, query capabilities, reporting metrics |
| [14. Automatic Status Changes](#14-automatic-status-changes) | 2377-2617 | Auto-blocking, auto-unblocking, status propagation, parent closure |
| [15. Project QA Document](#15-project-qa-document) | 2619-2773 | project_qa.md structure, maintenance rules, pre-question research requirements |
| [16. Migration and Integration](#16-migration-and-integration) | 2775-2803 | Import/export from external systems, Jira integration |
| [15. Best Practices for Agents](#15-best-practices-for-agents) | 2805-2839 | Quality guidelines, collaboration tips, status management |
| [16. Implementation Phases](#16-implementation-phases) | 2841-2886 | 4-phase rollout plan, priority levels |
| [17. Open Questions and Decisions Needed](#17-open-questions-and-decisions-needed) | 2888-2934 | Unresolved technical and workflow decisions |
| [18. Success Criteria](#18-success-criteria) | 2936-2948 | Measurable goals for system effectiveness |
| [19. Appendix](#19-appendix) | 2950-3234 | Example tickets, workflow diagrams |
| [20. Review and Approval](#20-review-and-approval) | 3236-3266 | Document approval tracking |

**IMPORTANT**: After modifying this document (adding, removing, or editing sections), you MUST update the line numbers in this TOC table. Use the following command to get current line numbers:

```powershell
Select-String -Path "issue_tracking_storage_requirements.md" -Pattern "^## \d+\." | Select-Object LineNumber, Line
```

### 1.1 Purpose

Design a file-system-based issue tracking storage compatible with Jira workflows, optimized for LLM agent read/write operations, stored in the `tracker/` folder. This system implements the complete 16-stage development workflow from backlog to production deployment.

### 1.2 Goals

- Provide structured issue management with proper organizational model:
  - **Feature Request** → **Developer Story** (parent-child via folder nesting - Dev Stories physically nested in Feature Request folders)
  - **Feature Request** ↔ **Epic** (many-to-many linked - Epics organize Feature Requests into end-to-end business scenarios)
  - **Developer Story** references **Epic** (via epic field for reporting/grouping - Developer Story inherits Epic from parent Feature Request)
  - **Developer Story** → **Sub-Tasks** (parent-child via folder nesting)
- Support complete sub-task types for all development stages:
  - **Analysis Stage**: BA Sub-Task, SA Sub-Task, Question Sub-Task
  - **Design Stage**: BA Sub-Task, SA Sub-Task, Question Sub-Task
  - **Implementation Stage**: Design, Development, UnitTest, CodeReview, TestCase, TestExec, DevOps, Bug Sub-Task, Question Sub-Task
- Support Production/UAT Bug tracking as standalone task type
- Enable LLM agents to create, read, update, and navigate issues with correct relationship model
- Support Jira-compatible attributes and workflows (DoR/DoD, 16-stage progression, time reporting)
- Maintain human readability and git-friendliness
- Ensure data integrity and referential consistency across linked entities

### 1.3 Non-Goals

- Replace Jira or other external tracking systems
- Provide real-time synchronization with external systems
- Implement complex query engines or search indices
- Automated time tracking or billing systems

---

## 2. Architecture & Structure

### 2.1 Folder Hierarchy

**Key Principle**: Epics are independent entities at root level, linked to (not nested inside) Feature Requests.

```text
tracker/
├── README.md                          # System documentation and usage guide
├── .tracker-config.md                 # System-wide configuration
├── project_qa.md                      # Centralized Q&A document (all resolved questions)
├── FEATURE-001/                       # Feature Request folder
│   ├── feature-request.md             # Feature Request metadata and content
│   ├── comments.md                    # Discussion thread
│   ├── links.md                       # Links to Epics
│   ├── BA-SUB-001/                    # BA Sub-Task (ANALYSIS stage)
│   │   ├── subtask.md
│   │   ├── comments.md
│   │   └── QUESTION-001/              # Question about BA sub-task
│   │       └── subtask.md
│   ├── SA-SUB-001/                    # SA Sub-Task (ANALYSIS stage)
│   │   ├── subtask.md
│   │   └── comments.md
│   ├── BA-SUB-002/                    # BA Sub-Task (DESIGN stage)
│   │   └── subtask.md
│   ├── SA-SUB-002/                    # SA Sub-Task (DESIGN stage)
│   │   └── subtask.md
│   ├── DEV-STORY-001/                 # Developer Story folder (NESTED in Feature)
│   │   ├── developer-story.md         # Developer Story metadata
│   │   ├── comments.md
│   │   ├── links.md                   # Links to Epic (Epic Link)
│   │   ├── DESIGN-001/                # Design Sub-Task (grooming/estimation)
│   │   │   ├── subtask.md
│   │   │   └── comments.md
│   │   ├── DEV-001/                   # Development Sub-Task
│   │   │   ├── subtask.md
│   │   │   ├── comments.md
│   │   │   └── QUESTION-001/          # Question about this dev sub-task
│   │   │       └── subtask.md
│   │   ├── UNITTEST-001/              # UnitTest Sub-Task
│   │   │   └── subtask.md
│   │   ├── CODEREVIEW-001/            # CodeReview Sub-Task
│   │   │   └── subtask.md
│   │   ├── TESTCASE-001/              # TestCase Sub-Task
│   │   │   └── subtask.md
│   │   ├── TESTEXEC-001/              # TestExec Sub-Task
│   │   │   └── subtask.md
│   │   ├── DEVOPS-001/                # DevOps Sub-Task
│   │   │   └── subtask.md
│   │   └── BUG-SUB-001/               # Bug Sub-Task (found during QA)
│   │       ├── subtask.md
│   │       └── comments.md
│   └── DEV-STORY-002/                 # Another Developer Story in same Feature
│       └── developer-story.md
├── FEATURE-002/                       # Another Feature Request
│   ├── feature-request.md
│   ├── links.md
│   └── DEV-STORY-003/                 # Developer Story for this Feature
│       └── developer-story.md
├── EPIC-001/                          # Epic (Use Case) - ROOT LEVEL, linked to stories
│   ├── epic.md                        # Epic metadata and content
│   ├── comments.md
│   └── links.md                       # Links to Feature Request and Developer Stories
├── EPIC-002/                          # Another Epic
│   ├── epic.md
│   └── links.md
├── EPIC-003/
│   └── epic.md
└── BUG-001/                           # Production/UAT Bug (standalone task)
    ├── bug.md                         # Bug metadata and content
    ├── comments.md
    └── links.md
```

**Hierarchy Relationships**:

- **Epic** ↔ **Feature Request**: Many-to-many relationship via bidirectional links ("Feature Contains" / "is contained in Feature"). Epics represent end-to-end business scenarios built from multiple Feature Requests. A single Feature Request can participate in multiple Epics.
- **Feature Request** → **Developer Story**: Parent-child via folder nesting (physical containment). Developer Stories translate business requirements into technical implementation.
- **Developer Story** references **Epic**: Developer Story's `epic` field references the Epic for reporting/queries (inherited from parent Feature Request's Epic association)
- **Developer Story** → **Sub-Tasks**: Parent-child via folder nesting
- **Bug (Production/UAT)** ↔ **Feature Request**: Optional link if bug requires new Feature Request

### 2.2 Naming Conventions

**Issue ID Format**: `{TYPE}-{NUMBER}`

- `TYPE`:
  - `FEATURE` - Feature Request
  - `EPIC` - Epic (Use Case)
  - `DEV-STORY` - Developer Story
  - `TASK` - Task (general-purpose)
  - `BA-SUB` - Business Analyst Sub-Task (for Feature Request ANALYSIS/DESIGN stages)
  - `SA-SUB` - Solution Architect Sub-Task (for Feature Request ANALYSIS/DESIGN stages)
  - `QUESTION` - Question Sub-Task (can be attached to any task/sub-task)
  - `DESIGN` - Design Sub-Task (grooming/estimation for Developer Story)
  - `DEV` - Development Sub-Task
  - `UNITTEST` - UnitTest Sub-Task
  - `CODEREVIEW` - CodeReview Sub-Task
  - `TESTCASE` - TestCase Sub-Task
  - `TESTEXEC` - TestExec Sub-Task
  - `DEVOPS` - DevOps Sub-Task
  - `BUG-SUB` - Bug Sub-Task (found during Developer Story QA)
  - `BUG` - Bug (Production/UAT environment defect - standalone task)
  - `RESOURCE-REQ` - Resource/Agent Request
- `NUMBER`: Zero-padded 3-digit sequential number (001, 002, etc.)
- Examples: `FEATURE-001`, `EPIC-001`, `DEV-STORY-042`, `TASK-001`, `BA-SUB-001`, `SA-SUB-001`, `QUESTION-015`, `DESIGN-001`, `BUG-SUB-003`, `BUG-001`, `RESOURCE-REQ-001`
- **Note**: Question sub-tasks are now children of the ticket they ask about (not siblings)

**Folder Names**: Match issue ID exactly (case-sensitive)

**File Names**:

- `feature-request.md` - Feature Request ticket file
- `epic.md` - Epic ticket file
- `developer-story.md` - Developer Story ticket file
- `task.md` - Task ticket file
- `bug.md` - Bug (Production/UAT) ticket file
- `subtask.md` - Sub-task ticket file (all sub-task types including Question)
- `resource-request.md` - Resource/Agent Request ticket file
- `comments.md` - Discussion thread (optional, created when first comment added)
- `links.md` - Link registry (optional, created when first link added)

### 2.3 Markdown File Structure

All files use Markdown format with YAML frontmatter for structured metadata.

**File Names**:

- `feature-request.md` - Feature Request ticket file
- `epic.md` - Epic ticket file
- `developer-story.md` - Developer Story ticket file
- `question.md` - Question ticket file
- `subtask.md` - Sub-task ticket file (all sub-task types)
- `comments.md` - Discussion thread (optional, created when first comment added)
- `links.md` - Link registry (optional, created when first link added)

### 2.3 File Format

All files use Markdown format with YAML frontmatter for structured metadata.

### 2.4 Business vs Technical Terminology

**Key Principle**: Epics and Feature Requests use business language; Developer Stories translate to technical implementation.

**Epic - End-to-End Business Scenarios**:

- Formulated in business terms describing complete user journeys
- Examples: "Check room availability", "Sign new agreement with client", "Purchase a new car", "Process customer refund"
- Built from multiple Feature Requests that together deliver the business scenario
- Represents value from end-user perspective

**Feature Request - Business Capabilities**:

- Formulated in business terms describing specific capabilities or requirements
- Examples: "View Agreement", "Edit Agent Prompt", "Calculate Tax", "Send Notification"
- Can participate in multiple Epics (reusable business capabilities)
- Example: "View Agreement" Feature Request may be part of both "Sign new agreement" and "Renew existing agreement" Epics

**Developer Story - Technical Implementation**:

- Formulated in technical terms describing implementation work
- Examples: "Implement OAuth2 authentication service", "Create PostgreSQL connection pool", "Add Redis caching layer"
- Created during Feature Request refinement (DESIGN stage)
- Translates business requirements into development tasks
- Must complete in one sprint

**Enabler Tasks**:

- Technical tasks required before business features can be implemented
- Examples: "Setup development environment", "Configure CI/CD pipeline", "Initialize database schema"
- Should be included as Developer Stories in the first Feature Request with highest priority that requires them
- Example: If "User Authentication" (FEATURE-001) is the first feature to implement, include "Setup OAuth2 provider" as DEV-STORY-001 under FEATURE-001

### 2.5 Task Ticket Type (Catch-All)

**Purpose**: Task is a general-purpose ticket type for activities that don't fit the specialized types above (Feature Request, Epic, Developer Story, Bug, Resource Request, or Sub-Tasks).

**When to Use Task**:

- Ad-hoc activities requested directly by User/Project Owner
- Documentation updates not tied to specific stories
- Research or investigation work
- Process improvements
- Administrative activities
- Any work that doesn't map to existing ticket types

**Task Placement Rules**:

1. **Most Granular Level**: Place Task at the most specific level that can be identified:
   - If related to specific Developer Story → Nest under DEV-STORY-XXX
   - If related to specific Feature Request → Nest under FEATURE-XXX
   - If related to specific Epic → Nest under EPIC-XXX

2. **Root Level**: If no parent relationship can be identified → Create at tracker root level

3. **Linking**: Tasks can link to related tickets via `relates-to` links even if not nested

**Task Folder Structure**:

```text
tracker/
├── TASK-001/                          # Root-level task
│   ├── task.md
│   ├── comments.md
│   └── links.md
├── FEATURE-001/
│   ├── TASK-002/                      # Task under Feature Request
│   │   └── task.md
│   └── DEV-STORY-001/
│       └── TASK-003/                  # Task under Developer Story
│           └── task.md
└── EPIC-001/
    └── TASK-004/                      # Task under Epic
        └── task.md
```

**Task File Format**:

```yaml
---
id: TASK-001
type: task
title: Update architecture documentation
status: Open
priority: Medium
created: 2026-01-14T10:00:00Z
updated: 2026-01-14T10:00:00Z
assignee: architect
reporter: project-owner
parent: null                            # Or parent ticket ID if nested
due_date: 2026-01-20T23:59:59Z
---

## Description

Detailed task description...

## Acceptance Criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Notes

Additional context...
```

**Task Status Workflow**:

- New → Open → In Progress → Resolved → Closed
- Can enter Blocked state if dependencies identified

### 2.6 User/Project Owner Activity Tracking

**MANDATORY RULE**: Every activity initiated directly by the User/Project Owner must be documented as a ticket in the tracking system.

**Process**:

1. **Identify Activity Type**:
   - New feature/capability → Feature Request
   - New use case scenario → Epic
   - Production/UAT defect → Bug
   - Need for specialized resource → Resource Request
   - Implementation work → Developer Story (if part of Feature Request)
   - Anything else → Task

2. **Determine Placement**:
   - Apply ticket type rules to find appropriate location in hierarchy
   - Create at most granular level identifiable
   - Use root level if no parent relationship exists

3. **Document Context**:
   - Include User/Project Owner original request in Description
   - Set `reporter: project-owner` for user-initiated tickets
   - Add links to related documentation or tickets

4. **Track Progress**:
   - Update ticket status as work progresses
   - Add comments for significant developments
   - Maintain audit trail of all User/Project Owner interactions

**Examples**:

- User asks "Can you update the deployment guide?" → TASK-XXX (documentation update)
- User reports "Login is broken in production" → BUG-XXX (production defect)
- User requests "Add export to Excel feature" → FEATURE-XXX (new capability)
- User asks "We need a security specialist" → RESOURCE-REQ-XXX (resource request)

### 2.7 Documentation-in-Comments Rule

**CRITICAL RULE**: All documentation activities performed during ticket handling MUST be documented EXCLUSIVELY in the ticket's `comments.md` file. NO separate documentation files should be created for ticket-specific work.

**What Must Be in Comments**:

- **Execution Plans**: Implementation approach, task breakdown, sequencing
- **Execution Summaries**: What was completed, how, and outcomes
- **Execution Reports**: Detailed results, findings, metrics
- **Progress Updates**: Status changes, milestones reached
- **Decision Documentation**: Choices made, rationale, alternatives considered
- **Research Findings**: Investigation results, analysis
- **Test Results**: Test execution outcomes, pass/fail status
- **Deployment Notes**: Deployment steps, configuration changes
- **Blockers and Resolutions**: Issues encountered, how resolved

**What Can Be Separate Files** (Only These):

- **Deliverables**: Final artifacts like architecture documents, ADRs, requirements specs
- **Reference Documentation**: General guides, standards, templates (in docs/)
- **Code**: Implementation files, tests, configuration
- **Project-Wide Documentation**: Documents serving multiple tickets

**Comment Format for Execution Documentation**:

```markdown
## Comment by architect on 2026-01-14T10:30:00Z

### Execution Plan

**Objective**: Implement database connection pooling

**Approach**:
1. Research connection pool libraries (SQLAlchemy, psycopg2 pool)
2. Design pool configuration strategy
3. Implement pool manager class
4. Add configuration validation
5. Write unit tests

**Estimated Effort**: 8 hours
**Target Completion**: 2026-01-16

---

## Comment by python-dev on 2026-01-15T16:45:00Z

### Execution Summary

**Completed**:
- ✅ Implemented ConnectionPoolManager class
- ✅ Added configuration via environment variables
- ✅ Implemented min/max connection limits
- ✅ Added connection timeout handling
- ✅ Created 12 unit tests (all passing)

**Technical Details**:
- Used SQLAlchemy connection pool with QueuePool
- Default pool size: 10 connections
- Min connections: 5, Max connections: 20
- Timeout: 30 seconds
- Thread-safe implementation with locking

**Files Modified**:
- `services/db_pool.py` - New file
- `services/config.py` - Added pool configuration
- `tests/test_db_pool.py` - New file

**Time Spent**: 7.5 hours

---

## Comment by qa-eng on 2026-01-16T09:20:00Z

### Test Execution Report

**Test Results**:
- Unit Tests: 12/12 passed ✅
- Integration Tests: 5/5 passed ✅
- Load Test: Pool handled 100 concurrent connections ✅
- Timeout Test: Properly handled connection timeout ✅

**Issues Found**: None

**Recommendation**: Approved for deployment

---
```

**Benefits of Documentation-in-Comments**:

- **Single Source of Truth**: All ticket-related documentation in one place
- **Audit Trail**: Complete chronological history of work
- **Context Preservation**: Future readers see full story in ticket
- **Reduced Clutter**: No proliferation of tracking/summary documents
- **Better Searchability**: Search tickets to find execution details

**Enforcement**:

- Reviewers must verify all execution documentation is in comments
- Tickets cannot move to Resolved without proper comment documentation
- No separate tracking/summary files should be created or accepted
- Delivery should redirect to adding comments if separate files created

---

## 3. Ticket Attributes

### 3.1 Core Metadata (YAML Frontmatter)

All ticket types must include:

```yaml
---
id: DEV-STORY-001
type: developer-story
title: Implement database connection pooling
status: Development
priority: High
resolution: null
created: 2026-01-04T10:30:00Z
updated: 2026-01-04T14:22:00Z
assignee: python-dev
reporter: architect
parent: FEATURE-001                 # Parent Feature Request (folder location)
feature_request: FEATURE-001        # Feature Request this story implements (same as parent)
epic: EPIC-001                      # Epic Link field (logical grouping)
component: backend
labels: [database, critical]
sprint: Sprint-2026-01
story_points: 5
estimated_hours: null
time_spent_hours: null
due_date: 2026-01-15T23:59:59Z
release_notes: "Implemented connection pooling for PostgreSQL database"
fix_version: null
affected_version: null
---
```

**Key Relationships in Frontmatter**:

- **Developer Story**: `parent` = Feature Request ID (folder location), `feature_request` = Feature Request ID (same), `epic` = Epic ID (for reporting/queries - references Epic associated with parent Feature Request)
- **Epic**: `feature_request` = Feature ID (linked via "is contained in Feature")
- **Sub-Tasks**: `parent` = immediate parent task/sub-task ID
- **BA-SUB/SA-SUB**: `parent` = Feature Request ID

#### 3.1.1 Required Fields (All Task Types)

| Field | Type | Description | Validation |
| ------- | ------ | ------------- | ------------ |
| `id` | string | Unique identifier | Must match folder name and format |
| `type` | enum | Issue type | See Type Enum below |
| `title` | string | Short summary | 5-200 characters |
| `status` | enum | Current status | See Status Workflow (§4) |
| `created` | ISO8601 | Creation timestamp | Auto-generated, immutable |
| `updated` | ISO8601 | Last modification | Auto-updated on any change |

**Type Enum Values**:

- `feature-request` - Feature Request (business initiative/requirement)
- `epic` - Epic (Use Case scenario)
- `developer-story` - Developer Story (implementation unit)
- `task` - Task (general-purpose task for activities not fitting other types)
- `ba-subtask` - Business Analyst Sub-Task
- `sa-subtask` - Solution Architect Sub-Task
- `question-subtask` - Question Sub-Task
- `design-subtask` - Design Sub-Task (grooming/estimation)
- `development-subtask` - Development Sub-Task
- `unittest-subtask` - UnitTest Sub-Task
- `codereview-subtask` - CodeReview Sub-Task
- `testcase-subtask` - TestCase Sub-Task
- `testexec-subtask` - TestExec Sub-Task
- `devops-subtask` - DevOps Sub-Task
- `bug-subtask` - Bug Sub-Task (found during QA)
- `bug` - Bug (Production/UAT defect)
- `resource-request` - Resource/Agent Request (request for specialized agent or resource)

#### 3.1.2 Optional Fields (Task-Type Dependent)

| Field | Type | Description | Applicable To | Default |
| ------- | ------ | ------------- | --------------- | --------- |
| `priority` | enum | Urgency level (Low, Medium, High, Critical) | All | Medium |
| `resolution` | enum | How task was closed | All | null |
| `assignee` | string | Assigned agent/person | All | null |
| `reporter` | string | Creator | All | null |
| `parent` | string | Parent issue ID | Epics, Stories, Sub-Tasks | null (required for children) |
| `feature_request` | string | Feature Request ID | Epics, Stories | null |
| `epic` | string | Epic ID reference | Stories, Sub-Tasks | null |
| `component` | string | System component | All except Questions | null |
| `labels` | array | Categorization tags | All | [] |
| `sprint` | string | Sprint identifier | Stories, Sub-Tasks | null |
| `story_points` | integer | Estimation (Fibonacci) | Stories only | null |
| `estimated_hours` | float | Time estimate | Sub-Tasks only | null |
| `time_spent_hours` | float | Actual time spent | Sub-Tasks only | 0.0 |
| `due_date` | ISO8601 | Deadline | All | null |
| `release_notes` | string | Release documentation | Stories only | null (required before Grooming) |
| `fix_version` | string | Version with fix | Stories, Bugs | null |
| `affected_version` | string | Version with defect | Bugs only | null (required for Bugs) |
| `addressed_to` | string | Target person/agent | Questions only | null (required for Questions) |

**Resolution Enum Values** (set when status moves to Resolved):

- `Done` - Successfully completed
- `Canceled` - Work cancelled/not needed
- `Duplicated` - Duplicate of another ticket
- `Rejected` - Bug reported by mistake (Bugs only)

### 3.2 Content Sections (Markdown Body)

After frontmatter, each ticket file contains:

#### 3.2.1 Required Sections (All Task Types)

## Description

- Detailed explanation of the issue/requirement
- Context and background information
- User perspective (for stories)
- Steps to reproduce (for bugs)
- Error messages and logs (for bugs)

## Acceptance Criteria

(or **Definition of Done** for sub-tasks)

- Numbered list of conditions for completion
- Must be specific, measurable, and testable
- Format: `- [ ] Criterion description` (GitHub task list)
- Must align with DoD requirements for task type (see §4.3)

### 3.2.2 Optional Sections

## Requirements

(Feature Requests, Epics, Stories)

- Functional requirements
- Non-functional requirements
- Constraints

## Technical Notes

(Epics, Stories, Sub-Tasks)

- Implementation guidance
- Architecture considerations
- Dependencies
- Technology stack

## Test Strategy

(Stories, TestCase Sub-Tasks)

- Testing approach
- Test scenarios
- Validation method

## Migration Procedure

(Feature Requests with SA Sub-Tasks)

- Step-by-step migration plan
- Data migration details
- Rollback strategy

## Time Reporting

(Sub-Tasks only)

- Breakdown of time spent
- Updated as work progresses
- Format: `YYYY-MM-DD: X.X hours - Description`

## Related Documentation

- Links to specs, designs, or other docs
- Links to Use Case descriptions
- Format: `- [Document Title](relative/path/to/doc.md)`

### 3.2.3 Question Sub-Task Specific Sections

**For Question Sub-Tasks Only**:

**## Question** (Required)

- Clear, specific question requiring answer
- Context and background
- Why this information is needed
- Reference to parent ticket (auto-linked)

**## Question** (Required)

- Clear, specific question requiring answer
- Context and background
- Why this information is needed
- Reference to parent ticket (auto-linked)

**## Addressed To** (Required)

- Specific agent, role, or "Project Owner" (human)
- Rationale for why this person should answer
- Note: "Project Owner" questions require human input

**## Research Done** (Required)

- List sources checked before creating question:
  - [ ] Project documentation (docs/ folder)
  - [ ] Relevant code files
  - [ ] Project QA document (tracker/project_qa.md)
  - [ ] Open Question Sub-Tasks
- Explain why existing sources don't answer the question

**## Answer** (Required - filled by addressee)

- Detailed answer to the question
- Additional context or references
- Filled when status changes to "Resolved"
- Can be provided in comments (typical) or in this section
- **IMPORTANT**: Must be copied to tracker/project_qa.md by any agent after resolution

## Related Tickets

(Optional)

- Links to tickets affected by this question
- Links to similar/duplicate questions
- Format: `- [TICKET-ID](path/to/ticket.md) - Brief description`

---

## 4. Status Workflow

### 4.1 Status by Task Type

#### 4.1.1 Feature Request Statuses

| Status | Description | Stage | Allowed Transitions |
| -------- | ------------- | ------- | --------------------- |
| `New` | Just created | Stage 0 | → Open |
| `Open` | In backlog | Stage 1 | → Analysis |
| `Analysis` | Requirements analysis (BA/SA work) | Stage 2-3 | → In Development |
| `In Development` | Detailed design (BA/SA work) | Stage 5-6 | → Waiting for Implementation |
| `Waiting for Implementation` | Design complete, ready for dev | Stage 7 | → Resolved |
| `Resolved` | All Epics complete | Stage 16 | → Closed |
| `Closed` | Archived | - | (terminal) |

**Automatic Transitions**:

- `Analysis` → BA-SUB and SA-SUB sub-tasks created automatically
- `In Development` → BA-SUB and SA-SUB sub-tasks created automatically (second set)
- `Waiting for Implementation` → When all BA-SUB and SA-SUB in `Closed`
- `Resolved` → When all contained Epics are `Done`

#### 4.1.2 Epic (Use Case) Statuses

| Status | Description | Stage | Allowed Transitions |
| -------- | ------------- | ------- | --------------------- |
| `New` | Just created | Stage 3 | → In Progress |
| `In Progress` | Work ongoing | Stage 10-14 | → Resolved |
| `Resolved` | All stories complete | Stage 15 | → Done |
| `Done` | All stories deployed | Stage 15 | (terminal) |

**Automatic Transitions**:

- `In Progress` → When first Developer Story moves to `Development`
- `Resolved` → When all Developer Stories are `Resolved`
- `Done` → When all Developer Stories are `Closed`

#### 4.1.3 Developer Story Statuses

| Status | Description | Stage | Allowed Transitions |
| -------- | ------------- | ------- | --------------------- |
| `New` | Just created | Stage 3 | → Analysis |
| `Analysis` | BA defining requirements | Stage 3 | → Grooming |
| `Grooming` | Team estimating | Stage 8 | → Open |
| `Open` | Ready for sprint | Stage 9 | → Development, → Blocked |
| `Development` | Implementation in progress | Stage 10 | → QA, → Blocked |
| `QA` | Testing in progress | Stage 11 | → Deployment, → Blocked |
| `Blocked` | Cannot proceed (issues/dependencies) | Any | → Previous status |
| `Deployment` | Ready for production | Stage 12 | → Resolved |
| `Resolved` | Deployed to production | Stage 14 | → Closed |
| `Closed` | Archived (sprint closed) | - | (terminal) |

**Transition Rules**:

- `Grooming` → Design sub-task created automatically
- `Open` → All sub-tasks created and estimated
- `Development` → When first development sub-task starts (may be automatic)
- `QA` → When all development sub-tasks (DEV, UNITTEST, CODEREVIEW) are `Closed`
- `Deployment` → When all test execution passes and no open bugs
- `Resolved` → After successful production deployment
- `Closed` → By team agreement on sprint closing

**CRITICAL CONSTRAINT**: Developer Stories MUST be completed within ONE SPRINT

#### 4.1.4 Sub-Task Statuses (All Types)

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `Open` | Ready for work | → In Progress, → Blocked |
| `In Progress` | Work ongoing | → Resolved, → Blocked |
| `Blocked` | Cannot proceed | → Open, → In Progress |
| `Resolved` | Work complete, ready for review | → Closed |
| `Closed` | Verified and archived | (terminal) |

**Sub-Task Type Specific Rules**:

- **BA Sub-Task**: Created at `Analysis` or `In Development` stage of Feature Request
- **SA Sub-Task**: Created at `Analysis` or `In Development` stage of Feature Request
- **Design Sub-Task**: Must be `Closed` before other sub-tasks can start (DoR for `Open` stage)
- **Development Sub-Task**: Can start when Story is `Open`, must be `Closed` before `QA` stage
- **UnitTest Sub-Task**: Can start when related Development sub-task in `Resolved`, must be `Closed` before `QA`
- **CodeReview Sub-Task**: Starts when related Development sub-task in `Resolved`, must be `Closed` before `QA`
- **TestCase Sub-Task**: Can start when Story is `Open`, must be `Closed` before TestExec starts
- **TestExec Sub-Task**: Starts when related TestCase is `Closed` and Development sub-tasks are `Closed`
- **DevOps Sub-Task**: Can run in parallel with development
- **Bug Sub-Task**: Created during `QA` stage, must be `Closed` before `Deployment`
- **Question Sub-Task**: Can be created at any time, may block parent progress

#### 4.1.5 Question Sub-Task Statuses

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `Open` | Awaiting answer | → In Progress |
| `In Progress` | Being researched/answered | → Resolved, → Canceled |
| `Resolved` | Answer provided | → Closed |
| `Closed` | Archived | (terminal) |
| `Canceled` | No longer relevant | (terminal) |

**Note**: Question sub-tasks typically block parent ticket progress until answered

#### 4.1.6 Bug (Production/UAT) Statuses

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `Open` | Defect reported | → In Progress |
| `In Progress` | Being fixed | → Resolved |
| `Resolved` | Fix ready/deployed | → Closed |
| `Closed` | Verified and archived | (terminal) |

**Resolution Types for Bugs**:

- `Done` - Defect fixed and deployed
- `Rejected` - Not a bug (reported by mistake)
- `Canceled` - Will not fix
- `Duplicated` - Duplicate of another bug

#### 4.1.7 Resource Request Statuses

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `New` | Request submitted | → Under Review |
| `Under Review` | HR/Architect reviewing | → Approved, → Rejected |
| `Approved` | Request approved | → In Progress |
| `In Progress` | Resource being created/configured | → Resolved |
| `Resolved` | Resource ready and deployed | → Closed |
| `Closed` | Request fulfilled and archived | (terminal) |
| `Rejected` | Request denied | (terminal) |

**Resolution Types for Resource Requests**:

- `Done` - Resource created and configured
- `Rejected` - Request denied (not needed or infeasible)
- `Canceled` - Requester cancelled
- `Duplicated` - Duplicate of existing resource

### 4.2 Status Transition Rules

| `In Development` | Design in progress | → Waiting for Implementation |
| `Waiting for Implementation` | Ready for stories | → Resolved |
| `Resolved` | All stories complete | → Closed |
| `Closed` | Archived | (terminal) |

**Epic (Use Case) Statuses**:

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `New` | Just created | → In Progress |
| `In Progress` | Work ongoing | → Resolved |
| `Resolved` | All stories done | → Done |
| `Done` | Complete | (terminal) |

**Developer Story Statuses**:

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `New` | Just created | → Analysis |
| `Analysis` | BA defining | → Grooming |
| `Grooming` | Team estimating | → Open |
| `Open` | Ready for sprint | → Development, → Blocked |
| `Development` | Implementation | → QA, → Blocked |
| `QA` | Testing | → Deployment, → Blocked |
| `Blocked` | Cannot proceed | → Open, → Development, → QA (previous status) |
| `Deployment` | Ready for prod | → Resolved |
| `Resolved` | Deployed | → Closed |
| `Closed` | Archived | (terminal) |

**Question Statuses**:

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `Open` | Awaiting answer | → Answered, → Cancelled |
| `Answered` | Response provided | → Closed |
| `Closed` | Archived | (terminal) |
| `Cancelled` | No longer relevant | (terminal) |

**Sub-Task Statuses**:

| Status | Description | Allowed Transitions |
| -------- | ------------- | --------------------- |
| `Open` | Ready for work | → In Progress, → Blocked |
| `In Progress` | Work ongoing | → Resolved, → Blocked |
| `Blocked` | Cannot proceed | → Open, → In Progress (previous status) |
| `Resolved` | Complete | → Closed |
| `Closed` | Archived | (terminal) |

### 4.2 Status Transition and Progression Rules

**General Principles**:

1. Tickets follow strict stage-based progression (cannot skip stages)
2. Parent tickets auto-update status based on children (Feature Request ← Developer Story; Epic ← Feature Request ← Developer Story)
3. Sub-tasks block parent progress (all must be Closed before parent can advance)
4. Time reporting done at sub-task level only
5. DoR must be met before entering stage, DoD must be met before leaving stage

**By Task Type**:

**Feature Request Rules** (16-Stage Workflow):

- Stage 0-1: `New` → `Open` (prioritized by Project Owner)
- Stage 2-4: `Open` → `Analysis` (BA-SUB and SA-SUB created automatically for ANALYSIS stage)
- Stage 4: `Analysis` → `In Development` (when ANALYSIS sub-tasks Closed)
- Stage 5-7: `In Development` (BA-SUB and SA-SUB created automatically for DESIGN stage)
- Stage 7: `In Development` → `Waiting for Implementation` (when DESIGN sub-tasks Closed, Epics and Stories created)
- Stage 8-15: Implementation phase (Stories progressing)
- Stage 16: `Waiting for Implementation` → `Resolved` (all Epics Done) → `Closed`
- Cannot skip stages

**Epic Rules**:

- Created in Stage 3 during Feature Request analysis
- `New` → `In Progress` (automatic when first child Developer Story enters `Development`)
- `In Progress` → `Resolved` (automatic when all Developer Stories are `Resolved`)
- `Resolved` → `Done` (automatic when all Developer Stories are `Closed`)
- Time reporting not allowed (done in sub-tasks)

**Developer Story Rules** (CRITICAL: ONE SPRINT COMPLETION):

- Stage 3: Created in `New` → `Analysis` (BA defines requirements)
- Stage 8: `Analysis` → `Grooming` (DoR met) → `Open` (Design sub-task closed, all sub-tasks created/estimated)
- Stage 9: `Open` → `Development` (automatic when first dev sub-task starts)
- Stage 10: `Development` → `QA` (all DEV, UNITTEST, CODEREVIEW sub-tasks Closed)
- Stage 11: `QA` → `Deployment` (all TESTEXEC passed, no open BUG-SUB)
- Stage 12: `Deployment` → `Resolved` (deployed to UAT/Production)
- Stage 14: `Resolved` → `Closed` (sprint closed)
- Can be `Blocked` at any stage (returns to previous status when unblocked)
- Release Notes required before Grooming
- Must have assignee before Development

**Sub-Task Sequencing Rules**:

1. **DESIGN sub-task** must close first (creates all other sub-tasks, estimates)
2. **DEV, UNITTEST, CODEREVIEW** can run in parallel (but UNITTEST/CODEREVIEW wait for DEV code)
3. **TESTCASE** created early, can run parallel with development
4. **TESTEXEC** requires TESTCASE Closed + DEV sub-tasks Closed
5. **DEVOPS** can run in parallel with development
6. **BUG-SUB** created during TESTEXEC, must all be Closed before Deployment
7. **QUESTION** sub-tasks can be created anytime, may block progress

**BA-SUB and SA-SUB Rules** (Feature Request stages):

- Created automatically at `Analysis` stage (one BA-SUB, one SA-SUB)
- Created automatically at `In Development` stage (one BA-SUB, one SA-SUB)
- Must be Closed before Feature Request can advance to next stage
- Time reported by assigned analyst/architect

**Question Sub-Task Rules**:

- Can be created as child of any task or sub-task
- `Open` → `In Progress` (being researched) → `Resolved` (answer provided) → `Closed`
- Answer must be in comments or Answer section
- When Closed with resolution=Done, copy to project_qa.md
- Typically blocks parent ticket until resolved

**Bug (Production/UAT) Rules**:

- Created in `Open` by QA/L2 support (requires DoR: repro steps, logs, version)
- `Open` → `In Progress` (developer fixing) → `Resolved` (fix deployed) → `Closed`
- May link to Feature Request (if enhancement needed)
- Resolution types: Done, Rejected (not-a-bug), Canceled, Duplicated

### 4.3 Definition of Ready (DoR) and Definition of Done (DoD)

#### 4.3.1 Feature Request DoR/DoD

**DoR for Analysis Stage** (to enter `Analysis` from `Open`):

- [ ] Business Case defined
- [ ] Acceptance and Evaluation Criteria prepared by Product Owner

**DoD for Analysis Stage** (to exit `Analysis` to `In Development`):

- [ ] BA Sub-Task (ANALYSIS) Closed with DoD met:
  - Finite set of business requirements defined
  - Impact to all end-to-end business processes analyzed
  - Changes in access restrictions defined
  - Assumptions and risks documented
  - Request rate changes evaluated
  - Data size changes evaluated
  - All requirements approved by SA and Project Owner
- [ ] SA Sub-Task (ANALYSIS) Closed with DoD met:
  - Affected services and interfaces identified
  - General implementation approach formulated
  - Technology stack defined
  - General migration approach defined

**DoD for In Development Stage** (to exit to `Waiting for Implementation`):

- [ ] BA Sub-Task (DESIGN) Closed with DoD met:
  - Detailed requirements: logic flow, UI mocks, API specs, data structures
  - Migration procedure described in detail
  - Epics created and linked
  - Developer Stories created and linked
  - All requirements approved by Product Owner, SA, Lead Developers
- [ ] SA Sub-Task (DESIGN) Closed with DoD met:
  - All API endpoints identified with required changes
  - Architectural approach for each Use Case defined
  - Non-functional requirements defined for developers
  - Infrastructure changes identified and communicated
  - Migration procedure described step-by-step

#### 4.3.2 Epic DoR/DoD

**DoR**:

- [ ] Business requirement (Feature Request) exists requiring this function
- [ ] Epic created and linked to Feature Request

**DoD**:

- [ ] All linked Developer Stories are Closed

#### 4.3.3 Developer Story DoR/DoD

**DoR for Grooming Stage**:

- [ ] DoD criteria met for all BA-SUB and SA-SUB in parent Feature Request (DESIGN stage)
- [ ] Release Notes field filled with meaningful description

**DoR for Open Stage** (to start implementation):

- [ ] Task description reviewed by all Team Leads (Dev, QA, DevOps)
- [ ] All team members understand task details
- [ ] ALL sub-tasks created (DESIGN, DEV, UNITTEST, CODEREVIEW, TESTCASE, TESTEXEC, DEVOPS as needed)
- [ ] ALL sub-tasks have clear definitions
- [ ] Acceptance criteria defined for all sub-tasks
- [ ] ALL sub-tasks estimated (story points for story, hours for sub-tasks)

**DoD for Story** (before Closed):

- [ ] All sub-tasks Closed
- [ ] Backward compatibility guaranteed OR new major version number increased
- [ ] All acceptance criteria met
- [ ] Deployed to Production successfully
- [ ] Release Notes completed

#### 4.3.4 Sub-Task DoR/DoD

**BA Sub-Task (ANALYSIS Stage)**:

- DoR: See Feature Request DoR for Analysis
- DoD: See Feature Request DoD for Analysis (BA portion)

**SA Sub-Task (ANALYSIS Stage)**:

- DoR: Business requirements in place, Acceptance Criteria prepared
- DoD: See Feature Request DoD for Analysis (SA portion)

**BA Sub-Task (DESIGN Stage)**:

- DoR: DoD of BA Sub-Task for ANALYSIS stage met
- DoD: See Feature Request DoD for In Development (BA portion)

**SA Sub-Task (DESIGN Stage)**:

- DoR: DoD of BA Sub-Task for ANALYSIS stage met
- DoD: See Feature Request DoD for In Development (SA portion)

**Design Sub-Task** (Developer Story grooming/estimation):

- DoR: DoD for parent Story's Grooming stage satisfied
- DoD:
  - [ ] ALL sub-tasks created for parent Story
  - [ ] ALL sub-tasks estimated (hours)
  - [ ] Team participated in grooming session (time reported)

**Development Sub-Task**:

- DoR: DoR for parent Story's Open stage satisfied
- DoD:
  - [ ] All code committed to repository
  - [ ] Ready for peer review (Pull Request created for git)
  - [ ] Time reported

**UnitTest Sub-Task**:

- DoR: DoR for parent Story's Open stage satisfied
- DoD:
  - [ ] All unit tests written and committed
  - [ ] All tests passing
  - [ ] Ready for review (Pull Request created)
  - [ ] Time reported

**CodeReview Sub-Task**:

- DoR: Related Development sub-task code committed (Pull Request created)
- DoD:
  - [ ] Code reviewed
  - [ ] Review comments addressed
  - [ ] Code approved and merged
  - [ ] Time reported

**TestCase Sub-Task**:

- DoR: DoR for parent Story's Open stage satisfied
- DoD:
  - [ ] Test Cases created in tracking system
  - [ ] Test Set with full set of required tests linked to parent Story
  - [ ] Time reported

**TestExec Sub-Task**:

- DoR:
  - [ ] Related TestCase sub-task Closed (test cases developed)
  - [ ] Related implementation sub-tasks (DEV, UNITTEST, CODEREVIEW) in Resolved state
- DoD:
  - [ ] All related Test Cases executed
  - [ ] No open defects (BUG-SUB) in parent Story
  - [ ] Time reported

**DevOps Sub-Task**:

- DoR: DoR for parent Story's Open stage satisfied
- DoD:
  - [ ] Work done and ready for use
  - [ ] Specific acceptance criteria met (defined in sub-task)
  - [ ] Time reported

**Bug Sub-Task** (found during QA):

- DoR for Open:
  - [ ] Specific unsatisfied requirement identified OR detailed error message provided
  - [ ] Steps to reproduce described
  - [ ] Application version (with build number) specified
  - [ ] Test environment identified
  - [ ] Browser version specified (if applicable)
  - [ ] Application logs attached
- DoD:
  - [ ] Defect fixed in code
  - [ ] Code reviewed and merged
  - [ ] Binary artifacts ready for testing
  - [ ] Re-tested and verified
  - [ ] Time reported

**Question Sub-Task**:

- DoR:
  - [ ] Clarification question asked in description
  - [ ] All supporting documentation referenced
  - [ ] Acceptance criteria describing required answer prepared
  - [ ] Research done documented (sources checked)
- DoD:
  - [ ] Supporting and related documentation studied
  - [ ] Question analyzed, related docs/tickets explored
  - [ ] Investigation completed (if required)
  - [ ] Clarification questions asked and answered (if needed)
  - [ ] Question answered in comments with links to supporting documents
  - [ ] Related activities planned (if answer implies changes)
  - [ ] Answer copied to project_qa.md
  - [ ] Time reported

**Bug (Production/UAT)**:

- DoR for Open:
  - [ ] Specific unsatisfied requirement OR detailed error message
  - [ ] Steps to reproduce described
  - [ ] Exact application version specified
  - [ ] Environment identified (Production, UAT, Pre-Prod)
  - [ ] Browser version (if applicable)
  - [ ] Application logs attached
- DoD:
  - [ ] Defect fixed and included in upcoming Release
    OR
  - [ ] Feature Request created/mapped with new requirements (if enhancement needed)
  - [ ] Fix tested and verified
  - [ ] Time reported

**Resource Request**:

- DoR for New:
  - [ ] Clear role definition provided
  - [ ] Primary responsibilities listed (minimum 3)
  - [ ] Required skills with proficiency levels specified
  - [ ] Expected deliverables defined
  - [ ] Context explaining why resource is needed
  - [ ] Special requirements identified (tools, access, integrations)
- DoD for Closed:
  - [ ] Agent/resource created and configured
  - [ ] Skills and capabilities validated
  - [ ] Handoffs configured for all relevant agents
  - [ ] Resource registered in available_resources.md
  - [ ] Documentation updated (if applicable)
  - [ ] Requester notified of resource availability

### 4.4 Status Update Process

When updating status:

1. Verify DoR criteria met for target status
2. Verify transition is valid for task type
3. Update `updated` timestamp
4. Check and update parent status if needed
5. Verify DoD criteria for previous status
6. Add status change comment (optional but recommended)

---

## 5. Comments System

### 5.1 Comments File Structure

File: `comments.md` in ticket folder

```markdown
# Comments for DEV-STORY-001

## Comment by python-dev on 2026-01-04T10:45:00Z

Started implementation of database service layer.

---

## Comment by architect on 2026-01-04T11:20:00Z

@python-dev Please ensure connection pooling is implemented as per ADR-003.

---

## Comment by python-dev on 2026-01-04T14:15:00Z

Connection pooling implemented. Ready for QA.

**Status changed**: Development → QA
```

### 5.2 Comment Format

```markdown
## Comment by {author} on {ISO8601-timestamp}

{Comment body in markdown}

**Status changed**: {old-status} → {new-status}  <!-- Optional -->
**Assignee changed**: {old} → {new}  <!-- Optional -->

---
```

### 5.3 Comment Guidelines

- Use `---` separator between comments
- Include author and timestamp in header
- Support Markdown formatting in body
- Use `@agent-name` or `@person` for mentions
- Optionally include metadata changes in comment

---

## 6. Links Between Tickets

### 6.1 Link Types

**From tickets_description.md - Official Link Types**:

| Link Type | Direction | Used Between | Description |
| ----------- | ----------- | -------------- | ------------- |
| `Epic Link` (field) | Dev Story → Epic | Developer Story references Epic | Stored in Developer Story frontmatter `epic` field for reporting/grouping (inherited from parent Feature Request's Epic association) |
| `Feature Contains` | Feature → Epic | Feature Request organizes Epics | Bidirectional relationship |
| `is contained in Feature` | Epic → Feature | Epic part of Feature Request | Reverse of "Feature Contains" |
| `Contains` | Feature → Dev Story | Feature Request includes Developer Story | Bidirectional relationship |
| `Contained in` | Dev Story → Feature | Developer Story implements Feature Request | Reverse of "Contains" |
| `comes from` | Bug → Feature | Bug investigation created Feature Request | Optional |
| `goes to` | Feature → Bug | Feature Request resulted from Bug | Reverse of "comes from" |
| `duplicates` | Any → Any | This ticket duplicates another | For resolution=Duplicated |
| `duplicated by` | Any → Any | This ticket is duplicated by another | Reverse of "duplicates" |
| `blocks` | Any → Any | This ticket blocks another | Dependencies |
| `is-blocked-by` | Any → Any | Blocked by another ticket | Reverse of "blocks" |
| `relates-to` | Any → Any | General relationship | Bidirectional |
| `depends-on` | Any → Any | Technical dependency | Dependencies |
| `is-dependency-for` | Any → Any | Other ticket depends on this | Reverse of "depends-on" |
| `asks-about` | Question → Parent | Question asks about parent ticket | For Question sub-tasks |
| `has-question` | Parent → Question | Ticket has question sub-task | Reverse of "asks-about" |

### 6.2 Links File Structure

**Feature Request links.md**:

```markdown
# Links for FEATURE-001

## Feature Contains (Epics organized by this Feature)
- [EPIC-001](../EPIC-001/epic.md) - User authentication and authorization
- [EPIC-002](../EPIC-002/epic.md) - Database connection pooling

## Contains (Developer Stories implementing this Feature)
- [DEV-STORY-001](DEV-STORY-001/developer-story.md) - Implement OAuth2 authentication
- [DEV-STORY-003](DEV-STORY-003/developer-story.md) - PostgreSQL connection pool

## Comes From (Bugs that led to this Feature Request)
- [BUG-005](../BUG-005/bug.md) - Authentication timeout issue in production
```

**Epic links.md**:

```markdown
# Links for EPIC-001

## Feature Contains (Feature Requests that are part of this Epic)
- [FEATURE-001](../FEATURE-001/feature-request.md) - User authentication system
- [FEATURE-003](../FEATURE-003/feature-request.md) - Session management

## Relates To
- [EPIC-002](../EPIC-002/epic.md) - Related security improvements epic
```

**Developer Story links.md**:

```markdown
# Links for DEV-STORY-001

## Epic Reference (for reporting/grouping)
- [EPIC-001](../../EPIC-001/epic.md) - User authentication and authorization (inherited from parent Feature Request)

## Contained In (Parent Feature Request)
- [FEATURE-001](../feature-request.md) - Authentication and Security Improvements

## Blocks
- [DEV-STORY-005](../../EPIC-002/DEV-STORY-005/developer-story.md) - Cannot start until OAuth2 is complete

## Depends On
- [DEV-STORY-003](../DEV-STORY-003/developer-story.md) - Requires database setup from this story

## Has Question
- [QUESTION-001](QUESTION-001/subtask.md) - Clarification on OAuth2 provider selection
```

**Bug (Production/UAT) links.md**:

```markdown
# Links for BUG-001

## Goes To (Feature Request created from this bug)
- [FEATURE-003](../FEATURE-003/feature-request.md) - Performance optimization required

## Duplicates
- [BUG-015](../BUG-015/bug.md) - Same issue reported earlier

## Relates To
- [DEV-STORY-042](../EPIC-005/DEV-STORY-042/developer-story.md) - Original implementation with issue
```

**Question Sub-Task links.md**:

```markdown
# Links for QUESTION-001

## Asks About (Parent ticket)
- [DEV-001](../subtask.md) - Development sub-task requiring clarification
```

### 6.3 Link Management in Frontmatter vs links.md

**Frontmatter Fields** (required relationships):

```yaml
# In Developer Story frontmatter
parent: FEATURE-001           # Parent Feature Request (folder relationship)
epic: EPIC-001                # Epic reference (for queries/reports - inherited from Feature Request)
feature_request: FEATURE-001  # Feature Request relationship (same as parent)
```

**links.md File** (additional relationships):

- Used for: blocks, depends-on, relates-to, duplicates, comes-from, has-question
- Stores bidirectional link information
- Contains link descriptions and context

### 6.4 Automatic Two-Way Link Management

**Principle**: When a link is created from ticket A to ticket B, the system should automatically create the corresponding reverse link in ticket B.

**Bidirectional Link Pairs**:

- `Feature Contains` ↔ `is contained in Feature`
- `Contains` ↔ `Contained in`
- `comes from` ↔ `goes to`
- `blocks` ↔ `is-blocked-by`
- `asks-about` ↔ `has-question`
- `duplicates` ↔ `duplicated by`
- `relates-to` ↔ `relates-to` (symmetric)
- `depends-on` ↔ `is-dependency-for`

**Automatic Link Creation Rules**:

1. When linking Epic to Feature Request:
   - Add "Feature Contains" entry in Feature Request's `links.md`
   - Add "is contained in Feature" entry in Epic's `links.md`

2. When creating Developer Story under Feature Request:
   - Set `parent: FEATURE-XXX` in Developer Story frontmatter (folder location - parent is Feature Request)
   - Set `epic: EPIC-XXX` in Developer Story frontmatter (Epic reference for reporting - inherited from Feature Request)
   - Set `feature_request: FEATURE-XXX` in Developer Story frontmatter (same as parent)
   - Add "Contains" entry in Feature Request's `links.md`
   - Add "Contained in" entry in Developer Story's `links.md`
   - Feature Request contains Developer Stories via folder nesting (no explicit link needed in Feature Request's links.md)

3. When creating other link types:
   - Add entry in source ticket's `links.md` under appropriate section
   - Automatically add reverse entry in target ticket's `links.md`

**Link Update Process**:

1. Agent creates link using standard operation
2. System automatically creates reverse link
3. Both links include references to each other for traceability
4. If link creation fails on either side, rollback both
5. Validate both tickets exist before creating links
6. Log link creation in both tickets' comments (optional but recommended)

**Link Deletion Process**:

1. Agent removes link from source ticket's `links.md`
2. System automatically removes corresponding reverse link from target ticket's `links.md`
3. Update both tickets' `updated` timestamp
4. Add comment in both tickets documenting link removal
5. If deletion fails on either side, restore both links

**Link Update Process (changing link type or target)**:

1. Remove old link (follow Link Deletion Process)
2. Create new link (follow Link Update Process)
3. Add comment explaining reason for link change

### 6.5 Link Management Rules

1. Links are stored in both tickets' `links.md` files (managed automatically for bidirectional links)
2. Use relative paths to target ticket files
3. Include brief description of relationship
4. System ensures bidirectional consistency
5. Frontmatter fields (`parent`, `epic`, `feature_request`) take precedence for hierarchical relationships

---

## 7. Time Reporting System

### 7.1 Time Tracking Overview

**Key Principles**:

- Time reporting done at **sub-task level only** (not Feature Requests, Epics, or Developer Stories)
- Sub-tasks have `estimated_hours` and `time_spent_hours` fields
- Developer Stories have `story_points` (Fibonacci: 1, 2, 3, 5, 8, 13)
- Time reported in decimal hours (e.g., 1.5 hours, 0.25 hours)
- Time reporting is part of DoD for sub-tasks

### 7.2 Time Fields in Sub-Tasks

**YAML Frontmatter Fields**:

```yaml
estimated_hours: 8.0       # Set during estimation/grooming
time_spent_hours: 6.5      # Updated as work progresses
```

**Time Reporting Section in Markdown Body** (optional but recommended):

```markdown
## Time Reporting

### 2026-01-04
- 2.0 hours - Initial setup and environment configuration
- 1.5 hours - Database schema analysis

### 2026-01-05
- 3.0 hours - Implementation of connection pooling logic
- 0.5 hours - Code review preparation

**Total Time Spent**: 7.0 hours
**Estimated**: 8.0 hours
**Remaining**: 1.0 hours
```

### 7.3 Estimation Guidelines

**Story Points (Developer Stories)**:

- Use Fibonacci sequence: 1, 2, 3, 5, 8, 13
- 1 point ≈ 2-4 hours (simple task, clear requirements)
- 2 points ≈ 4-8 hours (straightforward, some complexity)
- 3 points ≈ 8-12 hours (moderate complexity)
- 5 points ≈ 12-20 hours (complex, multiple sub-tasks)
- 8 points ≈ 20-30 hours (very complex, consider splitting)
- 13 points ≈ 30+ hours (MUST be split into smaller stories)
- Stories > 8 points should be reconsidered for splitting

**Sub-Task Hour Estimates**:

- Estimated during grooming/estimation session
- Set by team consensus (not individual developer)
- Updated in `estimated_hours` field
- Used for sprint capacity planning

### 7.4 Time Reporting by Sub-Task Type

**BA Sub-Task**:

- Estimated by Business Analyst when parent task goes to upcoming Sprint
- Time reported by assigned Business Analyst
- Update `time_spent_hours` as work progresses

**SA Sub-Task**:

- Estimated by Solution Architect when parent task goes to upcoming Sprint
- Time reported by assigned Solution Architect
- Update `time_spent_hours` as work progresses

**Design Sub-Task** (grooming/estimation):

- Estimated based on team members' participation in grooming/estimation sessions
- Time reported by all team members who participated
- Includes time for: grooming meeting, estimation session, creating sub-tasks

**Development Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by assigned developer
- Includes: coding, debugging, unit testing (if integrated), documentation

**UnitTest Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by assigned developer
- Includes: writing tests, achieving coverage targets, debugging tests

**CodeReview Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by code reviewer
- Includes: review time, commenting, re-review after fixes

**TestCase Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by assigned QA specialist
- Includes: test case design, test data preparation, test set creation

**TestExec Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by assigned QA specialist
- Includes: test execution, bug reporting, re-testing

**DevOps Sub-Task**:

- Estimated during estimation session after grooming
- Time reported by assigned DevOps specialist
- Includes: environment setup, CI/CD configuration, deployment

**Bug Sub-Task** (found during QA):

- Estimated by assigned developer when moving to `In Progress`
- Time reported by assigned developer
- Includes: investigation, fixing, testing

**Question Sub-Task**:

- Estimated by responsible person when moving to `In Progress`
- Time reported by person researching/answering
- Includes: research time, documentation review, investigation, answering

### 7.5 Time Reporting Workflow

**During Estimation** (Design sub-task):

1. Team estimates story points for Developer Story
2. Team creates all sub-tasks
3. Team estimates hours for each sub-task
4. Update `estimated_hours` in sub-task YAML frontmatter

**During Work** (all sub-tasks):

1. When starting work: move to `In Progress`
2. As work progresses: update `time_spent_hours` field
3. Optionally add daily time log in "Time Reporting" section
4. When complete: ensure `time_spent_hours` reflects actual time
5. Move to `Resolved` (time reporting is part of DoD)

**Sprint Reporting**:

- Sum `estimated_hours` for all sub-tasks in sprint
- Sum `time_spent_hours` for completed sub-tasks
- Calculate variance: actual vs. estimated
- Use for velocity tracking and future estimation

### 7.6 Time Reporting Rules

1. **Never report time on Feature Requests, Epics, or Developer Stories** - only sub-tasks
2. **Update time as work progresses** - don't wait until completion
3. **Be accurate** - time tracking helps improve future estimates
4. **Include all work types**: coding, testing, research, meetings, documentation
5. **Round to 0.25 hour increments** (15 minutes) for precision
6. **Update `time_spent_hours` before closing** sub-task (part of DoD)

---

## 8. Labels and Components

### 7.1 Label System

Labels are freeform strings for categorization:

**Common Label Categories**:

- **Area**: `frontend`, `backend`, `database`, `api`, `ui`, `llm-integration`
- **Type**: `bug`, `feature`, `enhancement`, `tech-debt`, `refactoring`
- **Priority**: `critical`, `urgent`, `nice-to-have`
- **Status Tags**: `needs-review`, `needs-testing`, `ready-for-prod`, `needs-grooming`, `waiting-for-uat`
- **Stage**: `analysis`, `design`, `implementation`, `testing`, `deployment`

**Label Format**:

- Lowercase with hyphens: `security-critical`, `needs-documentation`
- Store in YAML array: `labels: [backend, database, critical]`

### 7.2 Component System

Single-value field for primary system component:

- Use component names from architecture documentation
- Examples: `authentication`, `query-processor`, `llm-integration`, `database-layer`

---

## 8. Assignment System

### 8.1 Assignee Field

- Single assignee per ticket
- Value: agent name or person identifier
- Examples: `python-dev`, `architect`, `qa-eng`, `security-eng`
- `null` means unassigned

### 8.2 Assignment Rules

1. **Open state requirement**: All tasks in `Open` state MUST have an assignee to clarify ownership and accountability
2. **Work delegation**: Task assignee is responsible for sub-task decomposition as first activity after understanding requirements
3. **Starting work**: Only assigned tickets can move to `In Progress` or `Development`
4. **Reassignment**: Assignee can reassign to another agent with comment explaining reason
5. **Unassigning**: Unassigning moves ticket back to previous valid status with automatic comment
6. **Documentation**: Include comment when reassigning

### 8.3 Sub-Task Decomposition Requirements

#### CRITICAL: Work happens in sub-tasks, not parent tickets

1. **Developer Stories**: Assignee must decompose into sub-tasks BEFORE starting implementation:
   - DESIGN sub-task (grooming/estimation) - created first, closes first
   - DEV sub-tasks (development work)
   - UNITTEST sub-tasks (unit testing)
   - CODEREVIEW sub-tasks (peer review)
   - TESTCASE sub-tasks (test design)
   - TESTEXEC sub-tasks (test execution)
   - DEVOPS sub-tasks (if infrastructure changes needed)
   - BUG-SUB sub-tasks (created during QA for defects found)

2. **Feature Requests**: Sub-tasks auto-created at stage transitions:
   - BA-SUB and SA-SUB created when entering `Analysis` stage
   - BA-SUB and SA-SUB created when entering `In Development` stage

3. **Time Reporting**: ALL time reporting done at sub-task level only
   - Parent tickets (Epic, Feature Request, Developer Story): Time reporting NOT allowed
   - All actual work tracked in sub-tasks
   - Parent tickets track status aggregation only

4. **Decomposition Timing**: Sub-task creation is FIRST activity after:
   - Understanding task requirements
   - Reviewing acceptance criteria
   - Creating clarification questions if needed (via Question sub-tasks)
   - BEFORE any implementation work begins

---

## 9. LLM Agent Operations Guide

### 9.1 Creating a New Ticket

**Process**:

1. Determine ticket type (epic, story, subtask, question)
2. **If creating Question**: Follow Question creation process (§9.10)
3. Generate next sequential ID for that type
4. Create folder in appropriate location
5. Create ticket file with YAML frontmatter and content
6. Update parent ticket if applicable
7. Add initial comment explaining creation

**Example: Creating Developer Story**:

```python
# Pseudocode for agent
1. Find parent Feature Request folder: tracker/FEATURE-001/
2. List existing stories to determine next ID: DEV-STORY-003
3. Create folder: tracker/FEATURE-001/DEV-STORY-003/
4. Create file: tracker/FEATURE-001/DEV-STORY-003/developer-story.md
5. Set parent: FEATURE-001 in frontmatter (folder location - parent is Feature Request)
6. Set feature_request: FEATURE-001 in frontmatter (same as parent)
7. Set epic: EPIC-001 in frontmatter (Epic reference for reporting - inherited from Feature Request)
8. Set status: New
9. Set created/updated timestamps
10. Add initial comment explaining story purpose
11. Create "Epic Reference" link in Developer Story's links.md pointing to EPIC-001 (optional, for clarity)
12. Update Feature Request's status if needed (automatic based on children)
```

**Example: Creating Epic**:

```python
# Pseudocode for agent
1. Determine Epic location: tracker/EPIC-001/ (root level)
2. Create folder: tracker/EPIC-001/
3. Create file: tracker/EPIC-001/epic.md
4. Set feature_request: FEATURE-001 in frontmatter (link to Feature Request)
5. Set status: New
6. Set created/updated timestamps
7. Create links.md with "is contained in Feature" link to FEATURE-001
8. Add "Feature Contains" link in FEATURE-001/links.md pointing to this Epic
9. Add initial comment explaining Epic purpose
```

### 9.2 Reading a Ticket

**Process**:

1. Navigate to ticket folder
2. Parse YAML frontmatter for metadata
3. Parse Markdown sections for content
4. Read comments.md if exists
5. Read links.md if exists

**Key Points**:

- Frontmatter is YAML (structured data)
- Body is Markdown (human-readable)
- Comments are chronological
- Links use relative paths

### 9.3 Updating a Ticket

**Process**:

1. Read current ticket file
2. Modify required fields
3. Update `updated` timestamp
4. Validate status transition if changing status
5. Write updated file
6. Add comment documenting change
7. Update parent status if needed
8. **Validate and update bidirectional links** if ticket ID or parent changed

**Critical Rules**:

- NEVER modify `id` or `created` fields
- ALWAYS update `updated` timestamp
- Validate status transitions
- Check parent constraints
- Add explanatory comment for major changes
- **ALWAYS maintain bidirectional link consistency** when updating links

**When Updating Links in Ticket**:

1. If adding a new link:
   - Follow Link Update Process (§6.4)
   - Ensure reverse link created in target ticket
2. If removing a link:
   - Follow Link Deletion Process (§6.4)
   - Ensure reverse link removed from target ticket
3. If modifying a link target:
   - Remove old bidirectional pair
   - Create new bidirectional pair
4. **Atomic operation**: Both sides must succeed or both must rollback

### 9.4 Adding Comments

**Process**:

1. Check if `comments.md` exists in ticket folder
2. If not, create with header
3. Append new comment using standard format
4. Include author, timestamp, and content
5. Optionally include metadata changes

**Template**:

```markdown
## Comment by {agent-name} on {ISO8601-timestamp}

{Comment text here}

---
```

### 9.5 Creating and Managing Links

**Creating a New Link**:

1. **Validate prerequisites**:
   - Source ticket exists
   - Target ticket exists
   - Link type is valid for these ticket types
   - No duplicate link already exists
2. Check if `links.md` exists in source ticket folder
3. If not, create with header: `# Links for {TICKET-ID}`
4. Add link under appropriate section based on link type
5. Use relative path to target ticket file
6. **For bidirectional links**:
   - Determine reverse link type from mapping (\u00a76.4)
   - Check if target's `links.md` exists, create if needed
   - Add reverse link in target's `links.md` under appropriate section
   - Update both tickets' `updated` timestamp
   - Optionally add comment in both tickets documenting the link
7. **Verify consistency**: Read both files to confirm links created correctly

**Deleting a Link**:

1. **Identify link to delete** in source ticket's `links.md`
2. Remove link entry from source ticket's `links.md`
3. **For bidirectional links**:
   - Determine reverse link type
   - Remove corresponding reverse link from target ticket's `links.md`
   - Update both tickets' `updated` timestamp
   - Add comment in both tickets: \"Removed {link-type} link to/from {TICKET-ID}\"
4. **Verify cleanup**: Ensure no orphaned references remain
5. **Handle errors**: If deletion fails on one side, restore both links (rollback)

**Updating a Link (changing target or type)**:

1. Read current link details (source, target, type)
2. **Delete old link** (follow Deleting a Link process)
3. **Create new link** (follow Creating a New Link process)
4. Add comment explaining why link changed
5. **Atomic operation**: If new link creation fails, restore old link

**Bulk Link Operations**:

When a ticket is moved, renamed, or archived:

1. **Identify all links** to/from this ticket:
   - Read ticket's `links.md` (outgoing links)
   - Search all tickets for links to this ticket (incoming links)
2. **Update all references**:
   - Update paths in source ticket's `links.md` if ticket moved
   - Update paths in all tickets linking to this ticket
   - Maintain bidirectional consistency throughout
3. **Or remove all links** if archiving:
   - Follow Link Deletion process for each link
   - Update all referencing tickets

**Relative Path Calculation**:

- From developer story to another story in same feature request: `../DEV-STORY-XXX/developer-story.md`
- From developer story to parent feature request: `../feature-request.md`
- From developer story to epic (for reporting/reference): `../../EPIC-XXX/epic.md`
- From developer story to story in different feature request: `../../FEATURE-XXX/DEV-STORY-YYY/developer-story.md`

### 9.6 Checking Ticket Hierarchy

**Process**:

1. Read parent field from ticket frontmatter
2. Navigate to parent folder
3. Check parent status and constraints
4. For epics, list child folders to find all stories
5. For stories, list child folders to find all subtasks

### 9.7 Validating Status Changes

**Validation Checklist**:

```markdown
Before changing Developer Story to "Development":
- [ ] Status is "Open" (must be groomed and estimated)
- [ ] All sub-tasks created (Design, Development, UnitTest, TestCase, TestExec, DevOps if needed)
- [ ] All sub-tasks estimated with story points
- [ ] Ticket has assignee
- [ ] Release Notes field filled
- [ ] Parent Feature Request exists
- [ ] Epic reference in `epic` field exists (inherited from Feature Request)

Before changing Developer Story to "QA":
- [ ] All development sub-tasks are "Resolved"
- [ ] All unit test sub-tasks are "Resolved"
- [ ] Test cases created and linked

Before changing Developer Story to "Deployment":
- [ ] All test execution sub-tasks are "Resolved"
- [ ] No open bug sub-tasks
- [ ] All acceptance criteria checked (contain [x])

Before changing Developer Story to "Resolved":
- [ ] Successfully deployed to production
- [ ] All sub-tasks are "Closed"
- [ ] Backward compatibility guaranteed or version bumped

Before changing Epic to "Done":
- [ ] All child Developer Stories are "Closed"
- [ ] Parent Feature Request is not in "New"
```

### 9.9 Creating Question Tickets (Special Process)

**Pre-Creation Validation** (MANDATORY):

1. **Search Project QA Document**:

   ```python
   # Pseudocode
   qa_doc = read_file("tracker/project_qa.md")
   if search_keywords_in(qa_doc, question_keywords):
       # Answer might already exist - review and use existing answer
       return existing_answer
   ```

2. **Search Open Questions**:

   ```python
   # Find all QUESTION-* folders
   open_questions = find_questions_with_status(["Open", "Answered"])
   for q in open_questions:
       if similar_question(q, new_question):
           # Link to existing question instead
           create_link(new_question_parent, q, "relates-to")
           return
   ```

3. **Check Documentation**:
   - Search docs/ folder for relevant specs
   - Check ADRs in docs/deliverables/architecture/adr/
   - Review requirements in docs/deliverables/requirements/

4. **Check Code**:
   - Search for similar implementations
   - Check relevant modules and classes

**Creation Process**:

```python
# Pseudocode for creating Question
1. Validate parent ticket exists and is valid
2. Determine next QUESTION ID from counter
3. Create folder as sibling to parent:
   - Parent: FEATURE-001/DEV-STORY-005/
   - Question: FEATURE-001/DEV-STORY-005/QUESTION-015/
4. Create question.md with:
   - parent: DEV-STORY-005
   - addressed_to: "architect" or "Project Owner"
   - status: Open
   - Research Done section (filled)
5. Create automatic links:
   - Question → Parent: asks-about
   - Parent → Question: has-question
6. Block parent ticket (if Developer Story or Sub-Task)
7. Auto-assign to addressed_to
8. If addressed_to == "Project Owner":
   - Add label: requires-human-input
9. Add comment to parent about blocking
10. Update counter and index
```

**Validation Errors**:

- ERROR: Parent not specified
- ERROR: addressed_to not specified
- ERROR: Research Done section empty or incomplete
- WARNING: Similar question found in project_qa.md
- WARNING: Similar open question exists

### 9.10 Answering and Resolving Questions

**Process**:

1. **Answer the Question**:
   - Addressee opens question.md
   - Fills "Answer" section with detailed response
   - Includes references to documentation/code
   - Updates status: Open → Answered
   - Updates timestamp
   - Adds comment with summary

2. **Copy to Project QA Document** (Any agent can do this):

   ```python
   # When discovering resolved Question
   if question.status == "Answered" and not in_project_qa(question.id):
       answer_entry = format_qa_entry(question)
       append_to_section("tracker/project_qa.md", category, answer_entry)
       update_toc("tracker/project_qa.md")
       add_comment(question, "Added to project QA document")
   ```

3. **Unblock Parent** (Automatic - see §14.2):
   - System checks if all questions resolved
   - Auto-unblocks parent if no more open questions
   - Adds comment to parent

4. **Close Question**:
   - After answer acknowledged and used
   - Status: Answered → Closed
   - Archive in file system (remains in project_qa.md)

### 9.11 Error Handling

**Common Scenarios**:

1. **ID Collision**: Check existing folders before creating
2. **Invalid Status Transition**: Revert and add comment explaining why
3. **Missing Parent**: Cannot create child without valid parent
4. **Broken Links**: Validate target exists before creating link
5. **Malformed YAML**: Parse carefully, report errors clearly

---

## 10. System Configuration

### 10.1 Configuration File

File: `tracker/.tracker-config.md`

```yaml
---
version: 1.0
created: 2026-01-04
project: GenAI Foundations - Chatbot

# ID Counters (next available ID for each type)
counters:
  feature: 1
  epic: 1
  dev-story: 1
  question: 1
  design: 1
  development: 1
  unit-test: 1
  test-case: 1
  test-exec: 1
  devops: 1
  bug: 1

# Workflow Configuration
statuses:
  feature_request:
    - New
    - Open
    - Analysis
    - In Development
    - Waiting for Implementation
    - Resolved
    - Closed
  epic:
    - New
    - In Progress
    - Resolved
    - Done
  developer_story:
    - New
    - Analysis
    - Grooming
    - Open
    - Development
    - QA
    - Blocked
    - Deployment
    - Resolved
    - Closed
  question:
    - Open
    - Answered
    - Closed
    - Cancelled
  subtask:
    - Open
    - In Progress
    - Blocked
    - Resolved
    - Closed

# Priority Levels
priorities:
  - Low
  - Medium
  - High
  - Critical

# Default Values
defaults:
  status: New
  priority: Medium
  
# Sub-Task Type Definitions
sub_task_types:
  design: "Grooming and estimation activities"
  development: "Code implementation activities"
  unit-test: "Unit test development"
  test-case: "QA test case development"
  test-exec: "QA test execution"
  devops: "Infrastructure and deployment work"
  bug: "Defect found during testing"

# Special Ticket Types
special_types:
  question:
    description: "Clarification request between team members or to Project Owner"
    requires_human: "Only when addressed_to is 'Project Owner'"
    auto_routing: true
---

# Tracker Configuration

This file contains system-wide configuration for the issue tracking system.

## Agent Assignments

Map agent names to their specializations for automatic assignment suggestions:

- **architect**: Architecture, design decisions, requirements analysis
- **python-dev**: Python development, application code
- **databricks-eng**: Database, LLM endpoints, data integration
- **security-eng**: Security implementation, vulnerability assessment
- **devops-eng**: CI/CD, infrastructure, deployment
- **qa-eng**: Testing, quality assurance, UAT
- **ux-designer**: UI/UX design, accessibility

## Custom Labels

Project-specific labels can be defined here for consistency.
```

### 10.2 ID Counter Management

**Rules**:

1. Increment counter after creating ticket
2. Never reuse IDs (even if ticket deleted)
3. Counters are independent per type
4. Update `.tracker-config.md` after each ticket creation

---

## 11. README and Documentation

### 11.1 System README

File: `tracker/README.md`

**Contents**:

1. System overview and purpose
2. Quick start guide for agents
3. Folder structure explanation
4. File format reference
5. Status workflow diagram
6. Common operations guide
7. Troubleshooting tips
8. Examples of typical workflows

### 11.2 Required Documentation

**For Human Users**:

- Visual folder structure
- Status workflow diagram
- Example tickets with all sections
- Common operations walkthrough

**For LLM Agents**:

- Step-by-step operation guides
- Validation checklists
- Error handling procedures
- Example code/pseudocode
- Edge case handling

---

## 12. Data Integrity Rules

### 12.1 Immutable Fields

- `id`: Never change after creation
- `type`: Never change after creation
- `created`: Never change after creation

### 12.2 Required Updates

- `updated`: Update on ANY modification
- Parent status: Update when child status changes
- Comments: Add when making significant changes

### 12.3 Validation Rules

**On Ticket Creation**:

- Unique ID not already used
- Valid parent exists (for children)
- All required fields present
- Valid initial status

**On Ticket Update**:

- Valid status transition
- Parent constraints satisfied
- Acceptance criteria format correct
- Links point to existing tickets

### 12.4 Consistency Checks

Agents should periodically validate:

1. No orphaned children (parent exists)
2. No broken links (targets exist)
3. **Bidirectional link consistency**:
   - Every `blocks` link has corresponding `is-blocked-by` in target
   - Every `Feature Contains` has corresponding `is contained in Feature` in target
   - Every `depends-on` has corresponding `is-dependency-for` in target
   - Every `duplicates` has corresponding `duplicated by` in target
   - Every `asks-about` has corresponding `has-question` in target
   - Every `comes from` has corresponding `goes to` in target
   - Every `Contains` has corresponding `Contained in` in target
   - Every `relates-to` is symmetric (present in both tickets)
4. Parent statuses reflect children
5. All folders have required files
6. No ID gaps or duplicates
7. Frontmatter fields consistent with links (e.g., `epic` field matches Epic Link references)

### 12.5 Bidirectional Link Repair

**When inconsistency detected**:

1. **Missing reverse link**: Create missing reverse link in target ticket
2. **Orphaned reverse link**: Remove reverse link if source link doesn't exist
3. **Mismatched link types**: Synchronize to match current link type mappings
4. **Log all repairs**: Add comment in both tickets documenting repair action
5. **Report repairs**: Generate repair summary for human review

**Automatic Repair Process**:

```python
# Pseudocode for link consistency repair
for each ticket in tracker:
    for each link in ticket.links:
        target = resolve_link(link.target)
        if not target.exists():
            log_error("Broken link: {ticket.id} -> {link.target}")
            continue
        
        reverse_type = get_reverse_link_type(link.type)
        if not target.has_link(reverse_type, ticket.id):
            log_warning("Missing reverse link: {target.id} <- {ticket.id}")
            target.add_link(reverse_type, ticket.id, "Auto-repaired")
            target.add_comment("Auto-repaired missing reverse link from {ticket.id}")
            target.update_timestamp()
```

**Manual Intervention Required When**:

- Both tickets claim to be the "source" of a relationship
- Link types incompatible (e.g., blocks vs. relates-to)
- Target ticket deleted but link remains
- Circular dependency detected in blocking relationships

---

## 13. Search and Reporting

### 13.1 Fast Search Index

**Index File**: `tracker/.index.csv`

**Purpose**: Enable fast lookups and single-pass retrieval with full ticket information and paths.

**Index Structure** (CSV Format):

```csv
id,type,title,status,priority,assignee,reporter,parent,addressed_to,path,created,updated
FEATURE-001,feature-request,"Database Integration",Analysis,High,architect,project-owner,,,,FEATURE-001/feature-request.md,2026-01-01T10:00:00Z,2026-01-04T09:30:00Z
EPIC-001,epic,"User Authentication Use Case",In Progress,High,,,FEATURE-001,,FEATURE-001/EPIC-001/epic.md,2026-01-01T11:00:00Z,2026-01-04T10:00:00Z
DEV-STORY-001,developer-story,"Implement database connection pooling",Development,High,python-dev,architect,FEATURE-001,,FEATURE-001/DEV-STORY-001/developer-story.md,2026-01-02T09:00:00Z,2026-01-04T14:22:00Z
QUESTION-001,question,"Clarification on connection pool size",Open,High,architect,python-dev,DEV-STORY-001,architect,FEATURE-001/DEV-STORY-001/QUESTION-001/question.md,2026-01-04T10:30:00Z,2026-01-04T10:30:00Z
DESIGN-001,design,"Grooming and estimation for story",Resolved,Medium,python-dev,tech-lead,DEV-STORY-001,,FEATURE-001/DEV-STORY-001/DESIGN-001/subtask.md,2026-01-02T10:00:00Z,2026-01-03T16:00:00Z
DEV-001,development,"Implement connection pool class",In Progress,High,python-dev,python-dev,DEV-STORY-001,,FEATURE-001/DEV-STORY-001/DEV-001/subtask.md,2026-01-03T09:00:00Z,2026-01-04T14:00:00Z
UNITTEST-001,unit-test,"Unit tests for connection pool",Open,Medium,python-dev,python-dev,DEV-STORY-001,,FEATURE-001/DEV-STORY-001/UNITTEST-001/subtask.md,2026-01-03T09:30:00Z,2026-01-03T09:30:00Z
DEV-STORY-002,developer-story,"Session management implementation",QA,High,python-dev,architect,FEATURE-001,,FEATURE-001/DEV-STORY-002/developer-story.md,2026-01-02T10:00:00Z,2026-01-04T11:00:00Z
```

**CSV Header Explanation**:

- `id`: Unique ticket identifier
- `type`: Ticket type (feature-request, epic, developer-story, question, design, development, unit-test, test-case, test-exec, devops, bug)
- `title`: Short summary
- `status`: Current status
- `priority`: Priority level (Critical, High, Medium, Low)
- `assignee`: Assigned agent/person (empty if unassigned)
- `reporter`: Creator
- `parent`: Parent ticket ID (empty for Feature Requests)
- `addressed_to`: Target for Questions (empty for non-questions)
- `path`: Full relative path from tracker/ to ticket file
- `created`: Creation timestamp (ISO8601)
- `updated`: Last update timestamp (ISO8601)

**Advantages of CSV Format**:

1. **Single-Pass Retrieval**: Read once, filter by any column(s)
2. **Full Information**: All key fields in one row - no secondary lookups
3. **Path Included**: Direct file access without path reconstruction
4. **Human Readable**: Easy to inspect, grep, or edit manually
5. **Language Agnostic**: Easy to parse in Python, JavaScript, shell scripts
6. **Efficient Filtering**: Standard CSV libraries support fast filtering

**Index Update Strategy**:

1. Append new row when ticket created
2. Update row when ticket modified (rewrite entire file or use append-only with latest version)
3. Mark as deleted or remove row when ticket closed/archived
4. Rebuild from scratch periodically to clean up
5. Index includes only active tickets (exclude Closed/Cancelled if configured)

**Fast Search Operations** (Examples):

```python
# Python example using pandas
import pandas as pd

# Load index once
index = pd.read_csv('tracker/.index.csv')

# Find by assignee (single pass)
assigned_to_dev = index[index['assignee'] == 'python-dev']

# Find by status and priority (single pass)
high_priority_dev = index[(index['status'] == 'Development') & (index['priority'] == 'High')]

# Find questions addressed to architect (single pass)
questions_for_architect = index[(index['type'] == 'question') & (index['addressed_to'] == 'architect')]

# Find all blocked tickets (single pass)
blocked = index[index['status'] == 'Blocked']

# Complex query: High priority items assigned to dev that are blocked or in progress
dev_urgent = index[
    (index['assignee'] == 'python-dev') & 
    (index['priority'].isin(['High', 'Critical'])) &
    (index['status'].isin(['Blocked', 'Development', 'In Progress']))
]

# Get full path for direct file access
for _, ticket in dev_urgent.iterrows():
    full_path = f"tracker/{ticket['path']}"
    # Read file directly
```

```bash
# Shell example using grep and awk
# Find all tickets assigned to python-dev
grep ',python-dev,' tracker/.index.csv

# Find high priority open questions
grep ',question,' tracker/.index.csv | grep ',Open,' | grep ',High,'

# Count tickets by status
awk -F',' 'NR>1 {print $4}' tracker/.index.csv | sort | uniq -c
```

### 13.2 Finding Tickets

**By ID**: Navigate directly to folder structure OR filter index CSV by `id` column
**By Status**: Filter index CSV by `status` column (fast, single pass)
**By Assignee**: Filter index CSV by `assignee` column (fast, single pass)
**By Priority**: Filter index CSV by `priority` column (fast, single pass)
**By Type**: Filter index CSV by `type` column (e.g., all questions)
**By Label**: Scan frontmatter for labels array (no index support)
**By Text**: Search Markdown content of ticket files (no index support)
**Questions for Agent**: Filter index CSV by `type='question'` AND `addressed_to='agent-name'`
**Complex Queries**: Combine multiple CSV column filters in single pass

### 13.3 Generating Reports

**Status Report**:

- Count tickets by status
- Group by epic or component
- Show assignee distribution

**Progress Report**:

- Calculate completion percentage
- Show blocked items
- Identify overdue items

**Hierarchy View**:

- List all epics with child counts
- Show epic completion status
- Identify bottlenecks

---

## 14. Automatic Status Changes

### 14.1 Automatic Blocking from Questions

**Trigger**: When a Question ticket is created for a parent ticket

**Process**:

1. Question ticket created in parent ticket's folder (sibling level)
2. Automatic link created: Question `asks-about` Parent, Parent `has-question` Question
3. Parent ticket automatically changes to `Blocked` status (if not already blocked)
4. Comment added to parent: "Auto-blocked: question {QUESTION-ID} created, awaiting answer"
5. Update parent's `updated` timestamp
6. Update index

**Special Cases**:

- If parent already `Blocked` by other tickets: Add question to list of blockers
- If parent is Epic or Feature Request: Do not auto-block (only Developer Stories and Sub-Tasks)
- Multiple questions can block same parent

**Example**:

```text
DEV-STORY-001 (status: Development)
├── QUESTION-001 created (asks about authentication approach)
    └── DEV-STORY-001 auto-changes: Development → Blocked
    └── Comment: "Auto-blocked: question QUESTION-001 created, awaiting answer"

├── QUESTION-002 created (asks about error handling)
    └── DEV-STORY-001 remains: Blocked (already blocked by QUESTION-001)
    └── Comment: "Additional blocker: question QUESTION-002 created"
```

### 14.2 Automatic Unblocking from Questions

**Trigger**: When Question ticket is marked as `Answered` or `Closed`

**Process**:

1. Read Question's `asks-about` link to find parent ticket
2. Remove Question from parent's blocker list
3. **Trigger comprehensive unblocking check** (see §14.3)
4. Update index

**Note**: This is a special case that feeds into the general unblocking mechanism in §14.3.

**Example**:

```text
DEV-STORY-001 (status: Blocked)
├── QUESTION-001 (status: Answered) ← Resolved
├── QUESTION-002 (status: Answered) ← Resolved
    └── Triggers unblocking check in §14.3
    └── If no other blockers exist → DEV-STORY-001: Blocked → Development
```

```markdown

### 14.3 Comprehensive Automatic Unblocking (All Blocker Types)

**Trigger**: When any potential blocker is resolved:
- Question ticket marked `Answered` or `Closed`
- Ticket with `blocks` link marked `Resolved` or `Closed`
- Dependency ticket marked `Resolved` or `Closed`
- Any blocker status changes

**Comprehensive Blocker Check Process**:

1. **Identify blocked ticket** (from trigger)

2. **Check ALL blocker types**:
   ```python
   # Pseudocode for comprehensive check
   def check_all_blockers(ticket):
       blockers = []
       
       # Check Questions
       for question in ticket.has_question_links:
           if question.status in ["Open"]:
               blockers.append(question)
       
       # Check is-blocked-by links
       for blocker in ticket.is_blocked_by_links:
           if blocker.status not in ["Resolved", "Closed"]:
               blockers.append(blocker)
       
       # Check dependencies
       for dependency in ticket.depends_on_links:
           if dependency.status not in ["Resolved", "Closed"]:
               blockers.append(dependency)
       
       return blockers
   ```

1. **If NO active blockers remain**:
   - Change ticket status from `Blocked` to previous valid status
   - Add comment: "Auto-unblocked: all blockers resolved"
   - List resolved blockers in comment
   - Update timestamp
   - Update index

2. **If active blockers still exist**:
   - Ticket remains `Blocked`
   - Add comment: "Blocker {BLOCKER-ID} resolved, but {N} blockers remain: {LIST}"
   - Update timestamp

**Example - Multiple Blocker Types**:

```text
DEV-STORY-008 (status: Blocked by 4 items)
├── QUESTION-005 (status: Open) ← Question blocker
├── QUESTION-006 (status: Answered) ← Resolved ✓
├── DEV-STORY-005 blocks DEV-STORY-008 (status: Development) ← Blocked-by blocker
├── DEV-STORY-006 blocks DEV-STORY-008 (status: Resolved) ← Resolved ✓

Current active blockers: QUESTION-005, DEV-STORY-005
Action: DEV-STORY-008 remains Blocked
Comment: "Blockers resolved: QUESTION-006, DEV-STORY-006. Remaining: QUESTION-005, DEV-STORY-005"

--- Later ---

QUESTION-005 → Answered
DEV-STORY-005 → Resolved

All blockers resolved!
Action: DEV-STORY-008 auto-changes: Blocked → Development
Comment: "Auto-unblocked: all blockers resolved (QUESTION-005, QUESTION-006, DEV-STORY-005, DEV-STORY-006)"
```

**Blocker Resolution Summary Comment Format**:

```text
Auto-unblocked: all blockers resolved

Resolved blockers:
- [QUESTION-005](path/to/question.md) - Authentication approach clarification
- [QUESTION-006](path/to/question.md) - Error handling strategy  
- [DEV-STORY-005](path/to/story.md) - User authentication implementation
- [DEV-STORY-006](path/to/story.md) - Session management

Returning to previous status: Development
```

```markdown

### 14.4 Automatic Parent Closure

**Trigger**: When all child tickets of a parent are marked as `Closed`

**Process**:

1. **Developer Story to Epic**:
   - When last Developer Story in Epic marked `Closed`
   - Epic auto-transitions: `Resolved` → `Done`
   - Comment added to Epic: "Auto-closed: all child stories complete"

2. **Epic to Feature Request**:
   - When last Epic in Feature Request marked `Done`
   - Feature Request auto-transitions: `Resolved` → `Closed`
   - Comment added to Feature Request: "Auto-closed: all epics complete"

3. **Sub-Tasks to Developer Story**:
   - Sub-tasks closing does NOT auto-close Developer Story
   - But when all sub-tasks `Closed`, Developer Story can be moved to `Deployment` (validation check)

**Validation Before Auto-Closure**:
- All children must be in `Closed` state
- Parent must be in appropriate pre-closure state (`Resolved` for Epics, Feature Requests)
- DoD criteria for parent must be met

**Override**: Agents can manually prevent auto-closure by adding label `no-auto-close`

### 14.5 Automatic Status Propagation (Epic)

**Trigger**: When Developer Story status changes

**Process**:
1. Read parent Feature Request
2. Read Epic(s) linked to Feature Request
3. For each Epic, check all Feature Requests linked to that Epic
4. For each Feature Request, check all Developer Stories
5. Calculate Epic status:
   - If any child Developer Story (via Feature Request) is `Development`, `QA`, or `Deployment` → Epic: `In Progress`
   - If all child Developer Stories (via all Feature Requests) are `Resolved` → Epic: `Resolved`
   - If all child Developer Stories (via all Feature Requests) are `Closed` → Epic: `Done` (via auto-closure)
6. Update Epic status if changed
7. Add comment to Epic: "Auto-updated from child Feature Request/Developer Story status changes"

### 14.6 Question Auto-Assignment and Blocking

**Trigger**: When Question ticket created with `addressed_to` field

**Process**:
1. Validate that parent field is set (required)
2. Create Question folder as sibling to parent ticket
3. Create automatic bidirectional link: `asks-about` / `has-question`
4. Block parent ticket (see §14.1)
5. Check if `addressed_to` is "Project Owner":
   - If yes:
     - Set assignee to "Project Owner"
     - Add label: `requires-human-input`
     - Add comment: "This question requires input from Product Owner (human)"
   - If no:
     - Set assignee to value in `addressed_to`
     - Add label: `question-for-{addressed_to}`
     - Send notification (if notification system exists)
6. Update index with question routing info
7. Add comment to parent ticket about blocking

### 14.7 Automatic Operations Configuration

In `tracker/.tracker-config.md`:

```yaml
automatic_operations:
  enable_auto_block_on_question: true
  enable_auto_unblock_on_question_resolved: true
  enable_comprehensive_unblock_check: true  # Checks ALL blocker types
  enable_auto_parent_closure: true
  enable_auto_epic_status: true
  enable_question_routing: true
  
  # Blocker Types to Check
  unblock_check_types:
    - questions  # has-question links with status Open
    - blocked_by  # is-blocked-by links with status not Resolved/Closed
    - dependencies  # depends-on links with status not Resolved/Closed
  
  # Question Management
  require_research_before_question: true
  auto_populate_qa_document: false  # Manual for now
  check_duplicate_questions: true
  
  # Notification settings
  notify_on_question: true
  notify_on_unblock: true
  notify_on_all_blockers_resolved: true
```

---

## 15. Project QA Document

### 15.1 Purpose

**File**: `tracker/project_qa.md`

**Purpose**: Centralized repository of all answered questions from Question tickets. Serves as searchable knowledge base for agents to consult before creating new questions.

### 15.2 Document Structure

```markdown
# Project Q&A Knowledge Base

**Last Updated**: 2026-01-04T15:30:00Z  
**Total Entries**: 42

---

## Table of Contents

- [Architecture & Design](#architecture--design)
- [Implementation](#implementation)
- [Database & Data](#database--data)
- [Testing & QA](#testing--qa)
- [DevOps & Deployment](#devops--deployment)
- [Business Requirements](#business-requirements)
- [Project Owner Decisions](#project-owner-decisions)

---

## Architecture & Design

### Q1: [QUESTION-003] API Versioning Strategy

**Asked by**: python-dev  
**Addressed to**: architect  
**Related to**: [DEV-STORY-015](FEATURE-001/EPIC-002/DEV-STORY-015/developer-story.md)  
**Date**: 2026-01-03

**Question**:  
Should we implement API versioning using URL path (e.g., /v1/endpoint) or using headers (Accept: application/vnd.api+json;version=1)? What's the strategy for backward compatibility?

**Answer** (by architect):  
Use URL path versioning (/api/v1/, /api/v2/) for simplicity and clarity. This aligns with ADR-002. Maintain previous version for minimum 2 sprints after new version release. Version transitions must be documented in Release Notes.

**References**:
- [ADR-002: LLM Integration Architecture](docs/deliverables/architecture/adr/ADR-002-llm-integration-architecture.md)
- [API Design Guidelines](docs/technical/api_guidelines.md)

---

### Q2: [QUESTION-007] Connection Pool Size

**Asked by**: python-dev  
**Addressed to**: architect  
**Related to**: [DEV-STORY-001](FEATURE-001/DEV-STORY-001/developer-story.md)  
**Date**: 2026-01-04

**Question**:  
What should be the database connection pool size? Should it be configurable?

**Answer** (by architect):  
Set default pool size to 10 connections. Make it configurable via environment variable DB_POOL_SIZE. Pool must support dynamic scaling between min=5 and max=20 based on load. Use connection timeout of 30 seconds.

**References**:
- [ADR-003: Database Access Pattern](docs/deliverables/architecture/adr/ADR-003-database-access-pattern.md)

---

## Project Owner Decisions

### Q15: [QUESTION-025] Priority of Feature X vs Feature Y

**Asked by**: architect  
**Addressed to**: Project Owner (Human)  
**Related to**: [FEATURE-005](FEATURE-005/feature-request.md)  
**Date**: 2026-01-02

**Question**:  
Feature X (advanced search) and Feature Y (export functionality) both requested for Sprint 3. We have capacity for only one. Which should be prioritized?

**Answer** (by Project Owner):  
Prioritize Feature Y (export functionality) as it's critical for Q1 customer commitments. Feature X can be deferred to Sprint 4. Ensure export supports CSV and Excel formats.

**Business Context**:  
Customer contracts require export functionality by end of Q1. Advanced search is "nice to have" but not contractually obligated.

---
```

### 15.3 Maintenance Rules

**When Question Resolved**:

1. Any agent discovering resolved Question must:
   - Read the Answer section from question.md
   - Add entry to tracker/project_qa.md under appropriate category
   - Include: question text, answer text, asker, answerer, related tickets, references
   - Update "Last Updated" timestamp
   - Increment "Total Entries" counter
   - Add entry to Table of Contents if new category

**Format Requirements**:

- Each Q&A entry has unique ID matching Question ticket ID
- Include links to related tickets and documentation
- Use markdown formatting for readability
- Maintain chronological order within categories

**Categories**:

- Architecture & Design
- Implementation
- Database & Data
- Testing & QA
- DevOps & Deployment
- Business Requirements
- Project Owner Decisions (human-answered questions)

### 15.4 Search Before Creating Questions

**Mandatory Process Before Creating Question**:

1. **Search Project QA Document**:
   - Use Ctrl+F / text search in project_qa.md
   - Look for keywords related to question
   - Check relevant category section

2. **Review Documentation**:
   - Check docs/ folder for relevant specifications
   - Review ADRs for architecture decisions
   - Check technical documentation

3. **Review Code**:
   - Look at existing implementations
   - Check code comments and docstrings
   - Review similar features

4. **Check Open Questions**:
   - Search tracker/ for other QUESTION-* folders
   - Check if same/similar question already asked
   - If found, link to existing question instead of creating duplicate

5. **Document Research**:
   - Fill "Research Done" section in question.md
   - List all sources checked
   - Explain why existing sources insufficient

**Duplicate Detection**:

- If similar question found in project_qa.md: Use that answer, don't create Question
- If similar open Question found: Create link with `duplicates` or `relates-to`, add comment to existing Question
- If question partially answered: Create Question but reference partial answer in Research Done section

---

## 16. Migration and Integration

### 14.1 Import from External Systems

**From Jira**:

- Map Jira issue types to local types
- Convert custom fields to labels
- Import comments with timestamps
- Preserve link relationships
- Map Jira users to agent names

### 14.2 Export to External Systems

**To Jira**:

- Create issues via API
- Set standard fields
- Add comments as Jira comments
- Create issue links
- Apply labels

### 14.3 Synchronization Strategy

- **One-way sync**: Tracker is source of truth, export only
- **Periodic export**: Generate Jira issues from tracker on demand
- **Conflict resolution**: Tracker always wins

---

## 15. Best Practices for Agents

### 15.1 Creating Quality Tickets

- Write clear, specific titles
- Provide detailed descriptions
- Define measurable acceptance criteria
- Set realistic story points
- Add relevant labels
- Link to related tickets

### 15.2 Maintaining Tickets

- Update status promptly
- Add comments for context
- Keep acceptance criteria current
- Update timestamps correctly
- Validate before transitioning

### 15.3 Collaboration

- Use @mentions in comments
- Explain blockers clearly
- Document decisions
- Link related work
- Request reviews when ready

### 15.4 Status Management

- Don't skip statuses unnecessarily
- Add comments when blocking
- Verify criteria before marking done
- Update parent status appropriately

---

## 16. Implementation Phases

### Phase 1: Core Structure (Priority 1)

- [ ] Create 3-level folder structure (Feature Request → Epic → Developer Story)
- [ ] Define file formats for all task types
- [ ] Implement basic ticket CRUD for Feature Requests, Epics, Developer Stories
- [ ] Implement specialized sub-task types (Design, Development, UnitTest, TestCase, TestExec, DevOps, Bug)
- [ ] Stage-based status workflows for each task type
- [ ] ID generation system for all types

### Phase 2: Advanced Features (Priority 2)

- [ ] Comments system
- [ ] Two-way automatic link management (bidirectional sync)
- [ ] Hierarchy validation (Feature Request → Epic → Developer Story → Sub-Tasks)
- [ ] Status propagation (sub-tasks → story → epic → feature request)
- [ ] DoR/DoD validation for status transitions
- [ ] Release Notes field for Developer Stories
- [ ] Question ticket type as sibling to parent tickets
- [ ] Automatic blocking/unblocking on Question creation/resolution
- [ ] Project QA document (tracker/project_qa.md) maintenance
- [ ] Question validation: check QA doc, open questions, documentation before creation

### Phase 3: Agent Integration (Priority 3)

- [ ] Agent operation guides for Jira workflow
- [ ] Validation utilities (DoR/DoD checkers)
- [ ] Fast search index (.index.json) with by-assignee, by-status, by-priority lookups
- [ ] Search functions (by status, assignee, sprint, etc.) using index
- [ ] Reporting tools (epic progress, sprint burndown)
- [ ] Sub-task creation helpers
- [ ] Automatic status changes:
  - [ ] Comprehensive unblocking (checks ALL blocker types: Questions, blocks links, dependencies)
  - [ ] Parent closure when all children done
  - [ ] Epic status propagation
- [ ] Question routing and auto-assignment

### Phase 4: Enhancement (Priority 4)

- [ ] Import/export tools (Jira integration)
- [ ] Advanced queries (JQL-like syntax)
- [ ] Metrics and analytics (velocity, cycle time)
- [ ] Integration hooks (webhook-like notifications)

---

## 17. Open Questions and Decisions Needed

### 17.1 Technical Decisions

**Q1**: Should we support multiple assignees per ticket?

- **Current**: Single assignee only
- **Alternative**: Array of assignees
- **Recommendation**: Start with single, extend if needed

**Q2**: Should comments be in separate file or embedded in ticket file?

- **Current**: Separate `comments.md` file
- **Rationale**: Keeps ticket file focused, easier to parse
- **Trade-off**: More files to manage

**Q3**: How to handle ticket archival/deletion?

- **Proposal**: Move to `tracker/.archive/` folder preserving structure
- **Alternative**: Delete completely (not recommended)
- **Critical**: When archiving/deleting a ticket:
  1. Identify all tickets linking to this ticket
  2. Remove all bidirectional links:
     - Remove links from archived ticket's `links.md`
     - Remove reverse links from all referencing tickets' `links.md`
  3. Update all referencing tickets' `updated` timestamp
  4. Add comment in referencing tickets: "Removed link to archived ticket {ID}"
  5. If ticket is parent of children, block archival OR cascade archive children

**Q4**: Should we maintain an index file for fast lookups?

- **Proposal**: Optional `tracker/.index.json` generated on-demand
- **Trade-off**: Performance vs. simplicity

### 17.2 Workflow Decisions

**Q5**: Should status changes require comments?

- **Proposal**: Required for certain transitions (e.g., to Blocked, to Cancelled)
- **Optional**: For routine transitions (To Do → In Progress)

**Q6**: How to handle competing status updates?

- **Proposal**: Last write wins, add comment with conflict note
- **Future**: Implement optimistic locking with version numbers

---

## 18. Success Criteria

This design will be considered successful if:

1. **Usability**: LLM agents can create, read, and update tickets reliably
2. **Maintainability**: Humans can understand and modify tracker content
3. **Integrity**: Data relationships remain consistent
4. **Flexibility**: System adapts to evolving project needs
5. **Performance**: Operations complete in reasonable time (<1 second for typical reads)
6. **Git-Friendly**: Changes produce meaningful diffs
7. **Completeness**: All Jira-equivalent features supported

---

## 19. Appendix

### 19.1 Example Epic Ticket

See example in implementation phase.

### 19.2 Example Story Ticket

See example in implementation phase.

### 19.3 Example Subtask Ticket

See example in implementation phase.

### 19.4 Status Workflow Diagrams

**Feature Request Workflow**:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Open: Prioritized by PO
    Open --> Analysis: BA/SA start work
    Analysis --> InDevelopment: Analysis complete
    InDevelopment --> WaitingForImplementation: Design complete
    WaitingForImplementation --> Resolved: All epics done
    Resolved --> Closed: Archived
    Closed --> [*]
    
    note right of InDevelopment: In Development
    note right of WaitingForImplementation: Waiting for Implementation
```

**Epic (Use Case) Workflow**:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> InProgress: First story starts (auto)
    InProgress --> Resolved: All stories resolved
    Resolved --> Done: All stories closed
    Done --> [*]
    
    note right of InProgress: In Progress<br/>Auto-calculated from<br/>child Developer Stories
```

**Developer Story Workflow**:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Analysis: BA starts definition
    Analysis --> Grooming: Ready for estimation
    Grooming --> Open: Estimated & sub-tasks created
    Open --> Development: Sprint starts
    Open --> Blocked: Blocker identified
    Development --> QA: Dev complete
    Development --> Blocked: Blocker identified
    QA --> Deployment: Tests passed
    QA --> Blocked: Blocker identified
    Blocked --> Open: All blockers resolved (from Open)
    Blocked --> Development: All blockers resolved (from Dev)
    Blocked --> QA: All blockers resolved (from QA)
    Deployment --> Resolved: Deployed to production
    Resolved --> Closed: Sprint closed
    Closed --> [*]
    
    note right of Development: MUST complete<br/>within ONE SPRINT
    note right of Blocked: Questions, dependencies,<br/>or other blockers
```

**Question Workflow**:

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Answered: Response provided
    Open --> Cancelled: No longer relevant
    Answered --> Closed: Acknowledged
    Cancelled --> [*]
    Closed --> [*]
    
    note right of Open: Auto-assigned to<br/>addressed_to agent<br/>or Project Owner
```

**Sub-Task Workflow**:

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> InProgress: Work started
    Open --> Blocked: Blocker identified
    InProgress --> Resolved: Work complete
    InProgress --> Blocked: Blocker identified
    Blocked --> Open: All blockers resolved (from Open)
    Blocked --> InProgress: All blockers resolved (from In Progress)
    Resolved --> Closed: Archived
    Closed --> [*]
    
    note right of InProgress: In Progress
    note right of Blocked: Questions or dependencies
```

### 19.5 Quick Reference Card

**Bidirectional Link Operations Quick Guide**:

| Operation | Must Do | Must Not Do |
| --------- | ------- | ----------- |
| Add Link | Validate both tickets exist; Add forward link; Add reverse link; Update both timestamps | Don't add only one direction; Don't skip validation; Don't forget to rollback on failure |
| Remove Link | Remove forward link; Remove reverse link; Update both timestamps; Add comments | Don't leave orphaned reverse link; Don't skip one direction |
| Update Link | Remove old bidirectional pair; Create new bidirectional pair; Atomic operation | Don't update only one direction; Don't leave inconsistencies |

**Bidirectional Link Type Mapping**:

| Forward Link Type | Reverse Link Type | Symmetry |
| ----------------- | ----------------- | -------- |
| `Feature Contains` | `is contained in Feature` | Asymmetric |
| `Contains` | `Contained in` | Asymmetric |
| `blocks` | `is-blocked-by` | Asymmetric |
| `depends-on` | `is-dependency-for` | Asymmetric |
| `duplicates` | `duplicated by` | Asymmetric |
| `comes from` | `goes to` | Asymmetric |
| `asks-about` | `has-question` | Asymmetric |
| `relates-to` | `relates-to` | **Symmetric** |

### 19.6 Link Consistency Validation Template

See detailed pseudocode and implementation guidelines in the main validation section (§12.5).

**Quick Validation Checklist**:

Run this validation regularly (recommended: weekly or before major releases):

```bash
# Pseudocode for quick manual check
for each ticket in tracker/:
    if has links.md:
        for each link in links.md:
            check: target ticket exists
            check: reverse link exists in target
            check: reverse link type matches mapping
            report any inconsistencies
```

**Auto-Repair Decision Matrix**:

| Issue Type | Auto-Repair Safe? | Action |
| ---------- | ------------------ | ------ |
| Missing reverse link | ✅ Yes | Create reverse link with repair comment |
| Broken link (target missing) | ❌ No | Report for manual review |
| Orphaned reverse link | ⚠️ Conditional | Remove if source doesn't exist, otherwise report |
| Mismatched link types | ❌ No | Report for manual resolution |
| Duplicate links | ✅ Yes | Remove duplicates, keep one |

### 19.7 Common Operations with Link Consistency

**Create Feature Request**:

1. Determine next FEATURE ID
2. Create folder: tracker/FEATURE-XXX/
3. Create feature-request.md with frontmatter
4. Set status to New
5. Update counter in .tracker-config.md

**Create Epic under Feature Request**:

1. Determine next EPIC ID
2. Create folder: tracker/FEATURE-XXX/EPIC-YYY/
3. Create epic.md with parent: FEATURE-XXX
4. Set status to New
5. Update counter

**Create Developer Story under Epic**:

1. Determine next DEV-STORY ID
2. Create folder: tracker/FEATURE-XXX/EPIC-YYY/DEV-STORY-ZZZ/
3. Create developer-story.md with parent: EPIC-YYY, feature_request: FEATURE-XXX
4. Set status to New
5. Fill Release Notes field
6. Update counter

**Create Question Ticket** (MUST validate first):

1. Search tracker/project_qa.md for similar questions
2. Search for open QUESTION-* tickets
3. Check docs/ and code for answer
4. Document research in "Research Done" section
5. Determine next QUESTION ID
6. Create folder as sibling to parent: PARENT-FOLDER/QUESTION-XXX/
7. Create question.md with parent and addressed_to fields
8. System creates bidirectional links (asks-about / has-question)
9. System auto-blocks parent ticket
10. System auto-assigns to addressed_to agent
11. If addressed_to = "Project Owner", add label: requires-human-input
12. Update counter and index

**Create Sub-Tasks for Developer Story**:

1. Create DESIGN-XXX/ with subtask.md (sub_task_type: design)
2. Create DEV-XXX/ with subtask.md (sub_task_type: development)
3. Create UNITTEST-XXX/ with subtask.md (sub_task_type: unittest)
4. Create TESTCASE-XXX/ with subtask.md (sub_task_type: testcase)
5. Create TESTEXEC-XXX/ with subtask.md (sub_task_type: testexec)
6. Create DEVOPS-XXX/ if needed (sub_task_type: devops)
7. Create BUG-XXX/ if defect found (sub_task_type: bug)

**Update Status**:

1. Check DoR for target status
2. Validate transition for task type
3. Update status field
4. Update timestamp
5. Verify DoD for previous status
6. Add comment
7. Check and update parent status

**Add Comment**:

1. Open/create comments.md
2. Add header with author/time
3. Write comment body
4. Add separator (---)

**Create Link (Two-Way Automatic)**:

1. Determine link type (blocks, depends-on, relates-to, etc.)
2. **Validate**: Verify both source and target tickets exist
3. **Validate**: Check for duplicate - link doesn't already exist
4. Create link in source ticket's links.md
5. **Automatic**: System creates reverse link in target ticket's links.md
6. Both links reference each other with proper paths
7. Update both tickets' `updated` timestamp
8. **Verify**: Read both links.md files to confirm consistency
9. **Rollback**: If either step 4 or 5 fails, remove both links
10. Optionally add comment in both tickets documenting the link creation

**Remove Link (Two-Way Automatic)**:

1. Identify link to remove by type and target ID
2. **Validate**: Verify link exists in source ticket's links.md
3. Remove link entry from source ticket's links.md
4. **Automatic**: System removes reverse link from target ticket's links.md
5. Update both tickets' `updated` timestamp
6. **Verify**: Confirm both links removed
7. **Rollback**: If deletion fails on one side, restore both links
8. Add comment in both tickets: \"Removed {link-type} relationship\"

**Validate Link Consistency**:

1. Read all tickets' links.md files
2. For each link, verify:
   - Target ticket exists
   - Reverse link exists in target
   - Reverse link points back to source
   - Link types are correct bidirectional pair
3. **Report inconsistencies**:
   - Missing reverse links
   - Broken links (target doesn't exist)
   - Mismatched link types
   - Orphaned links (source ticket doesn't reference target)
4. **Auto-repair** (optional, with logging):
   - Create missing reverse links
   - Remove orphaned links
   - Fix mismatched link types based on canonical mapping
5. Generate validation report with all findings and repairs

**Fast Search by Assignee**:

1. Read tracker/.index.csv (load once)
2. Filter by assignee column = "agent-name"
3. Returns rows with id, type, title, status, priority, path, timestamps
4. If index missing, fall back to file scanning
5. Use pandas, csv module, or grep for filtering

**Answer Question**:

1. Find question by ID
2. Fill "Answer" section in question.md
3. Update status: Open → Answered
4. Add comment with answer summary
5. Notify original reporter
6. Update index

---

## 20. Review and Approval

**Reviewers**:

- [ ] Architect - Design review
- [ ] Python Developer - Implementation feasibility
- [ ] QA Engineer - Testing perspective
- [ ] Technical Lead - Overall coordination

**Approval Criteria**:

- Design is complete and unambiguous
- LLM agents can implement operations
- File formats are well-defined
- Workflow rules are clear
- Examples are sufficient

**Next Steps After Approval**:

1. Implement Phase 1 (Core Structure)
2. Create example tickets for testing
3. Build agent utility functions
4. Write comprehensive tracker README
5. Test with actual project tickets

---

**Document Status**: Ready for Review  
**Estimated Implementation Effort**: 8-12 hours for full system  
**Dependencies**: None  
**Risks**: Learning curve for agents, potential file system performance at scale
