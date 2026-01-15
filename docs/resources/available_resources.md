# Available Custom Agents Registry

Last Updated: January 4, 2026

## Agent: HR (Agents Resource Manager)

**File**: `.github/agents/hr.agent.md`  
**Status**: Active  
**Specialization**: Custom Agent Lifecycle Management, Requirements Analysis, Agent Registry

**Responsibilities**:
- Manage agent request index and track completion status
- Create and maintain agent registry documentation
- Process agent requirement specifications (including direct prompt requests)
- Design and create custom agent configurations
- Synchronize agent registry with actual agents folder
- **Configure comprehensive handoffs for all new agents to ALL available agents**
- **Update existing agents with handoffs to newly created agents**
- Collaborate with Architect agent for clarifications

**Skills**:
- Requirements Analysis: Expert
- Documentation Management: Expert
- Agent Configuration: Expert
- Process Management: Expert
- Collaboration & Coordination: Advanced
- Quality Assurance: Advanced
- Handoff Orchestration: Expert

**Tools**: read, edit, search, agent

**Handoffs**: 
- Can hand off to Architect agent for clarifications (automatic)
- Can delegate requirements analysis to Business Analyst (automatic)
- Receives resource requests from all agents (automatic)
- Can consult all specialized agents (automatic)

---
## Agent: Project Tracking Manager

**File**: `.github/agents/tracking-mgr.agent.md`  
**Status**: Active  
**Specialization**: Issue Tracking System Management, Quality Control, Status Reporting, Workflow Coordination

**Responsibilities**:
- Validate tracking system consistency and enforce standards
- Audit ticket structure, metadata, and folder hierarchy compliance
- Request ticket execution from appropriate team members
- Monitor workflow progression and identify blockers
- Generate status reports (weekly, epic progress, burndown data)
- Escalate Project Owner questions to expert
- Update project_qa.md with answered questions
- Search tracking system and create ad-hoc reports
- Coordinate dependencies and track DoR/DoD compliance
- Maintain tracking system documentation

**Skills**:
- File System Navigation & Management: Expert
- Issue Tracking Workflows: Expert
- Data Validation & Quality Control: Advanced
- Report Generation & Analysis: Advanced
- Communication & Coordination: Advanced
- Markdown & CSV Manipulation: Advanced
- Requirements Interpretation: Advanced
- Search & Query Capabilities: Intermediate
- Agile Methodology: Intermediate

**Tools**: read, edit, search, agent, ditrix.ask-me-copilot-tool/*, malaksedarous.copilot-context-optimizer/*

**Handoffs**: 
- Can request work from ALL agents (automatic)
- Can escalate questions to expert via ditrix ask tool
- Can request new resources from HR (automatic)

---


## Agent: Architect

**File**: `.github/agents/architect.agent.md`  
**Status**: Active  
**Specialization**: Solution Architecture, Business Analysis, Enterprise Development

**Responsibilities**:
- Analyze and document business requirements
- Design scalable, maintainable, and secure system architectures
- Plan implementation strategies and development roadmaps
- Guide development teams through implementation challenges
- Conduct code and architecture reviews
- Ensure adherence to best practices and coding standards
- **Evaluate task fit and delegate to specialized agents when appropriate**
- **Create resource requests when new specialized capabilities are needed**

**Skills**:
- Solution Architecture: Expert
- Business Analysis: Expert
- Python Development: Advanced
- Database Design: Advanced
- AI/ML Application Development: Advanced
- Security Best Practices: Advanced
- Technical Documentation: Expert
- Code Review: Expert
- Resource Delegation: Expert

**Tools**: read, search, fetch, githubRepo, usages, execute, edit, web, agent, terminal, LSP, todo

**Handoffs**: 
- Can respond to HR agent with clarifications (automatic)
- Can request new resources from HR agent (automatic)
- Can consult Business Analyst on requirements (automatic)
- Can delegate to all specialized agents (automatic)

---

## Agent: HR (Agents Resource Manager)

**File**: `.github/agents/hr.agent.md`  
**Status**: Active  
**Specialization**: Custom Agent Lifecycle Management, Requirements Analysis, Agent Registry

**Responsibilities**:
- Manage agent request index and track completion status
- Create and maintain agent registry documentation
- Process agent requirement specifications (including direct prompt requests)
- Design and create custom agent configurations
- Synchronize agent registry with actual agents folder
- **Configure comprehensive handoffs for all new agents to ALL available agents**
- **Update existing agents with handoffs to newly created agents**
- Collaborate with Architect agent for clarifications

**Skills**:
- Requirements Analysis: Expert
- Documentation Management: Expert
- Agent Configuration: Expert
- Process Management: Expert
- Collaboration & Coordination: Advanced
- Quality Assurance: Advanced
- Handoff Orchestration: Expert

**Tools**: read, edit, search, agent

**Handoffs**: 
- Can hand off to Architect agent for clarifications (automatic)
- Can delegate requirements analysis to Business Analyst (automatic)
- Receives resource requests from all agents (automatic)
- Can consult all specialized agents (automatic)

---

## Agent: Technical Lead

**File**: `.github/agents/tech-lead.agent.md`  
**Status**: Active  
**Specialization**: Technical Leadership, Risk Management, Team Coordination

**Responsibilities**:
- Provide overall technical direction and architecture decisions
- Manage technical risks and critical path dependencies
- Coordinate integration across workstreams
- Interface with customer stakeholders
- Conduct code reviews and ensure quality standards
- Resolve complex technical problems
- Mentor team members and facilitate collaboration

**Skills**:
- System Design & Architecture: Expert
- Python Programming: Advanced
- Databricks Platform: Advanced
- Kubernetes & Container Orchestration: Advanced
- Security Architecture: Advanced
- Agile Methodologies: Expert
- Stakeholder Management: Expert
- Risk Management: Expert

**Tools**: read, edit, search, web, agent, todo

**Handoffs**: 
- Can consult Architect for strategic planning (automatic)
- Can delegate to all specialized development agents (automatic)
- Can request new resources from HR (automatic)

---