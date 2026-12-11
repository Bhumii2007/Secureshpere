# SecureSphere – System Architecture

## 1. Introduction

### 1.1 Purpose

This document describes the technical architecture and design decisions of **SecureSphere – AI-Powered Business Cybersecurity Monitoring Platform**.

It explains how the frontend, backend, database, and AI service work together. It also defines the project folder structure, communication methods, security architecture, external integrations, and important technical decisions.

### 1.2 Project Overview

SecureSphere is an academic cybersecurity monitoring platform designed to help businesses monitor user activities, identify suspicious behaviour, manage security incidents, and understand potential security risks.

The platform uses a **hybrid AI approach**, combining rule-based detection and machine learning to identify unusual activities and generate explainable security alerts.

### 1.3 Architectural Principles

The system follows these principles:

- **Modularity:** Each major feature should have a separate module.
- **Scalability:** The architecture should support future feature expansion.
- **Security:** Authentication, authorization, and data protection must be considered throughout development.
- **Maintainability:** Code should be organized and easy to understand.
- **Separation of Concerns:** Frontend, backend, database, and AI responsibilities should remain separate.
- **Explainability:** Security alerts should provide understandable reasons.
- **Tenant Isolation:** One business must not access another business's private data.

---

## 2. High-Level Architecture

SecureSphere follows a modular client-server architecture using the MERN stack with a separate Python-based AI service.

### 2.1 Architecture Diagram

```text
                  USERS
                    |
                    v
          REACT FRONTEND
          (JavaScript + Tailwind)
                    |
             HTTPS / REST API
                    |
                    v
          NODE.JS + EXPRESS
              BACKEND
                    |
       +------------+------------+
       |            |            |
       v            v            v
   MONGODB       AI SERVICE    SOCKET.IO
   DATABASE      (PYTHON)      REAL-TIME
       |            |            |
       |            v            |
       |       SCikit-learn      |
       |       ML Detection     |
       |            |            |
       +------------+------------+
                    |
                    v
             SECURITY ALERTS
                    |
                    v
             USER DASHBOARD
```

### 2.2 Frontend Architecture

**Technology:** React.js, JavaScript, Tailwind CSS, Framer Motion, and Recharts or Chart.js.

The frontend provides the user interface through which users interact with SecureSphere.

Responsibilities:

- Display login and registration pages.
- Provide role-based dashboards.
- Display security alerts and incident information.
- Show activity monitoring data.
- Display security analytics and charts.
- Allow administrators to manage users and permissions.
- Display real-time notifications.
- Provide forms for configuration and incident management.

The frontend communicates with the backend using REST APIs over HTTPS. Socket.IO is used for real-time updates.

### 2.3 Backend Architecture

**Technology:** Node.js and Express.js.

The backend acts as the central processing layer of SecureSphere.

Responsibilities:

- Handle authentication and authorization.
- Validate incoming requests.
- Apply role-based access control.
- Enforce business-level tenant isolation.
- Receive and process activity events.
- Communicate with the AI service.
- Calculate and manage security risk.
- Create and manage security alerts.
- Manage incidents and audit logs.
- Communicate with MongoDB.
- Send real-time notifications.
- Integrate with external services such as email.

The backend is responsible for validating AI results before creating or updating security alerts.

### 2.4 Database Architecture

**Technology:** MongoDB with Mongoose.

MongoDB stores application data in collections.

Major logical data domains include:

| Collection / Domain | Purpose |
|---|---|
| Users | Stores user account information |
| Businesses | Stores business or organization details |
| Roles and Permissions | Stores access-control information |
| Activity Logs | Stores monitored user activities |
| Security Alerts | Stores detected security events |
| Incidents | Stores incident investigation records |
| Audit Logs | Records important system actions |
| Third-Party Access | Manages temporary external access |
| Security Scores | Stores security readiness information |
| Notifications | Stores user notifications |
| Simulation Records | Stores controlled simulation results |

