# Project Documentation Index

## Documentation Structure

This project follows a structured documentation approach organized into logical folders:

```text
docs/
├── customer_input/          # Original requirements and constraints from stakeholders
│
├── deliverables/            # Project deliverables organized by discipline
│   ├── requirements/        # Requirements analysis, specifications, and use cases
│   ├── architecture/        # Architecture designs, decisions, and security assessments
│   │   └── adr/            # Architecture Decision Records (ADRs)
│   ├── development/         # Implementation plans and deployment guides
│   └── work_instructions/   # Role-specific workflow and process guides
│
├── resources/               # Agent and resource management
│
└── document_index.md        # This file - navigation hub for all documentation
```

---

## Customer Input Documents

- [Initial Task](customer_input/initial_task.md) - Core task description and basic requirements
- [Technical Constraints](customer_input/technical_constraints.md) - Platform and technical requirements

## Deliverables

### Requirements Documentation

- [Issue Tracking Storage Requirements](deliverables/requirements/issue_tracking_storage_requirements.md) - **v2.2 UPDATED - January 14, 2026:** Design specification for text file-based issue tracking system implementing complete 16-stage workflow (Feature Request → Epic → Developer Story → Sub-Tasks) with BA/SA sub-tasks, CodeReview sub-tasks, Question sub-tasks, **Task ticket type (general-purpose catch-all)**, comprehensive DoR/DoD criteria, time reporting, resolution types, **assignment rules for Open state, sub-task decomposition requirements, User/Project Owner activity tracking rules, and documentation-in-comments enforcement**

### Architecture Documentation

(not yet introduced)

#### Architecture Decision Records (ADRs)

(not yet introduced)

### Development Documentation

(not yet introduced)

### Work Instructions (Team Member Guides)

(not yet introduced)

## Issue Tracking System

### Tracker Files (File-Based Issue Tracking)

- [Tracker README](../tracker/README.md) - **v2.2 UPDATED - January 14, 2026:** Complete user guide for file-based issue tracking system with 16-stage workflow, Developer Stories nested in Features (not Epics), Epics at root level, comprehensive sub-task types (BA-SUB, SA-SUB, CODEREVIEW), **Task ticket type for general-purpose activities**, RESOURCE-REQ ticket type for agent/resource requests, **and documentation-in-comments rule enforcement**
- [Tracker Configuration](../tracker/.tracker-config.md) - **v2.1 UPDATED:** System configuration with updated folder structure, ID counters (including RESOURCE-REQ), status workflows for all task types including Resource Requests, 16 link types, automatic operations, DoR/DoD validation, and time reporting rules
- [Tracker Task-Type Instructions Index](../tracker/.instructions/index.md) - **v1.0 NEW - January 17, 2026:** Concise agent-facing algorithms and rules for each ticket type
- [Resource Request Template](../tracker/RESOURCE-REQ-TEMPLATE.md) - **v1.0 NEW:** Complete template and usage guide for creating Resource/Agent Request tickets within the tracker system (replaces standalone agent_request_template.md)
- [Project Q&A Knowledge Base](../tracker/project_qa.md) - **v1.0:** Centralized repository for all answered questions with searchable categories and maintenance guidelines
- [Fast Search Index](../tracker/.index.csv) - **v1.0 POPULATED:** CSV index for single-pass ticket retrieval (12 columns including full paths)

## Resources

- [Available Resources](resources/available_resources.md) - Registry of available agents and capabilities
- [Agent Definition Template](resources/agent_definition_template.md) - Template for defining new agent roles and capabilities

---

**Last Updated:** January 15, 2026  
