# Secureshpere
SecureSphere is a cybersecurity-focused web application designed to enhance digital security through secure authentication, user protection, and modern security practices. It aims to provide a reliable and user-friendly platform for improving online safety and protecting sensitive information.
# SecureSphere – AI-Powered Business Cybersecurity Monitoring Platform

> **Project type:** Academic project  
> **Project level:** Academic prototype  
> **AI approach:** Hybrid (approved planning decision)  
> **Deployment target:** Cloud (approved planning decision)  
> **Project status:** Requirements and architecture planning  
> **Technology stack:** To be finalized and verified

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Proposed Solution](#3-proposed-solution)
4. [Project Objectives](#4-project-objectives)
5. [Target Users](#5-target-users)
6. [Scope and Features](#6-scope-and-features)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Hybrid AI Approach](#9-hybrid-ai-approach)
10. [System Architecture Overview](#10-system-architecture-overview)
11. [Technology Stack](#11-technology-stack)
12. [Prerequisites](#12-prerequisites)
13. [Project Structure](#13-project-structure)
14. [Installation and Setup](#14-installation-and-setup)
15. [Environment Configuration](#15-environment-configuration)
16. [Running the Application](#16-running-the-application)
17. [API Overview](#17-api-overview)
18. [Database Overview](#18-database-overview)
19. [Security Requirements](#19-security-requirements)
20. [Testing and Verification](#20-testing-and-verification)
21. [Development Workflow](#21-development-workflow)
22. [Coding Conventions](#22-coding-conventions)
23. [Limitations and Risks](#23-limitations-and-risks)
24. [Current Project Status](#24-current-project-status)
25. [Future Enhancements](#25-future-enhancements)
26. [Academic Assessment Objectives](#26-academic-assessment-objectives)
27. [Documentation Guide](#27-documentation-guide)
28. [Contribution and Change Guidelines](#28-contribution-and-change-guidelines)

---

## 1. Project Overview

**SecureSphere – AI-Powered Business Cybersecurity Monitoring Platform** is an academic software project designed to explore how a business can review cybersecurity-related events and potential security alerts through a centralized application.

The proposed platform aims to collect or accept security event information from explicitly supported and authorized sources, organize that information, apply defined detection rules, and present relevant findings through a user-friendly interface.

SecureSphere will use a **hybrid AI approach**. Conventional rule-based logic will handle clearly defined and testable conditions, while AI-assisted analysis may help explain, summarize, or prioritize selected findings. AI-generated information will be treated as advisory and will remain subject to human review.

The project is intended to demonstrate software engineering, application architecture, cybersecurity concepts, responsible AI integration, testing, and cloud deployment concepts. It is an academic prototype and must not be described as a certified or production-grade cybersecurity product.

### Key Project Decisions

| Item | Current decision |
|---|---|
| Project name | SecureSphere |
| Full title | AI-Powered Business Cybersecurity Monitoring Platform |
| Project level | Academic |
| AI approach | Hybrid |
| Deployment target | Cloud |
| Page planning | Derive pages from approved functional requirements |
| Frontend technology | Not finalized |
| Backend technology | Not finalized |
| Database | Not finalized |
| Cloud provider | Not finalized |
| AI model/provider | Not finalized |

---

## 2. Problem Statement

Businesses may generate security-related information across different systems, applications, and infrastructure components. Reviewing information from separate sources can be time-consuming, and important events may be difficult to identify when the data is fragmented or presented without sufficient context.

A user reviewing an event may also need help understanding why it matters, whether it matches a known rule, and what information should be examined next.

SecureSphere aims to address this problem within a defined academic scope by providing a centralized interface for supported security events and alerts. It will demonstrate how rule-based checks and AI-assisted explanations can work together to make selected security information easier to review.

The project does not claim that AI can identify every cyberattack or replace professional security monitoring services.

---

## 3. Proposed Solution

The proposed solution is a centralized application with the following conceptual workflow:

1. **Receive event information:** Accept security event data from approved integrations or controlled sample inputs.
2. **Validate input:** Check that incoming data follows the supported format and reject invalid input safely.
3. **Organize events:** Normalize and store supported event information according to the approved data model.
4. **Apply detection rules:** Evaluate events against documented, deterministic conditions.
5. **Use AI assistance where appropriate:** Send selected, minimized information to an approved AI component for explanation or summarization.
6. **Generate and present findings:** Display relevant event and alert information in the application.
7. **Support human review:** Allow authorized users to inspect findings and record appropriate review information if this capability is included in the approved scope.

The exact event sources, integrations, data formats, detection rules, AI provider, and user workflows must be finalized before implementation.

---

## 4. Project Objectives

The main objectives are:

- Develop a centralized application for reviewing supported cybersecurity-related events.
- Demonstrate controlled event input and validation.
- Implement transparent and testable rule-based detection.
- Explore AI-assisted explanations or summaries for selected findings.
- Present event and alert information through a clear interface.
- Apply secure coding and responsible data-handling practices.
- Create maintainable and well-documented software.
- Test the application using repeatable, controlled test cases.
- Demonstrate an appropriate cloud deployment approach within academic constraints.

---

## 5. Target Users

The following user groups are provisional and should be confirmed during requirements analysis:

| User type | Potential responsibility |
|---|---|
| Business owner or administrator | Review an overall monitoring summary |
| IT support staff | Review supported system events and alerts |
| Security learner or analyst | Examine event details and understand detection results |
| Project evaluator | Assess functionality, architecture, implementation, and documentation |

User roles, permissions, and access levels must be defined before authentication and authorization are implemented.

---

## 6. Scope and Features

The features below describe the proposed scope. They are **planned capabilities**, not a statement that the features have already been implemented.

### 6.1 Dashboard

A dashboard may provide a summarized view of the monitoring information available to the application.

Potential information includes:
- Total supported events received.
- Number of alerts generated.
- Alert status summaries.
- Recent event or alert activity.
- High-level monitoring information.

The exact metrics and visualizations must be selected based on available data and approved requirements. Do not display invented or simulated values as real monitoring results.

### 6.2 Event Input and Management

The application is expected to support event data from explicitly approved sources or controlled sample inputs.

Potential responsibilities:
- Accept supported event records.
- Validate required fields and data types.
- Normalize event information.
- Record relevant timestamps and source information.
- Handle malformed or duplicate input according to documented rules.

No integration should be assumed until its source, permissions, format, and implementation approach are approved.

### 6.3 Rule-Based Detection

A deterministic detection component may evaluate event data against documented rules.

Each rule should have:
- A unique identifier or name.
- A clear purpose.
- Defined input conditions.
- An expected result.
- A test case.
- A documented limitation.

Rules must be understandable and testable. A rule match should be presented as a finding requiring review, not automatically as proof of an attack.

### 6.4 Alert Management

The application may present alerts created by approved detection logic.

Potential capabilities:
- View alert details.
- Review related event information.
- Search and filter alerts.
- Display alert status.
- Record review notes or status changes if included in the final requirements.

Alert severity levels and status values must be defined consistently before implementation.

### 6.5 AI-Assisted Analysis

An approved AI component may help:
- Summarize selected event information.
- Explain why a rule-generated alert was raised.
- Present technical information in easier language.
- Suggest areas a human reviewer may investigate.

AI output must be clearly identified as generated content. It must not be treated as verified evidence or independently execute security-sensitive actions.

### 6.6 Authentication and Authorization

Authentication and role-based access may be included after the user roles and security requirements are approved.

If implemented, access checks must be enforced by the backend, not only by hiding interface elements.

### 6.7 Search and Filtering

Users may be able to search or filter supported events and alerts using approved fields such as date range, source, category, or status. The available filters must match the actual data model.

---

## 7. Functional Requirements

These are initial requirements for planning. They must be reviewed, prioritized, and given acceptance criteria before implementation.

| ID | Requirement | Description |
|---|---|---|
| FR-01 | Event input | The system should accept event data from explicitly supported sources or controlled sample input. |
| FR-02 | Input validation | The system should validate incoming data before processing it. |
| FR-03 | Event organization | The system should normalize and organize supported event records. |
| FR-04 | Rule-based analysis | The system should evaluate supported events against documented detection rules. |
| FR-05 | Alert presentation | The system should display generated alerts with relevant supporting information. |
| FR-06 | AI-assisted explanation | The system may provide an AI-generated explanation or summary for selected alerts. |
| FR-07 | Alert review | Users should be able to inspect alert details. |
| FR-08 | Search and filtering | Users should be able to find relevant events or alerts using approved filters. |
| FR-09 | Access control | Protected features should be available only to appropriately authorized users if authentication is included in the final scope. |

### Acceptance Criteria

Before a requirement is implemented, define:
- What input is required.
- What the system should do.
- What output is expected.
- How success will be tested.
- What invalid or exceptional cases must be handled.

A requirement should not be marked complete solely because code has been written.

---

## 8. Non-Functional Requirements

| Category | Expected requirement |
|---|---|
| Security | Protect credentials, validate untrusted input, and enforce authorization. |
| Usability | Present information in a clear and understandable manner. |
| Maintainability | Use modular code and documented conventions. |
| Reliability | Handle invalid input and unavailable dependent services gracefully. |
| Performance | Define measurable response-time targets after expected workload is known. |
| Testability | Make important application behavior verifiable through repeatable tests. |
| Privacy | Minimize collected data and define retention requirements before using real data. |
| Scalability | Avoid unnecessary architectural restrictions while keeping the academic implementation manageable. |
| Portability | Document the supported development and deployment environments once selected. |

---

## 9. Hybrid AI Approach

SecureSphere has an approved planning decision to use a **hybrid AI approach**.

### 9.1 Rule-Based Component

Rule-based logic is responsible for conditions that can be expressed explicitly and tested consistently.

Examples of its responsibilities:
- Check whether required event fields are present.
- Evaluate an event against an approved condition.
- Assign a rule identifier when a condition matches.
- Produce a structured finding that can be reviewed.

The actual rules must be based on the approved event format and project requirements.

### 9.2 AI-Assisted Component

AI assistance may be used for tasks where language understanding or summarization is useful.

Potential responsibilities:
- Explain a rule-generated finding in simpler language.
- Summarize relevant event details.
- Help organize information for a human reviewer.

The AI provider, model, hosting method, prompt design, and evaluation process have not yet been finalized.

### 9.3 Responsible AI Requirements

- AI output must be labeled as AI-generated.
- AI output must not be presented as conclusive proof of an incident.
- Preserve the original event information used to create a finding.
- Validate AI responses before displaying or storing structured results.
- Handle timeouts, provider errors, and malformed responses.
- Do not allow AI output alone to perform destructive or security-sensitive actions.
- Avoid sending secrets or unnecessary sensitive information to external AI services.
- Evaluate AI output with controlled examples before relying on it in demonstrations.

---

## 10. System Architecture Overview

The following describes conceptual component responsibilities. It is not a finalized deployment diagram or technology selection.

| Component | Responsibility |
|---|---|
| User Interface | Display dashboards, events, alerts, and available user actions. |
| Application/API Layer | Validate requests, enforce authorization, and coordinate workflows. |
| Event Input/Ingestion | Accept data from approved and supported sources. |
| Detection Layer | Apply documented deterministic rules. |
| AI-Assisted Analysis | Explain or summarize selected findings using an approved AI component. |
| Persistence Layer | Store data required by approved features. |
| Audit and Operational Logging | Record important application actions and operational errors where required. |

### 10.1 Conceptual Data Flow

1. A permitted source provides an event or a user submits supported sample data.
2. The application validates the input and checks authorization where applicable.
3. The event is normalized into the approved internal format.
4. The detection component evaluates applicable rules.
5. Selected findings may be sent to the AI-assisted analysis component.
6. Approved event and alert information is stored according to the data policy.
7. Authorized users review the results through the interface.

The actual request flow, background processing, database operations, and service boundaries must be documented after the architecture is finalized.

For more details, refer to [`architecture.md`](architecture.md).

---

## 11. Technology Stack

**The technology stack has not been finalized.** Do not assume or install a framework, package, database, cloud service, or AI provider without an approved decision.

| Layer | Selection | Status |
|---|---|---|
| Frontend | To be selected | Pending |
| Backend | To be selected | Pending |
| Database | To be selected | Pending |
| AI/model integration | Hybrid approach; specific model/provider TBD | Partially decided |
| Cloud deployment | Cloud target; provider/services TBD | Partially decided |
| Authentication | To be selected if required | Pending |
| Testing tools | To be selected | Pending |
| Version control | To be confirmed from repository | Pending |

When a technology is selected, record its exact name, version, purpose, compatibility requirements, and reason for selection. Verify the choice against the actual project files.

---

## 12. Prerequisites

The required software and minimum versions depend on the final technology stack and are currently **TBD**.

Once selected, document:
- Supported operating system.
- Required language runtime and version.
- Package manager and version.
- Database server or service.
- Required browser or development tools.
- Cloud account or service requirements, if applicable.
- Any external service credentials needed for local development.

Do not publish untested version numbers or commands.

---

## 13. Project Structure

The final source-code structure must be based on the approved architecture and actual implementation.

The initial documentation files are:

```text
SecureSphere/
├── README.md
├── architecture.md
├── AGENTS.md
└── description.md
```

Application directories, source files, tests, configuration files, and deployment files should be added when their responsibilities and technology choices are approved.

Keep this section synchronized with the real repository. Do not list files that do not exist as if they have already been created.

---

## 14. Installation and Setup

Installation instructions will be completed after the technology stack and application structure are established.

The final setup guide should cover the following sequence:

1. Obtain the project repository.
2. Install the documented prerequisites.
3. Install project dependencies using the repository's actual package manager.
4. Create local environment configuration from the documented example file.
5. Configure the required database or services, if applicable.
6. Apply database migrations or initialization steps, if applicable.
7. Start the application using verified development commands.
8. Run the documented tests or health checks.

### Current Installation Status

No application installation command is documented yet because the language, framework, package manager, and dependency manifests have not been finalized.

---

## 15. Environment Configuration

Environment variables will be documented after the application requires them.

When configuration is implemented:
- Maintain a `.env.example` file containing placeholder values only.
- Explain the purpose of each variable.
- Identify which variables are required and which are optional.
- Validate required configuration at startup.
- Keep actual `.env` files and credentials out of version control.
- Never place real API keys, passwords, tokens, or private keys in README examples.

No environment variable names are finalized at this stage.

---

## 16. Running the Application

Development and production commands are currently **TBD**.

When implemented, document separate instructions for:
- Starting the frontend.
- Starting the backend.
- Starting required supporting services.
- Running the application in development mode.
- Building the application for production.
- Starting the production deployment.
- Stopping local services safely.

Only add commands that have been checked against the actual repository and successfully verified in the intended environment.

---

## 17. API Overview

The API framework, endpoint paths, request formats, and response formats have not yet been finalized.

When API routes are implemented, document them in a table such as:

| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| TBD | TBD | To be documented from implemented API | Not defined |

For every implemented endpoint, record:
- HTTP method and route.
- Purpose.
- Authentication and authorization requirements.
- Request parameters or body schema.
- Successful response schema.
- Relevant error responses.
- Input validation behavior.

Do not create or document fictional endpoints.

---

## 18. Database Overview

The database technology and schema are not yet finalized.

After approval and implementation, document:
- Database name and supported version.
- Main entities or tables.
- Important fields and data types.
- Primary and foreign keys.
- Relationships between entities.
- Indexes and constraints.
- Migration and initialization process.
- Backup, retention, and deletion approach where applicable.

Do not describe a proposed entity or relationship as an implemented database structure.

---

## 19. Security Requirements

Security is a core consideration because SecureSphere handles cybersecurity-related information.

### 19.1 Application Security

- Validate all untrusted input on the server side.
- Enforce authorization for protected operations.
- Use secure session and authentication practices if login is implemented.
- Use parameterized database operations where applicable.
- Handle errors without exposing internal details or secrets.
- Apply least-privilege access.

### 19.2 Secrets and Configuration

- Never hardcode credentials or API keys.
- Store local secrets outside source control.
- Use an appropriate secret-management mechanism for deployment.
- Rotate exposed credentials and investigate accidental disclosure.

### 19.3 Data Protection

- Collect only data needed for approved functionality.
- Use synthetic, sanitized, or authorized data for development.
- Avoid sending secrets or unnecessary sensitive information to AI providers.
- Define retention and deletion behavior before processing real business logs.
- Restrict access to stored event and alert information.

### 19.4 Authorized Security Testing

Only test systems, accounts, networks, and data for which explicit authorization and scope have been established. SecureSphere development and demonstrations should use controlled lab environments or approved sample data.

---

## 20. Testing and Verification

Testing must demonstrate that implemented behavior matches approved requirements.

Potential test categories include:

| Test type | Purpose |
|---|---|
| Unit testing | Verify individual functions and components. |
| Integration testing | Verify communication between application components. |
| API testing | Verify request validation, responses, and error handling. |
| Input validation testing | Check handling of missing, malformed, or unexpected input. |
| Detection rule testing | Confirm that documented rules produce expected results for controlled test cases. |
| AI response testing | Evaluate output quality, invalid responses, and provider failures. |
| Security testing | Check relevant access controls and common application security risks. |
| User interface testing | Verify important user workflows and displayed information. |

### Verification Rules

- Run the relevant tests after making changes.
- Record the actual commands and results.
- Investigate failures instead of ignoring them.
- Clearly identify tests that could not be run.
- Do not claim a feature is verified based only on code inspection.
- Do not claim complete security or threat-detection coverage from limited tests.

---

## 21. Development Workflow

SecureSphere will use the workflow **Plan with ChatGPT, Execute with Codex, Review with ChatGPT**.

### Stage 1: Planning and Reasoning — ChatGPT

ChatGPT acts as the technical planner and development mentor.

Responsibilities:
- Understand the requirement.
- Break it into manageable tasks.
- Discuss implementation options.
- Identify edge cases and risks.
- Check consistency with project documentation.
- Prepare clear instructions for Codex.

**Expected output:** An implementation plan with scope, decisions, affected files, acceptance criteria, and instructions.

### Stage 2: Repository Execution — Codex

Codex acts as the repository-level implementation assistant.

Responsibilities:
- Inspect the repository before changing files.
- Follow the approved architecture and existing conventions.
- Create or modify the required code.
- Run relevant commands and tests.
- Troubleshoot errors.
- Report changed files and actual test results.

**Expected output:** Code changes, created files, execution evidence, and a report of unresolved issues.

### Stage 3: Review and Verification — ChatGPT

ChatGPT acts as the technical reviewer.

Responsibilities:
- Compare the implementation with the approved requirements.
- Review architectural consistency.
- Identify missing functionality and potential security issues.
- Review available test evidence.
- Suggest corrections.
- Prepare the next task.

**Expected output:** A review report with completed items, issues, corrections, and next steps.

### Development Cycle

```text
Plan
  ↓
Implement
  ↓
Test
  ↓
Review
  ↓
Correct
  ↓
Approve
  ↓
Next Task
```

A task must not be marked complete until the required verification has been performed and its result has been reported.

---

## 22. Coding Conventions

All contributors and AI coding agents must:

1. Inspect existing code before proposing modifications.
2. Follow the repository's established naming and formatting conventions.
3. Prefer existing dependencies and utilities when appropriate.
4. Avoid unnecessary packages and architectural complexity.
5. Keep functions and components focused on clear responsibilities.
6. Handle expected errors explicitly.
7. Validate untrusted input.
8. Avoid hardcoded secrets and environment-specific assumptions.
9. Add or update tests for meaningful behavior changes.
10. Update documentation when implementation details change.

More detailed AI coding instructions are maintained in [`AGENTS.md`](AGENTS.md).

---

## 23. Limitations and Risks

### 23.1 False Positives

A legitimate event may match a detection rule and be presented as suspicious. Findings must be reviewed in context.

### 23.2 False Negatives

The application may not identify every suspicious event. A lack of alerts does not prove that a system is secure.

### 23.3 Data Quality

Incomplete, inconsistent, or incorrectly timestamped event data can reduce the usefulness of analysis.

### 23.4 AI Reliability

AI-generated explanations may be inaccurate, incomplete, or misleading. They must remain advisory and be checked against the underlying event information.

### 23.5 Integration Constraints

External data sources may require permissions, credentials, compatible formats, and additional development. Integrations must not be assumed to exist.

### 23.6 Cloud Cost and Availability

Cloud services may have usage costs, limits, and availability constraints. The deployment design must fit the academic budget and include appropriate resource controls.

### 23.7 Academic Scope

The project is an educational prototype. It is not a certified SIEM, EDR, intrusion prevention system, or substitute for a professional security team.

---

## 24. Current Project Status

This status reflects the planning information currently established. Update it only when repository evidence or an approved decision supports a change.

| Area | Current status |
|---|---|
| Project title and direction | Selected |
| Academic project level | Selected |
| Hybrid AI approach | Selected at planning level |
| Cloud deployment target | Selected at planning level |
| Page planning approach | Derive from approved requirements |
| Detailed functional requirements | Initial draft; needs approval |
| Non-functional requirements | Initial draft; needs approval |
| Frontend technology | Pending |
| Backend technology | Pending |
| Database | Pending |
| AI model/provider | Pending |
| Cloud provider/services | Pending |
| API design | Pending |
| Database schema | Pending |
| Application source implementation | Not yet verified in this documentation |
| Automated tests | Not yet verified |
| Cloud deployment | Not yet verified |

### Status Definitions

- **Planned:** Proposed but not implemented.
- **In progress:** Implementation has started.
- **Implemented:** Code has been added.
- **Verified:** Relevant checks have been run and evidence reviewed.
- **Blocked:** Work cannot proceed because a decision or dependency is missing.

Do not use “verified” when only implementation has been written.

---

## 25. Future Enhancements

The following are possible future directions, not committed requirements:

- Additional authorized event-source integrations.
- More configurable detection rules.
- Improved alert investigation workflows.
- Additional dashboard summaries and visualizations.
- More detailed audit and reporting capabilities.
- Evaluation of alternative AI models or providers.
- Improved operational monitoring and deployment automation.

Each enhancement must be evaluated for academic value, feasibility, security, cost, and scope before being approved.

---

## 26. Academic Assessment Objectives

The project should demonstrate:

- Understanding of a defined cybersecurity monitoring problem.
- Clear functional and non-functional requirements.
- Appropriate system architecture and technology selection.
- Correct implementation of the approved features.
- Responsible use of AI and explanation of its limitations.
- Secure handling of inputs, credentials, and data.
- Meaningful testing and verification evidence.
- Maintainable code and consistent documentation.
- A clear project demonstration and explanation of limitations.

The official assessment rubric or faculty instructions should be added when available. Do not assume grading criteria that have not been provided.

---

## 27. Documentation Guide

The project uses separate documentation files so each has a clear responsibility.

| File | Responsibility |
|---|---|
| `README.md` | Project overview, verified setup guide, development information, and current status. |
| `architecture.md` | System architecture, component responsibilities, data flow, security design, and architecture decisions. |
| `AGENTS.md` | Instructions and constraints for AI coding agents and contributors. |
| `description.md` | Detailed project concept, problem, proposed solution, target users, requirements, and objectives. |

### Documentation Rules

- Keep documents consistent with approved decisions and actual code.
- Avoid unnecessary duplication.
- Clearly label assumptions and pending decisions.
- Update documentation when relevant implementation changes are made.
- Never document a planned feature as completed.
- Never include real secrets or sensitive credentials.

---

## 28. Contribution and Change Guidelines

Before making a change:

1. Read the relevant project documentation.
2. Inspect the current repository and working tree.
3. Confirm the task and its acceptance criteria.
4. Identify affected files and possible side effects.
5. Explain important architectural or dependency changes.
6. Implement the smallest appropriate change.
7. Run relevant tests and checks.
8. Review the result and update documentation.
9. Report what changed, what was tested, and what remains unresolved.

Do not overwrite existing user work, remove files, or perform destructive repository operations without appropriate authorization.

---

## Final Project Principle

**Build SecureSphere as a secure, understandable, testable, and maintainable academic cybersecurity monitoring prototype.**

Prefer verified requirements over assumptions, transparent detection logic over unsupported claims, and AI assistance with human review over unquestioned AI decisions.

The project should demonstrate not only that an application can be built, but also that its design choices, implementation, limitations, and test results can be clearly explained and justified.