Each business-related record should include an organization identifier where applicable. Backend queries must enforce tenant isolation.

---

## 3. Communication Between Components

### 3.1 Frontend to Backend

The React frontend communicates with the Express backend through REST APIs.

Example:

```text
React Frontend
      |
      | POST /api/v1/auth/login
      |
      v
Express Backend
      |
      v
Authentication Service
      |
      v
MongoDB
```

The backend validates the request, processes it, and returns an appropriate response.

### 3.2 Backend to Database

The backend uses Mongoose to interact with MongoDB.

Responsibilities include:

- Creating records.
- Reading records.
- Updating records.
- Deleting records when permitted.
- Validating database operations.
- Applying organization-level data filters.

### 3.3 Backend to AI Service

The backend communicates with the Python AI service through internal HTTP APIs.

Example workflow:

1. The backend receives an activity event.
2. It validates and preprocesses the event.
3. It sends the required data to the AI service.
4. The AI service performs rule-based or machine-learning analysis.
5. The AI service returns a detection result.
6. The backend evaluates the result and applies risk rules.
7. The backend creates or updates a security alert when required.

The AI service provides detection results. The backend remains responsible for application authorization, risk decisions, and final alert management.

### 3.4 Real-Time Communication

**Technology:** Socket.IO.

Socket.IO is used to send real-time updates to connected users.

Examples:

- New security alert notifications.
- Incident status updates.
- Dashboard activity updates.
- Security monitoring notifications.

Real-time events must be authorized. Users should receive only the events permitted for their role and organization.

### 3.5 External Integrations

Planned integrations include:

| Integration | Technology | Purpose |
|---|---|---|
| Email notifications | Nodemailer + SMTP | Send security notifications |
| Machine learning | Python + Scikit-learn | Detect unusual activity |
| Real-time communication | Socket.IO | Deliver live updates |
| Cloud hosting | Provider to be selected | Host application services |
| Charts and analytics | Recharts / Chart.js | Display security insights |

External providers will be finalized during implementation.

---

## 4. Hybrid AI Detection Architecture

SecureSphere uses a hybrid approach that combines rule-based detection and machine learning.

### 4.1 Rule-Based Detection

Rule-based detection identifies activities that match predefined security conditions.

Examples:

- Repeated failed login attempts.
- Access attempts outside permitted conditions.
- Unusual account activity.
- Suspicious permission changes.
- Unexpected access to sensitive resources.

Rules should be configurable where appropriate.

### 4.2 Machine Learning Detection

Machine learning helps identify unusual patterns that may not be covered by predefined rules.

**Technology:** Python and Scikit-learn.

The ML service may use suitable anomaly-detection techniques after evaluating the available dataset.

Responsibilities:

- Receive activity data.
- Validate and preprocess input features.
- Apply the trained model.
- Generate anomaly scores or predictions.
- Return results to the backend.

The exact algorithm and model will be selected after dataset evaluation.

### 4.3 Hybrid Detection Workflow

```text
Activity Event
      |
      v
Backend Validation
      |
      v
Feature Preparation
      |
      +----------------------+
      |                      |
      v                      v
Rule-Based Detection    ML Detection
      |                      |
      +-----------+----------+
                  |
                  v
          Detection Results
                  |
                  v
          Backend Risk Logic
                  |
                  v
          Security Alert
                  |
                  v
          Dashboard / Notification
```

### 4.4 Explainable Alerts

Each security alert should provide understandable information, such as:

- Alert title.
- Event description.
- Detection reason.
- Risk level.
- Related user or resource.
- Detection method.
- Recommended next action.
- Timestamp.
- Current status.

The platform should avoid presenting an ML prediction as confirmed malicious activity without sufficient evidence.

---

## 5. Authentication and Authorization Architecture

### 5.1 Authentication

Authentication verifies the identity of a user.

Planned technologies:

