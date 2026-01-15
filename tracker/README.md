# Issue Tracking System - User Guide

**Version**: 2.2  
**Created**: 2026-01-04  
**Updated**: 2026-01-14  
**Purpose**: File-based issue tracking system for LLM agent collaboration implementing 16-stage workflow

---

## Overview

This tracker uses a file-system-based approach compatible with Jira T&R workflows, optimized for LLM agent operations.

### Hierarchy

```text
Physical Nesting:
  Feature Request → Developer Story → Sub-Tasks

Logical Linking:
  Feature Request ↔ Epic (organizational grouping)
  Developer Story ↔ Epic (Epic Link field)
  
Root Level Tickets:
  - Feature Requests (FEATURE-XXX/)
  - Epics (EPIC-XXX/)
  - Tasks (TASK-XXX/)
  - Bugs (BUG-XXX/)
  - Resource Requests (RESOURCE-REQ-XXX/)
```

### Key Principles

1. **16-Stage Workflow**: From backlog (Stage 0) to production deployment (Stage 16)
2. **Developer Stories in Features**: Physical nesting under Feature Request folders
3. **Epics at Root Level**: Logical organization units linked to Features and Stories
4. **Task Ticket Type**: General-purpose catch-all for activities not fitting other types; can be nested at any level or root
5. **Resource Requests**: Special ticket type for requesting new agents/resources (replaces standalone template)
6. **Questions Block Progress**: Creating a Question automatically blocks the parent ticket until answered
7. **Automatic Operations**: Status propagation, unblocking, parent closure happen automatically
8. **Complete Sub-Task Types**: BA-SUB, SA-SUB, DESIGN, DEV, UNITTEST, CODEREVIEW, TESTCASE, TESTEXEC, DEVOPS, BUG-SUB, QUESTION
9. **Knowledge Base**: All resolved questions stored in `project_qa.md`
10. **Bidirectional Link Consistency**: All links automatically maintain bidirectional integrity with atomic operations
11. **Documentation-in-Comments**: All ticket-related execution plans, summaries, and reports MUST be in ticket comments, NOT separate files
12. **User Activity Tracking**: All User/Project Owner activities must be documented as tickets

### Business vs Technical Terminology

**Use Business Language For:**

- **Epics**: End-to-end business scenarios ("Check room availability", "Sign new agreement with client", "Process customer refund")
- **Feature Requests**: Business capabilities ("View Agreement", "Edit Agent Prompt", "Calculate Tax")

**Use Technical Language For:**

- **Developer Stories**: Implementation tasks ("Implement OAuth2 authentication service", "Create PostgreSQL connection pool", "Add Redis caching layer")

**Enabler Tasks**:

- Technical prerequisites ("Setup development environment", "Configure CI/CD pipeline")
- Include as Developer Stories in first high-priority Feature Request that needs them

---

## Quick Start for Agents

### Before Creating a Question

**MANDATORY CHECKS**:

1. Search `project_qa.md` for similar questions
2. Check open `QUESTION-*` folders for duplicates
3. Review `docs/` documentation
4. Check relevant code files
5. Document research in "Research Done" section

### Creating Tickets

**Feature Request**:

```bash
mkdir tracker/FEATURE-XXX
# Create feature-request.md with YAML frontmatter
```

**Epic** (at root level, linked to Feature):

```bash
mkdir tracker/EPIC-YYY
# Create epic.md with feature_request: FEATURE-XXX
# Create links.md with "is contained in Feature" link
# Update FEATURE-XXX/links.md with "Feature Contains" link
```

**Developer Story under Feature Request**:

```bash
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ
# Create developer-story.md with:
#   parent: FEATURE-XXX (folder location)
#   feature_request: FEATURE-XXX (same as parent)
#   epic: EPIC-YYY (Epic Link field for logical grouping)
# Create links.md with Epic Link to EPIC-YYY
# Update EPIC-YYY/links.md with link to this story
```

**Question** (nested under parent task/sub-task):

```bash
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/QUESTION-NNN
# Create subtask.md with:
#   parent: DEV-STORY-ZZZ
#   addressed_to: architect (or "Project Owner" for human)
# System auto-blocks DEV-STORY-ZZZ until question answered
```

**Resource Request** (at root level, for requesting new agents):

```bash
mkdir tracker/RESOURCE-REQ-001
# Create resource-request.md using RESOURCE-REQ-TEMPLATE.md
# Include: role definition, responsibilities, required skills, deliverables, context
# Status workflow: New → Under Review → Approved → In Progress → Resolved → Closed
# See RESOURCE-REQ-TEMPLATE.md for complete guidance
```

