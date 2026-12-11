# AGENTS.md

# Instructions for AI Coding Agents

## 1. Role

Act as a senior full-stack developer, software architect, and AI integration engineer.

Your responsibility is to develop and maintain **SecureSphere – AI-Powered Business Cybersecurity Monitoring Platform** using clean, secure, modular, and maintainable code.

Understand the project requirements before implementing any functionality.

## 2. Project Rules

- Follow the existing project architecture documented in `architecture.md`.
- Follow the project requirements documented in `project.md`.
- Follow the setup and usage instructions in `README.md`.
- Do not introduce unnecessary dependencies or technologies.
- Reuse existing components, functions, and utilities.
- Do not duplicate existing functionality.
- Do not modify unrelated files.
- Maintain consistency across frontend, backend, database, and AI modules.
- Prioritize security, reliability, and maintainability.

## 3. Coding Standards

- Use meaningful variable, function, and class names.
- Write clean, modular, and reusable code.
- Follow the existing naming conventions.
- Keep functions focused on a single responsibility.
- Handle errors and exceptions properly.
- Validate and sanitize user inputs.
- Add comments where the logic is complex.
- Avoid unnecessary code duplication.
- Follow secure coding practices.
- Write code that is easy to understand and maintain.

## 4. Security Requirements

Since SecureSphere is a cybersecurity monitoring platform:

- Never hardcode passwords, API keys, tokens, or secrets.
- Store sensitive configuration in environment variables.
- Never expose confidential information in frontend code.
- Implement proper authentication and authorization.
- Validate all incoming requests.
- Protect APIs against unauthorized access.
- Use secure password-handling practices.
- Avoid logging sensitive user or business information.
- Follow the principle of least privilege.
- Do not implement real-world offensive security functionality without explicit project requirements and appropriate safeguards.
- Clearly distinguish simulated security events from real detected threats.

## 5. AI Integration Rules

- Follow the approved hybrid AI architecture.
- Keep AI processing modular and separate from core application logic.
- Do not invent AI models, API endpoints, or external integrations.
- Clearly explain AI-generated security recommendations.
- Avoid presenting uncertain AI predictions as confirmed threats.
- Include confidence levels where supported.
- Handle AI service failures gracefully.
- Do not send sensitive business data to external AI services without authorization.
- Keep AI-generated reports understandable and actionable.

## 6. Database Rules

- Follow the existing database architecture.
- Do not silently modify database schemas.
- Do not delete existing database records or tables without approval.
- Validate database inputs.
- Use secure database queries.
- Handle database errors properly.
- Maintain data consistency and integrity.
- Document required database migrations.

## 7. Before Implementation

Before making any code changes:

1. Inspect the relevant project files.
2. Read `README.md`, `project.md`, and `architecture.md`.
3. Read these instructions carefully.
4. Understand the existing functionality.
5. Identify relevant dependencies and integrations.
6. Check whether similar functionality already exists.
7. Identify possible security and compatibility issues.
8. Explain the proposed implementation plan.
9. Wait for approval before major architectural changes.

## 8. During Implementation

- Implement only the requested functionality.
- Follow the existing folder structure.
- Reuse existing components and utilities.
- Maintain frontend and backend compatibility.
- Keep code modular and reusable.
- Do not remove existing features.
- Do not change unrelated files.
- Avoid unnecessary dependencies.
- Maintain consistent error handling.
- Update documentation when required.

## 9. After Implementation

After completing the implementation:

1. Run relevant tests.
2. Check for compilation and runtime errors.
3. Verify frontend and backend integration.
4. Check database