- JWT for API authentication.
- bcrypt for password hashing.
- TOTP-based MFA for an additional authentication factor.

### 5.2 Authorization

Authorization determines what an authenticated user is allowed to access.

SecureSphere uses Role-Based Access Control (RBAC).

### 5.3 User Roles

| Role | Responsibilities |
|---|---|
| Super Admin | Manages platform-level settings and organizations |
| Business Admin | Manages a business, its users, and security settings |
| Employee | Uses permitted platform features and views relevant information |
| Third-Party User | Receives limited, temporary access to approved resources |

### 5.4 Tenant Isolation

SecureSphere supports multiple businesses.

The backend must ensure that:

- A business admin can access only their own organization's data.
- Employees can access only permitted organizational information.
- Third-party users can access only explicitly approved resources.
- Super Admin access is controlled and audited.
- Organization identifiers are validated on protected operations.

Frontend restrictions alone are not sufficient. All authorization checks must be enforced by the backend.

---

## 6. Security Architecture

Security is an important part of SecureSphere.

The following controls are planned:

| Security Control | Purpose |
|---|---|
| Password Hashing | Protect stored passwords |
| JWT Authentication | Authenticate API requests |
| MFA | Add an extra authentication factor |
| RBAC | Restrict features according to user roles |
| Tenant Isolation | Separate business data |
| Input Validation | Reject invalid or unexpected input |
| Rate Limiting | Reduce excessive request attempts |
| HTTPS | Protect data during transmission |
| Audit Logging | Record important system actions |
| Environment Variables | Keep configuration and secrets outside source code |

Sensitive information must not be exposed in frontend code, logs, or public API responses.

---

## 7. Real-Time Monitoring Architecture

SecureSphere uses activity events to support security monitoring.

### Workflow

1. An activity event is generated or submitted.
2. The backend validates the event.
3. The event is stored where appropriate.
4. The detection service evaluates the event.
5. The backend processes the detection result.
6. A security alert may be generated.
7. Socket.IO sends an authorized notification.
8. The dashboard updates its information.

For the academic implementation, monitoring will use application-level events and controlled simulations. It will not claim unrestricted monitoring of every operating-system activity.

---

## 8. Proposed Project Folder Structure

The following structure is the proposed organization for the project.

```text
SecureSphere/
│
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── context/
│       ├── hooks/
│       ├── routes/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
│
├── server/
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       ├── services/
│       ├── sockets/
│       ├── validators/
│       ├── utils/
│       └── server.js
│
├── ai-service/
│   ├── app/
│   │   ├── api/
│   │   ├── preprocessing/
│   │   ├── models/
│   │   ├── services/
│   │   ├── schemas/
│   │   └── config/
│   ├── tests/
│   ├── requirements.txt
│   └── main.py
│
├── docs/
│   ├── architecture.md
│   ├── decisions.md
│   └── tasks/
│
├── tests/
│   ├── integration/
│   └── test-data/
│
├── .env.example
├── .gitignore
├── AGENTS.md
└── README.md
```

### 8.1 Folder Responsibilities

