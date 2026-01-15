# Custom Agent System Overview

**Last Updated**: January 15, 2026

## CRITICAL OPERATING PRINCIPLE

**MANDATORY TICKET-FIRST RULE**: ALL agents MUST create or find a tracking ticket BEFORE executing any activity outside existing ticket scope. This is the FIRST mandatory action for any user request, self-initiated work, or activity not already covered by an assigned ticket.

**No exceptions**: Creating/finding the ticket is non-negotiable and must precede all analysis, implementation, testing, deployment, or any other execution work.

**CONSTRAINT/POLICY CHANGE HANDLING**: When any agent processes tickets that introduce or modify constraints, policies, or technical standards, they MUST follow the mandatory impact analysis process:
- ✅ Update all relevant documentation
- ✅ Search tracker for affected tickets
- ✅ Create remediation tickets for completed work
- ✅ Update in-progress and not-started tickets
- ✅ Establish bidirectional link chains
- ✅ Summarize total remediation effort

See "Handling Constraint and Policy Change Tickets" in TICKETING_WORKFLOW_STANDARD.md for complete process.

## System Architecture

This workspace implements an intelligent agent ecosystem with automatic resource delegation and dynamic team composition.

## Core Agents

### 1. Architect Agent (@architect)

**Role**: Solution Architect & Business Analyst

**Key Capabilities**:

- Evaluates if tasks match architectural/design responsibilities
- Automatically delegates specialized work to appropriate agents
- Creates resource requests when needed capabilities don't exist
- Reviews available resources before taking on non-architectural work

**Workflow**:

1. Receives user request
2. Evaluates task alignment with role
3. If matched → Proceeds with work
4. If not matched → Checks handoffs and available resources
5. If resource exists → Automatic handoff
6. If resource missing → Creates request file and queries HR agent

### 2. HR Agent (@HR)

**Role**: Agents Resource Manager

**Key Capabilities**:

- Processes resource requests from prompts or request files
- Creates custom agent configurations
- **CRITICAL**: Configures new agents with handoffs to ALL available agents
- Updates existing agents with handoffs to newly created agents
- Maintains agent registry synchronized with actual agents folder

**Workflow**:

1. Receives resource request (direct prompt or from file)
2. Creates request file if from prompt
3. Validates requirements (consults Architect if unclear)
4. Designs agent configuration
5. Creates `.agent.md` file in `.github/agents/`
6. **Adds handoffs in new agent for ALL available agents**
7. **Updates ALL existing agents with handoffs to new agent**
8. Registers agent in available resources
9. Marks request complete

## Handoff System

### Universal Requirements

**ALL agents must have**:

- Handoffs to ALL other available agents
- All handoffs use `send: true` (automatic submission)
- Role-appropriate handoff labels and prompts

### Role-Based Handoff Patterns

#### Developer Agents

- **→ Architect**: "Need architectural guidance", "Request new task"
- **→ QA/Testing**: "Request verification", "Need testing"
- **→ Specialists**: "Delegate specialized work" (DB, Security, etc.)
- **→ HR**: "Request new resource"

#### QA/Testing Agents

- **→ Developers**: "Report bug for fix", "Request code change"
- **→ Architect**: "Clarify acceptance criteria"
- **→ HR**: "Request specialized testing resource"

#### Specialist Agents

- **→ Architect**: "Validate design", "Clarify constraints"
- **→ Developers**: "Hand back completed work"
- **→ Other Specialists**: "Coordinate cross-specialty work"
- **→ HR**: "Request adjacent specialized resource"

#### Architect Agent

- **→ Developers**: "Delegate implementation"
- **→ Specialists**: "Request specialized analysis"
- **→ QA**: "Request validation"
- **→ HR**: "Request new resource"

#### HR Agent

- **→ Architect**: "Get clarification on requirements"
- **→ All Agents**: Query for capability assessment

### Handoff Configuration Format

```yaml
handoffs:
  - label: [Clear action-oriented description]
    agent: [target-agent-name]
    prompt: [Context and specific request for target]
    send: true  # REQUIRED
```

