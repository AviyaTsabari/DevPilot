# DevPilot — Development Plan

## 1. Project Overview

**DevPilot** is an AI-powered software development assistant designed to help developers throughout the software engineering process.

The system will allow users to:

- Create and manage software projects.
- Define development tasks.
- Analyze project structure and source code.
- Generate implementation plans.
- Suggest code changes.
- Review and approve proposed changes.
- Execute tests in an isolated sandbox.
- Analyze execution results.

The system consists of a full-stack application, a custom Python Agent Engine, Claude API integration, MCP-based tools, and isolated code execution infrastructure.

### Main Technology Stack

| Area                         | Technology                   |
| ---------------------------- | ---------------------------- |
| Backend                      | Python, FastAPI              |
| Frontend                     | Angular, TypeScript          |
| Database                     | PostgreSQL                   |
| ORM                          | SQLAlchemy                   |
| Database Migrations          | Alembic                      |
| AI Integration               | Claude API                   |
| Agent Engine                 | Custom Python implementation |
| Tool Integration             | MCP                          |
| Cache / Queue Infrastructure | Redis                        |
| Containers                   | Docker, Docker Compose       |
| Backend Testing              | Pytest                       |
| Frontend Testing             | Angular Testing              |
| CI/CD                        | GitHub Actions               |
| Version Control              | Git                          |

---

## 2. Development Principles

All development must follow these principles:

1. Separation of Concerns.
2. Single Responsibility Principle.
3. Dependency Injection.
4. Modular Architecture.
5. Testability.
6. Security by Design.
7. Explicit User Approval for sensitive operations.
8. Clear separation between the application and the Agent Engine.

### Development Workflow

Every feature should follow this workflow:

**Understand → Design → Implement → Test → Review → Document**

AI-generated code must be understood and reviewed before being accepted.

The developer remains responsible for architectural decisions and the final implementation.

---

## 3. Development Roadmap

The project is divided into four major phases.

# Phase 1 — Foundation

**Estimated duration: Weeks 1–3**

### Objective

Establish a stable backend foundation with database integration, clean architecture, dependency injection, and automated tests.

### Tasks

#### 1.1 Project Setup

- [ ] Create the Git repository.
- [ ] Establish the initial project structure.
- [ ] Configure the Python development environment.
- [ ] Configure dependency management.
- [ ] Create environment configuration files.
- [ ] Add `.gitignore`.
- [ ] Create the initial README.

#### 1.2 Backend Architecture

- [ ] Create the FastAPI application.
- [ ] Establish the application entry point.
- [ ] Separate API, core, models, schemas, and services.
- [ ] Implement configuration management.
- [ ] Implement Dependency Injection.
- [ ] Configure centralized error handling.
- [ ] Add request validation.

#### 1.3 Database

- [ ] Configure PostgreSQL.
- [ ] Configure SQLAlchemy.
- [ ] Configure Alembic.
- [ ] Create the initial database connection.
- [ ] Define the initial database models.
- [ ] Create and run the first migration.

#### 1.4 Initial Data Models

Prepare the initial database design for:

- Users
- Projects
- Tasks
- Conversations
- Messages
- Agent Runs
- Agent Actions
- Tool Definitions
- Project Files
- Architecture Decisions
- Approvals

The exact relationships and fields should be defined during database design.

#### 1.5 Testing

- [ ] Configure Pytest.
- [ ] Create the test directory structure.
- [ ] Add backend unit tests.
- [ ] Add database integration tests.
- [ ] Test dependency injection.
- [ ] Test API error handling.

### Phase 1 Deliverable

A working backend foundation with:

- FastAPI application.
- PostgreSQL integration.
- SQLAlchemy models.
- Alembic migrations.
- Dependency Injection.
- Initial automated tests.

---

# Phase 2 — Fullstack Infrastructure

**Estimated duration: Weeks 4–6**

### Objective

Build the full-stack application infrastructure and connect the Angular frontend to the backend.