**Task** (general-purpose, any level):

```bash
# Root level (no specific parent)
mkdir tracker/TASK-XXX

# Under Feature Request
mkdir tracker/FEATURE-XXX/TASK-YYY

# Under Epic
mkdir tracker/EPIC-XXX/TASK-YYY

# Under Developer Story
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/TASK-YYY

# Create task.md with:
#   type: task
#   parent: {PARENT-ID or null for root}
#   assignee: {agent-name}
#   reporter: {who-created-it}
# Use for: ad-hoc activities, documentation updates, research, admin tasks
# Place at most granular level identifiable
```

**Sub-Tasks under Developer Story**:

```bash
# Analysis/Design sub-tasks (for Feature Request)
mkdir tracker/FEATURE-XXX/BA-SUB-001    # Business Analyst work
mkdir tracker/FEATURE-XXX/SA-SUB-001    # Solution Architect work

# Implementation sub-tasks (for Developer Story)
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/DESIGN-001      # Grooming/estimation
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/DEV-001         # Development
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/UNITTEST-001    # Unit testing
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/CODEREVIEW-001  # Code review
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/TESTCASE-001    # Test case design
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/TESTEXEC-001    # Test execution
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/DEVOPS-001      # DevOps tasks
mkdir tracker/FEATURE-XXX/DEV-STORY-ZZZ/BUG-SUB-001     # Bugs found in QA
```

**Production/UAT Bug** (standalone at root level):

```bash
mkdir tracker/BUG-XXX
# Create bug.md with type: bug, affected_version
# Optional link to Feature Request if enhancement needed
```

### Status Workflows

**Feature Request** (16-Stage Workflow):

- Stage 0-1: New → Open (prioritized)
- Stage 2-4: Open → Analysis (BA/SA sub-tasks) → In Development
- Stage 5-7: In Development (design BA/SA sub-tasks) → Waiting for Implementation
- Stage 8-15: Implementation phase (stories progressing)
- Stage 16: Waiting for Implementation → Resolved (all Epics Done) → Closed

**Epic**: New → In Progress → Resolved → Done

- Status auto-calculated from linked Developer Stories

**Developer Story** (MUST complete in ONE SPRINT):

- Stage 3: New → Analysis (BA defines requirements)
- Stage 8: Analysis → Grooming → Open (all sub-tasks created/estimated)
- Stage 9-10: Open → Development (implementation)
- Stage 11: Development → QA (testing)
- Stage 12: QA → Deployment (ready for prod)
- Stage 14: Deployment → Resolved (deployed) → Closed
- Can enter `Blocked` from Open, Development, or QA
- Auto-returns to previous state when all blockers resolved

**Question**: Open → In Progress → Resolved → Closed (or Canceled)

**Sub-Task**: Open → In Progress → Resolved → Closed

- Can enter `Blocked` from Open or In Progress

---

## Automatic Operations

**Auto-Blocking** (when Question created):

- Question folder created as sibling to parent ticket
- Bidirectional links: `asks-about` / `has-question`
- Parent status → `Blocked`
- Question assigned to `addressed_to` agent

**Auto-Unblocking** (when all blockers resolved):

- System checks ALL blocker types:
  - Questions (`has-question` links with status Open)
  - Blocked-by links (`is-blocked-by` not Resolved/Closed)
  - Dependencies (`depends-on` not Resolved/Closed)
- If no active blockers → Status returns to previous state
- Comment added listing all resolved blockers

**Auto-Parent Closure**:

- When all Developer Stories in Epic → Closed: Epic → Done
- When all Epics in Feature Request → Done: Feature Request → Closed

**Epic Status Propagation**:

- Epic status auto-calculated from child Developer Story statuses

### Fast Search

Use `tracker/.index.csv` for quick lookups:

```python
import pandas as pd
index = pd.read_csv('tracker/.index.csv')

# Find by assignee
my_tickets = index[index['assignee'] == 'python-dev']

# High priority blocked items
blocked = index[(index['status'] == 'Blocked') & (index['priority'] == 'High')]

# Questions for me
questions = index[(index['type'] == 'question') & (index['addressed_to'] == 'architect')]
```

Or use shell:

```bash
# Find all your assignments
grep ',python-dev,' tracker/.index.csv

# High priority questions
grep ',question,' tracker/.index.csv | grep ',High,'
```

---

## File Formats

### Ticket Files