**client/**

Contains all frontend code, including pages, reusable components, layouts, API communication, and state management.

**server/**

Contains backend code, including API routes, controllers, middleware, database models, authentication, and business logic.

**ai-service/**

Contains Python-based AI functionality, including preprocessing, model management, and detection APIs.

**docs/**

Contains project documentation and architectural decisions.

**tests/**

Contains integration tests and shared test data.

**Root Configuration Files**

- `.env.example`: Documents required environment variables without real secrets.
- `.gitignore`: Prevents unnecessary or sensitive files from being committed.
- `AGENTS.md`: Defines development instructions for AI coding assistants.
- `README.md`: Introduces the project and explains setup and usage.

---

## 9. Frontend Page Organization

The frontend will organize pages according to their functionality.

Proposed page groups:

| Module | Main Pages |
|---|---|
| Authentication | Login, Registration, Forgot Password, MFA Verification |
| Dashboard | Main Dashboard, Security Overview |
| Monitoring | Activity Monitoring, Activity Details |
| Threat Detection | Security Alerts, Alert Details |
| Incident Management | Incident List, Incident Details |
| User Management | User List, User Details, Role Management |
| Organization | Business Profile, Organization Settings |
| Third-Party Access | Access Requests, Access Management |
| Analytics | Security Analytics, Security Readiness |
| Audit | Audit Logs |
| Settings | Profile Settings, Security Settings, Notification Settings |

The final page list may be adjusted during implementation according to the approved requirements.

---

## 10. Backend API Architecture

The backend APIs will use versioned REST endpoints.

Base path:

```text
/api/v1
```

Proposed API groups:

| API Group | Example Endpoint | Purpose |
|---|---|---|
| Authentication | `/api/v1/auth` | Login, registration, MFA |
| Users | `/api/v1/users` | User management |
| Businesses | `/api/v1/businesses` | Organization management |
| Dashboard | `/api/v1/dashboard` | Dashboard information |
| Activities | `/api/v1/activities` | Activity monitoring |
| Alerts | `/api/v1/alerts` | Security alert management |
| Incidents | `/api/v1/incidents` | Incident management |
| Analytics | `/api/v1/analytics` | Security reports |
| Audit Logs | `/api/v1/audit-logs` | Audit history |
| Third-Party Access | `/api/v1/third-party-access` | External access management |
| Simulations | `/api/v1/simulations` | Controlled security simulations |

All protected endpoints must apply authentication, authorization, validation, and tenant-isolation checks as required.

---

## 11. Architectural Decisions

This section records important technical decisions and their reasoning.

### ADR-01: MERN Stack with a Separate Python AI Service

**Decision:** Use React, Node.js, Express.js, and MongoDB for the main application, with Python for machine learning.

**Reason:**
- React supports reusable user interfaces.
- Node.js and Express support API development.
- MongoDB provides flexible document storage.
- Python provides useful machine-learning libraries.

**Alternatives:** Full Python backend, Java Spring Boot, or a single-language application.

**Trade-off:** A separate AI service introduces additional communication and deployment complexity.

### ADR-02: Separate Frontend and Backend

**Decision:** Keep frontend and backend in separate folders and applications.

**Reason:**
- Clear separation of responsibilities.
- Independent development.
- Easier testing and maintenance.

**Alternatives:** A single combined application.

**Trade-off:** Requires API communication and separate configuration.

### ADR-03: MongoDB with Mongoose

**Decision:** Use MongoDB as the primary database and Mongoose for data modeling.

**Reason:**
- Flexible document structure.
- Suitable for activity and alert records.
- Mongoose provides schema validation and model organization.

**Alternatives:** MySQL or PostgreSQL.

**Trade-off:** Relational data constraints and complex joins may require additional application-level design.

### ADR-04: JWT-Based Authentication

**Decision:** Use JWT for API authentication.

**Reason:**
- Supports stateless API authentication.
- Integrates with the React and Express architecture.
- Can be used with role-based authorization.

**Alternatives:** Server-side sessions.

**Trade-off:** Token expiry, refresh, storage, and revocation must be designed carefully.

### ADR-05: bcrypt and TOTP-Based MFA

**Decision:** Use bcrypt for password hashing and TOTP for multi-factor authentication.

**Reason:**
- Passwords should not be stored in plain text.
- MFA adds another layer of account protection.

**Alternatives:** Other password-hashing algorithms and other MFA methods.

**Trade-off:** MFA introduces additional setup and recovery requirements.

### ADR-06: Role-Based Access Control and Tenant Isolation

**Decision:** Implement RBAC with organization-level data isolation.

**Reason:**
- Different users need different permissions.
- Business data must remain separated.

**Alternatives:** Attribute-Based Access Control or a single shared permission model.

**Trade-off:** Permission rules and tenant filters must be consistently enforced throughout the backend.

### ADR-07: Hybrid Rule-Based and ML Detection

**Decision:** Combine predefined security rules with machine-learning-based anomaly detection.

**Reason:**
- Rules detect known conditions.
- ML can identify unusual patterns.
- Combining both approaches provides broader detection coverage.

**Alternatives:** Rule-based detection only or ML-only detection.

**Trade-off:** ML requires suitable data, testing, evaluation, and monitoring.

### ADR-08: Backend Owns Final Risk Assessment

**Decision:** The backend evaluates detection results and manages final security alerts.

**Reason:**
- Centralized business logic.
- Consistent alert handling.
- Better control over authorization and risk thresholds.

**Alternatives:** Allowing the AI service to directly manage application alerts.

**Trade-off:** The backend must coordinate multiple detection results.

### ADR-09: REST APIs and Socket.IO

**Decision:** Use REST APIs for standard operations and Socket.IO for real-time communication.

**Reason:**
- REST is suitable for normal application requests.
- Socket.IO supports live notifications and updates.

**Alternatives:** REST polling or other real-time protocols.

**Trade-off:** Real-time connections require authentication, authorization, and connection management.

### ADR-10: React Context for Initial State Management

**Decision:** Use React Context for shared frontend state initially.

**Reason:**
- Suitable for a student-level application.
- Reduces unnecessary dependencies.
- Supports shared authentication and user information.

**Alternatives:** Redux Toolkit or Zustand.

**Trade-off:** If the application grows significantly, a dedicated state-management solution may become useful.

### ADR-11: Nodemailer with SMTP

**Decision:** Use Nodemailer with an SMTP provider for email notifications.

**Reason:**
- Supports email integration with Node.js.
- Can be configured with different SMTP providers.

**Alternatives:** Third-party email APIs.

**Trade-off:** SMTP credentials and delivery configuration must be managed securely.

### ADR-12: Cloud Provider Selection Deferred

**Decision:** Keep the architecture cloud-ready but postpone the final provider selection.

**Reason:**
- The project deployment requirements may change.
- Provider selection should consider cost, academic requirements, and available services.

**Alternatives:** AWS, Microsoft Azure, or Google Cloud.

**Trade-off:** Deployment-specific configuration cannot be finalized until a provider is selected.

### ADR-13: Controlled Security Simulations

**Decision:** Use controlled simulations and sample activity data to demonstrate detection features.

**Reason:**
- Safe for academic testing.
- Repeatable demonstration scenarios.
- Does not require real attacks or unauthorized access.

**Alternatives:** Live monitoring of external systems.

**Trade-off:** Simulations demonstrate selected behaviours and do not prove protection against every real-world threat.

---

## 12. Error Handling and Reliability

The system should provide consistent error handling.

Planned practices:

- Validate incoming API requests.
- Return meaningful HTTP status codes.
- Use centralized backend error-handling middleware.
- Handle database connection failures.
- Handle AI service timeouts and unavailable responses.
- Avoid exposing internal stack traces to users.
- Log important application errors.
- Validate external service responses.
- Provide useful frontend error messages.

If the AI service is unavailable, the backend should handle the failure safely and avoid treating an unavailable result as a successful detection.

---

## 13. Logging and Monitoring

SecureSphere will maintain logs for important application activities.

Examples:

- Authentication events.
- Failed login attempts.
- User and role changes.
- Access-control changes.
- Security alert creation.
- Incident status changes.
- Third-party access requests.
- Important administrative actions.
- Application errors.

Logs should avoid storing passwords, authentication secrets, or unnecessary sensitive information.

---

## 14. Testing Architecture

Testing will be performed at different levels.

### 14.1 Frontend Testing

Check:

- Page rendering.
- Form validation.
- Navigation.
- Role-based page access.
- Dashboard data display.
- User interactions.

### 14.2 Backend Testing

Check:

- API responses.
- Authentication.
- Authorization.
- Input validation.
- Tenant isolation.
- Database operations.
- Error handling.

### 14.3 AI Service Testing

Check:

- Input validation.
- Data preprocessing.
- Model prediction.
- Rule-based detection.
- Detection result format.
- Invalid input handling.

### 14.4 Integration Testing

Check communication between:

- Frontend and backend.
- Backend and MongoDB.
- Backend and AI service.
- Backend and Socket.IO.
- Backend and email service.

### 14.5 Security Testing

Perform controlled tests for:

- Unauthorized access.
- Incorrect role permissions.
- Cross-tenant data access attempts.
- Invalid input.
- Authentication failures.
- Session and token handling.

All security testing must take place in the authorized academic development environment.

---

## 15. Constraints and Limitations

SecureSphere is an academic project. Its implementation has the following limitations:

1. It is not a replacement for a complete enterprise Security Information and Event Management (SIEM) platform.
2. AI predictions may produce false positives or false negatives.
3. Detection quality depends on available data and model evaluation.
4. The system will use application-level activity events and controlled simulations rather than claiming complete operating-system monitoring.
5. Ransomware early-warning demonstrations will use controlled file-activity patterns and will not provide operating-system-level ransomware prevention.
6. Production-grade immutable backups depend on suitable external infrastructure.
7. Cloud deployment, monitoring, and scaling capabilities depend on the selected provider and available resources.
8. Email delivery depends on the configured SMTP provider.
9. The platform will demonstrate selected cybersecurity controls but cannot guarantee complete business security.

---

## 16. Pending Technical Decisions

The following decisions must be finalized during development:

| Decision | Current Status |
|---|---|
| Cloud provider | Pending |
| SMTP provider | Pending |
| Exact ML algorithm | Pending dataset evaluation |
| ML training dataset | To be selected or prepared |
| JWT storage and refresh strategy | Pending security design |
| Encryption and key management | Pending |
| Final API request/response schemas | Pending implementation |
| Final database indexes | Pending data modeling |
| Risk thresholds | Pending testing |
| Data retention policy | Pending requirements |
| Production deployment configuration | Pending |

These decisions should be documented when finalized.

---

## 17. Guidelines for AI Coding Assistants

Any AI assistant contributing to SecureSphere must follow these instructions:

1. Read `README.md`, `architecture.md`, and `AGENTS.md` before making major changes.
2. Follow the approved technology stack.
3. Do not introduce unnecessary technologies or dependencies.
4. Keep frontend, backend, and AI service responsibilities separate.
5. Follow the existing folder structure.
6. Write modular, readable, and maintainable code.
7. Use reusable React components.
8. Keep API routes, controllers, models, and services organized.
9. Validate all incoming data.
10. Enforce authentication, RBAC, and tenant isolation on the backend.
11. Never hardcode secrets or credentials.
12. Use environment variables for sensitive configuration.
13. Do not claim that a feature is complete without implementing and testing it.
14. Do not use real attacks or unauthorized systems for demonstrations.
15. Do not claim production-grade cybersecurity protection for academic features.
16. Update documentation when important architectural decisions change.
17. Ask for clarification before making changes that conflict with approved project requirements.

---

## 18. Conclusion

SecureSphere uses a modular MERN architecture with a separate Python-based AI service.

React provides the frontend, Node.js and Express handle application logic, MongoDB stores application data, and Python supports hybrid security detection.

The architecture focuses on modularity, maintainability, role-based access, tenant isolation, explainable alerts, and safe academic demonstrations.

This design provides a foundation for implementing and testing SecureSphere while allowing future improvements in AI detection, integrations, deployment, and scalability.

**Document Status:** Proposed Architecture  
**Project:** SecureSphere – AI-Powered Business Cybersecurity Monitoring Platform  
**Project Level:** Academic  
**AI Approach:** Hybrid Rule-Based + Machine Learning  
**Deployment Target:** Cloud (Provider Pending)