## Resource Request Process

### From User → HR Agent

User can request agents directly:

```text
@HR create an agent for database optimization with skills in SQL query tuning 
and index management at expert level
```

### From Architect → HR Agent

When Architect encounters work outside expertise:

1. **Create Request File**: `docs/resources/requests/REQ-XXX.md`

   ```markdown
   # Agent Request: REQ-XXX - Database Specialist
   
   **Status**: NEW
   **Created**: 2026-01-04
   **Created By**: Architect
   
   ## Role Definition
   Specialized database architect for query optimization and schema design
   
   ## Responsibilities
   1. Optimize SQL queries for performance
   2. Design database schemas and indexes
   3. Analyze query execution plans
   
   ## Required Skills
   | Skill | Proficiency Level | Description |
   |-------|-------------------|-------------|
   | SQL Optimization | Expert | Query tuning and execution plans |
   | Database Design | Advanced | Schema design and normalization |
   | Index Management | Advanced | Index strategy and maintenance |
   ```

2. **Update Request Index**: Add to `docs/resources/requests/request_index.md`

   ```markdown
   | REQ-001 | Database Specialist | NEW | 2026-01-04 | - | [REQ-001.md](REQ-001.md) |
   ```

3. **Handoff to HR**: Use "Request New Resource from HR" (automatic send: true)

## File Structure

```text
.github/agents/
├── architect.agent.md      # Solution Architect
├── hr.agent.md            # Resource Manager
└── [other-agents].agent.md

docs/resources/
├── available_resources.md  # Agent registry
```

## Key Features

### 1. Self-Organizing Team

- Agents automatically delegate to specialists
- New capabilities added dynamically via resource requests
- Team composition adapts to project needs

### 2. Seamless Workflows

- All handoffs use automatic send (send: true)
- No manual intervention needed for delegation
- Context passes automatically between agents

### 3. Comprehensive Coverage

- Every agent connected to all others via handoffs
- No isolated agents or capability gaps
- Clear escalation paths (all → HR for new resources)

### 4. Quality Assurance

- HR validates all agent configurations
- Architect reviews technical feasibility
- Mandatory handoff coverage ensures integration

## Example Workflow

**Scenario**: User asks Architect to optimize database queries

1. **Architect evaluates**: "This is database optimization, not architecture"
2. **Checks handoffs**: No Database Specialist handoff exists
3. **Reviews registry**: No Database Specialist in `available_resources.md`
4. **Creates request**: `REQ-001.md` with DB specialist requirements
5. **Updates index**: Adds REQ-001 with status NEW
6. **Handoffs to HR**: "I've created a resource request..." (automatic)
7. **HR processes**: Creates Database Specialist agent
8. **HR configures**: Adds handoffs to ALL agents (Architect, HR, others)
9. **HR updates**: Adds Database handoff to Architect agent
10. **HR registers**: Updates `available_resources.md`
11. **Architect uses**: Next DB request → automatic handoff to specialist

## Benefits

✅ **Dynamic Resource Allocation**: Team grows with project needs  
✅ **Automatic Delegation**: Work flows to right specialist automatically  
✅ **No Capability Gaps**: HR creates missing specialists on demand  
✅ **Clear Communication**: Role-based handoff patterns ensure clarity  
✅ **Fully Automated**: send: true eliminates manual handoff steps  
✅ **Self-Documenting**: Registry tracks all agents and relationships  

## Maintenance

### HR Agent Responsibilities

- Keep registry synchronized with agents folder
- Process resource requests promptly
- Ensure all agents have comprehensive handoffs
- Validate agent quality before marking requests complete

### Architect Agent Responsibilities

- Evaluate every task for proper delegation
- Create detailed resource requests when needed
- Trust specialists in their domains
- Review deliverables for consistency

### All Agents Responsibilities

- Use handoffs when work outside expertise
- Provide clear context in handoff prompts
- Maintain automatic send (send: true) for all handoffs
- Request new resources via HR when capability gaps identified