All tickets use YAML frontmatter + Markdown body:

```yaml
---
id: DEV-STORY-001
type: developer-story
title: Implement database connection pooling
status: Development
priority: High
created: 2026-01-04T10:00:00Z
updated: 2026-01-04T15:00:00Z
assignee: python-dev
reporter: architect
parent: EPIC-001
feature_request: FEATURE-001
labels: [backend, database]
---

## Description

Detailed explanation...

## Acceptance Criteria

- [ ] Connection pool created with configurable size
- [ ] Pool supports min/max connections
- [ ] Timeout handling implemented

## Technical Notes

...
```

### Comments File

`comments.md` (optional, created when first comment added):

```markdown
# Comments for DEV-STORY-001

## Comment by python-dev on 2026-01-04T10:45:00Z

Started implementation of connection pool.

---

## Comment by architect on 2026-01-04T11:00:00Z

@python-dev Ensure thread safety for connection acquisition.

---
```

### Links File

`links.md` (optional, managed automatically):

```markdown
# Links for DEV-STORY-001

## Blocks
- [DEV-STORY-005](../../FEATURE-002/EPIC-002/DEV-STORY-005/developer-story.md) - Needs this first

## Has Question
- [QUESTION-001](QUESTION-001/question.md) - Pool size clarification

## Depends On
- [DEV-STORY-003](../DEV-STORY-003/developer-story.md) - Requires auth module
```

---

## Common Operations

### Answer a Question

1. Open `QUESTION-XXX/question.md`
2. Fill "Answer" section
3. Update status: Open → Answered
4. Add comment with summary
5. **IMPORTANT**: Copy Q&A to `project_qa.md` under appropriate category
6. System auto-unblocks parent if no other blockers

### Handle Blocking

**Question blocks you**:

- Review question in `QUESTION-XXX/question.md`
- Provide answer or route to correct person
- Wait for auto-unblock after resolution

**Dependency blocks you**:

- Check blocker ticket status
- Add comment to blocker if urgent
- System auto-unblocks when blocker resolved

**Manual block**:

- Create `blocks` link from your ticket to blocker
- System creates reverse `is-blocked-by` link automatically
- Your ticket status can be set to `Blocked`

### Update Ticket Status

1. Check Definition of Ready (DoR) for target status
2. Verify allowed transition in workflow
3. Update `status` field in frontmatter
4. Update `updated` timestamp
5. Verify Definition of Done (DoD) for previous status
6. Add comment explaining change
7. System handles parent updates automatically

### Create Links (Bidirectional with Consistency Validation)

**Creating a New Link**:

1. **Validate Prerequisites**:
   - Both source and target tickets exist
   - Link type is valid for these ticket types
   - No duplicate link exists
2. Create or open source ticket's `links.md`
3. Add link entry under appropriate section
4. Create or open target ticket's `links.md`
5. Determine reverse link type from mapping (see Link Type Mapping below)
6. Add reverse link entry in target
7. Update timestamps on both tickets
8. **Verify Consistency**: Read both files to confirm bidirectional link exists
9. **Rollback on Failure**: If target write fails, remove source link

**Deleting a Link**:

1. Identify both forward and reverse links
2. Remove forward link from source `links.md`
3. Remove reverse link from target `links.md`
4. Update timestamps on both tickets
5. Add comments explaining removal (if significant)
6. **Atomic Operation**: Both sides succeed or both rollback

**Updating a Link**:

1. Delete old bidirectional link pair (follow Deletion Process)
2. Create new bidirectional link pair (follow Creation Process)
3. Add comment explaining change
4. **Atomic Operation**: Both delete and create must succeed

**Link Type Mapping** (Forward → Reverse):

- `Feature Contains` ↔ `is contained in Feature`
- `Epic Link` ↔ `Epic Link` (symmetric)
- `Contains` ↔ `Contained in`
- `blocks` ↔ `is-blocked-by`
- `depends-on` ↔ `is-dependency-for`
- `relates-to` ↔ `relates-to` (symmetric)
- `duplicates` ↔ `duplicated by`
- `comes from` ↔ `goes to`
- `asks-about` ↔ `has-question`

**Consistency Validation** (Run Weekly):