### Tasks

#### 2.1 Frontend Setup

- [ ] Create the Angular application.
- [ ] Configure TypeScript.
- [ ] Establish the frontend folder structure.
- [ ] Configure environment settings.
- [ ] Create the application layout.
- [ ] Configure frontend routing.
- [ ] Create shared services and components.

#### 2.2 Authentication

- [ ] Implement user registration.
- [ ] Implement login.
- [ ] Implement authentication mechanisms.
- [ ] Implement token refresh.
- [ ] Implement logout.
- [ ] Add authorization checks.
- [ ] Connect frontend authentication to backend APIs.

#### 2.3 Projects Management

- [ ] Implement project creation.
- [ ] Implement project listing.
- [ ] Implement project details.
- [ ] Implement project updates.
- [ ] Implement project deletion.
- [ ] Connect frontend project management to the REST API.

#### 2.4 Tasks Management

- [ ] Implement task creation.
- [ ] Implement task listing.
- [ ] Implement task details.
- [ ] Implement task updates.
- [ ] Connect tasks to projects.

#### 2.5 REST API

Implement the initial API structure.

**Authentication**

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`

**Projects**

- `GET /api/projects`
- `POST /api/projects`
- `GET /api/projects/{project_id}`
- `PATCH /api/projects/{project_id}`
- `DELETE /api/projects/{project_id}`

**Tasks**

- `GET /api/projects/{project_id}/tasks`
- `POST /api/projects/{project_id}/tasks`
- `GET /api/tasks/{task_id}`
- `PATCH /api/tasks/{task_id}`

The final API must include validation, authentication, authorization, and error handling.

#### 2.6 Infrastructure

- [ ] Create Dockerfiles.
- [ ] Configure Docker Compose.
- [ ] Add Redis.
- [ ] Configure environment variables.
- [ ] Establish local development infrastructure.
- [ ] Configure GitHub Actions.
- [ ] Add automated test execution to CI.

### Phase 2 Deliverable

A working full-stack application with:

- Angular frontend.
- FastAPI backend.
- Authentication.
- Projects and tasks management.
- PostgreSQL.
- Redis.
- Docker-based development environment.
- Initial CI pipeline.

---

# Phase 3 — AI Agent & MCP

**Estimated duration: Weeks 7–9**

### Objective

Build the custom Python Agent Engine and integrate it with Claude and MCP tools.

### Tasks

#### 3.1 Claude API Integration

- [ ] Configure secure API credentials.
- [ ] Implement Claude API client.
- [ ] Implement request and response handling.
- [ ] Handle API errors.
- [ ] Handle timeouts and failures.
- [ ] Keep API credentials outside source control.

#### 3.2 Agent Engine Architecture

Implement the following components:

**Orchestrator**

- Coordinates the Agent execution process.
- Manages the overall workflow.

**Planner**

- Analyzes incoming development tasks.
- Breaks tasks into smaller steps.
- Creates an execution plan.

**Tool Manager**

- Registers available tools.
- Validates tool requests.
- Executes authorized tools.

**Context Manager**

- Maintains relevant project and task context.

**Memory Manager**

- Manages the Agent's relevant execution history and memory.

**Execution Controller**

- Controls the execution lifecycle.
- Manages action states and execution flow.

**Result Analyzer**

- Analyzes tool results.
- Evaluates execution outcomes.
- Identifies failures and possible next steps.

#### 3.3 Developer Tools

Implement the initial tool set:

- [ ] `list_files` — List project files.
- [ ] `read_file` — Read a project file.
- [ ] `search_code` — Search source code.
- [ ] `create_file` — Create a file.
- [ ] `edit_file` — Edit a file.
- [ ] `run_tests` — Execute tests.
- [ ] `git_status` — Retrieve Git status.
- [ ] `git_diff` — Retrieve Git differences.
- [ ] `run_python` — Execute Python code in an isolated environment.

Every tool must have clearly defined inputs, outputs, permissions, and error handling.

#### 3.4 MCP Integration

- [ ] Implement an MCP Server.
- [ ] Implement an MCP Client.
- [ ] Connect the Agent Engine to MCP.
- [ ] Expose the initial project tools.
- [ ] Validate tool requests.
- [ ] Restrict tools according to permissions.

Start with one MCP Server.

The architecture should allow future separation into dedicated servers:

**Project MCP Server**

- Retrieve project information.
- Display directory structure.
- Search files.
- Read defined project information.

**Git MCP Server**

- Retrieve Git status.
- Retrieve Git diff.
- Read commit history.

**Testing MCP Server**

- Execute Pytest.
- Display test results.
- Analyze failures.

#### 3.5 Claude Code Development Configuration

Configure Claude Code as the primary development assistant.

Prepare:

- [ ] `CLAUDE.md`
- [ ] Architecture Analysis Skill.
- [ ] Relevant development Skills.
- [ ] Hooks.
- [ ] Plugins, where required.
- [ ] Slash Commands.

Keep Claude Code, which is used to develop DevPilot, separate from the DevPilot Agent, which is a component of the application itself.

#### 3.6 Agent API

Implement the initial Agent endpoints:

- `POST /api/agent/runs`
- `GET /api/agent/runs/{run_id}`
- `POST /api/agent/runs/{run_id}/approve`
- `POST /api/agent/runs/{run_id}/cancel`
- `GET /api/agent/runs/{run_id}/actions`

#### 3.7 Agent Testing

- [ ] Test task analysis.
- [ ] Test plan generation.
- [ ] Test tool registration.
- [ ] Test tool execution.
- [ ] Test MCP communication.
- [ ] Test execution errors.
- [ ] Test permission restrictions.

### Phase 3 Deliverable

A working Agent capable of:

- Receiving development tasks.
- Analyzing project information.
- Generating an execution plan.
- Calling developer tools.
- Communicating through MCP.
- Returning structured results.

---

# Phase 4 — Execution & Production

**Estimated duration: Weeks 10–12**

### Objective

Complete the Agent workflow, implement isolated execution, strengthen security, and prepare the DevPilot MVP.

### Tasks

#### 4.1 Sandbox Infrastructure

- [ ] Create the sandbox Dockerfile.
- [ ] Implement the execution runner.
- [ ] Implement output capture.
- [ ] Configure temporary execution environments.
- [ ] Restrict CPU usage.
- [ ] Restrict memory usage.
- [ ] Restrict execution time.
- [ ] Restrict network access.
- [ ] Restrict filesystem access.
- [ ] Separate execution environments from application secrets.
- [ ] Run processes without Root privileges.

Docker containers alone must not be considered a complete security boundary for hostile code.

The isolation model, permissions, and network policies must be treated as dedicated security requirements.

#### 4.2 Agent Workflow

- [ ] Receive a development task.
- [ ] Analyze the task.
- [ ] Inspect relevant project files.
- [ ] Generate an execution plan.
- [ ] Present the plan to the user.
- [ ] Propose code changes.
- [ ] Request user approval.
- [ ] Execute approved changes.
- [ ] Run tests in the sandbox.
- [ ] Analyze test results.
- [ ] Present the final results.

#### 4.3 Approval Mechanism

- [ ] Define approval states.
- [ ] Store approval records.
- [ ] Require approval before sensitive operations.
- [ ] Allow users to approve or reject proposed changes.
- [ ] Record Agent actions and their outcomes.

#### 4.4 Conversations

- [ ] Implement conversation creation.
- [ ] Implement message creation.
- [ ] Store conversation history.
- [ ] Connect conversations to projects.
- [ ] Connect conversations to Agent runs.

#### 4.5 Frontend Agent Interface

- [ ] Create the Agent chat interface.
- [ ] Display execution plans.
- [ ] Display relevant files and code snippets.
- [ ] Display proposed code changes.
- [ ] Add approval and rejection controls.
- [ ] Display test results.
- [ ] Display Agent action history.

#### 4.6 Security

- [ ] Review authentication and authorization.
- [ ] Review tool permissions.
- [ ] Validate all external inputs.
- [ ] Protect API credentials.
- [ ] Review sandbox isolation.
- [ ] Review filesystem restrictions.
- [ ] Review network restrictions.
- [ ] Ensure sensitive operations require approval.

#### 4.7 Testing

- [ ] Complete backend unit tests.
- [ ] Complete integration tests.
- [ ] Add frontend tests.
- [ ] Add end-to-end tests.
- [ ] Add security tests.
- [ ] Test the complete Agent workflow.
- [ ] Test sandbox execution.
- [ ] Test failure scenarios.

#### 4.8 Documentation and Deployment

- [ ] Complete README.
- [ ] Document system architecture.
- [ ] Create architecture diagrams.
- [ ] Create database ERD.
- [ ] Document API endpoints.
- [ ] Document MCP integrations.
- [ ] Document Skills and Hooks.
- [ ] Document sandbox architecture.
- [ ] Prepare deployment configuration.
- [ ] Prepare project demonstration.

### Phase 4 Deliverable

A functional and documented DevPilot MVP.

---

## 4. MVP Acceptance Criteria

The first version must demonstrate the core idea without implementing the entire long-term vision.

The following features are mandatory:

- [ ] User registration and login.
- [ ] Project creation.
- [ ] Development task creation.
- [ ] Claude API communication.
- [ ] Agent task analysis.
- [ ] Ability to read project files.
- [ ] Ability to execute at least two tools.
- [ ] Work plan generation.
- [ ] Code change proposals.
- [ ] User approval before changes are executed.
- [ ] Test execution in an isolated sandbox.
- [ ] Results displayed in the frontend.

**MVP Completion Rule:** The project is not considered MVP-complete until all mandatory acceptance criteria have been implemented and tested.

---

## 5. Definition of Done

A task is considered complete only when:

1. The implementation meets the task requirements.
2. The code follows the project's architecture and conventions.
3. Relevant tests have been written.
4. All relevant tests pass.
5. Error handling has been implemented.
6. Security implications have been reviewed.
7. Relevant documentation has been updated.
8. The changes have been reviewed.
9. The implementation does not introduce known regressions.

---

## 6. Git Workflow

Use Git throughout development.

Recommended workflow:

1. Create a feature branch.
2. Implement one focused feature.
3. Write or update tests.
4. Run relevant tests.
5. Review the changes.
6. Commit with a meaningful message.
7. Merge only after successful review and validation.

Keep changes small and focused.

---

## 7. Project Deliverables

At the end of the project, prepare:

- [ ] Organized GitHub repository.
- [ ] Professional README.
- [ ] System Architecture Diagram.
- [ ] Database ERD.
- [ ] API Documentation.
- [ ] Project demonstration.
- [ ] MCP Server examples.
- [ ] Custom Skills and Hooks.
- [ ] Dockerized Sandbox.
- [ ] Automated tests.
- [ ] CI/CD pipeline.
- [ ] Architecture Decision Records.

---

## 8. Immediate Next Steps

Before starting implementation:

1. Review the existing repository.
2. Compare the current structure with the proposed architecture.
3. Identify what has already been implemented.
4. Identify missing infrastructure.
5. Confirm the development environment.
6. Start Phase 1 with the backend foundation.

Do not assume that a component is missing before checking the repository.

Do not implement all phases at once.

Work incrementally, test each component, and document important architectural decisions.

---

## 9. Final Development Principle

DevPilot must be built as an engineering project, not by blindly copying AI-generated code.

The development process must consistently follow:

**Understand → Design → Implement → Test → Review → Document**

The AI assistant is a development partner. The developer remains responsible for understanding the system, controlling the architecture, reviewing changes, and approving implementation decisions.