- Check all forward links have corresponding reverse links
- Check all reverse links have valid source links
- Identify broken links (target doesn't exist)
- Report orphaned links (reverse exists but forward doesn't)
- Auto-repair safe issues (missing reverse links, duplicates)
- Flag for manual review (broken links, mismatched types)

---

## Link Consistency Management

### Automatic Bidirectional Links

All links in this system are bidirectional and must maintain consistency:

**Critical Rule**: When adding, removing, or updating links in any ticket, ALWAYS update both sides atomically.

### When Updating Links in a Ticket

**Adding a Link**:

1. Validate both tickets exist
2. Check for duplicate links
3. Add forward link to source `links.md`
4. Add reverse link to target `links.md`
5. Update timestamps on both tickets
6. Verify consistency by reading both files
7. **If any step fails**: Rollback all changes

**Removing a Link**:

1. Remove forward link from source `links.md`
2. Remove reverse link from target `links.md`
3. Update timestamps on both tickets
4. Add comments if removal is significant
5. **Atomic Operation**: Both succeed or both rollback

**Modifying a Link**:

1. Remove old bidirectional link pair
2. Create new bidirectional link pair
3. Add comment explaining change
4. **Atomic Operation**: Both operations must succeed

### Link Validation and Repair

**Regular Validation** (recommended weekly):

```bash
# Pseudocode for validation script
for each ticket in tracker/:
  read links.md
  for each link:
    verify target ticket exists
    verify reverse link exists in target
    verify link types match (forward ↔ reverse mapping)
    if inconsistency found:
      report issue
      attempt auto-repair if safe
```

**Auto-Repair (Safe Issues)**:

- Missing reverse link → Create it with repair comment
- Duplicate links → Remove duplicates, keep first
- Orphaned reverse link (source missing) → Remove if source archived

**Manual Review Required**:

- Broken link (target doesn't exist, not archived)
- Mismatched link types (forward/reverse don't match mapping)
- Circular dependencies
- Conflicting parent relationships

### Archival and Link Cleanup

When archiving a ticket:

1. **Identify all tickets linking to this ticket**
2. **Remove all bidirectional links** from both sides
3. **Update timestamps** on all referencing tickets
4. **Add comments**: "Removed link to archived ticket {ID}"
5. **Block archival** OR **cascade archive** if ticket is parent

---

## Project QA Document

**File**: `project_qa.md`

**Purpose**: Centralized knowledge base of all answered questions. Check this BEFORE creating new questions!

**Structure**: Organized by categories (Architecture, Implementation, Database, Testing, DevOps, Business, Project Owner Decisions)

**Maintenance**: When any Question resolved, copy to project_qa.md with full context and references.

---

## Configuration

See `.tracker-config.md` for:

- ID counters (next available for each type)
- Workflow statuses by ticket type
- Priority levels
- Automatic operation settings
- Agent assignments

---

## Troubleshooting

**Problem**: Can't find ticket by assignee quickly  
**Solution**: Use `.index.csv` with grep or pandas filtering

**Problem**: Ticket stuck in Blocked status  
**Solution**: Check `links.md` for all blockers (Questions, is-blocked-by, depends-on). Resolve or remove invalid blockers.

**Problem**: Question same as existing  
**Solution**: Search `project_qa.md` first! Link to existing Question if found open.

**Problem**: Parent status not updating  
**Solution**: Check automatic operations enabled in `.tracker-config.md`

**Problem**: Index out of date  
**Solution**: Regenerate `.index.csv` from all ticket files (append new rows on create/update)

---

## Best Practices

1. **Research Before Asking**: Always check project_qa.md, docs/, and code before creating Questions
2. **Small Stories**: Keep Developer Stories completable in ONE SPRINT
3. **Clear Titles**: Use specific, actionable titles (not "Fix bug" but "Fix connection timeout in auth module")
4. **Update Regularly**: Update timestamps and add comments for all changes
5. **Link Related Work**: Create relates-to links for similar functionality
6. **Close Promptly**: Close tickets when truly done, don't leave in Resolved
7. **Document Answers**: Copy all resolved Questions to project_qa.md immediately
8. **Check Blockers**: Before starting work, verify no blockers exist
9. **Documentation in Comments**: ALL execution plans, summaries, and reports go in ticket comments (NOT separate files)
10. **Track User Activities**: Document all User/Project Owner requests as tickets

---

## Reference

**Full Documentation**: See `docs/deliverables/requirements/issue_tracking_storage_requirements.md`

**Jira Workflow Guide**: See `docs/deliverables/requirements/jira_workflow_and_usage_guide.md`

**Architecture Decisions**: See `docs/deliverables/architecture/adr/`

---

**Last Updated**: 2026-01-14  
**Maintained By**: Architect Agent  
**Questions**: Create QUESTION ticket addressed to "architect"
