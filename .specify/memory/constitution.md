# Todo Full-Stack Web Application Constitution

<!--
Sync Impact Report:
- Version: Initial → 1.0.0
- Type: Initial constitution creation
- Modified Principles: N/A (new document)
- Added Sections: All sections (initial creation)
- Removed Sections: None
- Templates Status:
  ✅ plan-template.md - Constitution Check section ready for gates
  ✅ spec-template.md - Requirements alignment verified
  ✅ tasks-template.md - Task categorization supports principles
- Follow-up TODOs: None
-->

## Core Principles

### I. Security-First Design

All authentication and authorization logic MUST enforce user isolation at every layer. JWT tokens MUST be verified on every protected endpoint using the shared BETTER_AUTH_SECRET. The authenticated user identity MUST match the `{user_id}` path parameter in all API routes. Backend queries MUST filter by authenticated user ID. No user may access another user's data under any condition.

**Rationale**: Multi-user applications require strict data isolation to prevent unauthorized access and maintain user trust. Security violations are non-negotiable and must be prevented by design, not by review.

### II. Correctness and Reliability

API endpoints MUST return consistent JSON responses with appropriate HTTP status codes (401 Unauthorized, 403 Forbidden, 404 Not Found, 422 Validation Error). All create and update operations MUST validate input. Error messages MUST be predictable and informative. Backend MUST be stateless with respect to authentication (JWT-based only).

**Rationale**: Predictable API behavior enables reliable frontend integration and reduces debugging time. Consistent error handling improves developer experience and system maintainability.

### III. Clean Architecture

Frontend, backend, and database layers MUST maintain clear separation of concerns. Next.js frontend handles UI and client-side logic. FastAPI backend handles business logic and data access. Neon PostgreSQL provides persistent storage. No layer may bypass or duplicate responsibilities of another layer.

**Rationale**: Separation of concerns enables independent testing, parallel development, and easier maintenance. Each layer can evolve without breaking others.

### IV. Maintainability

Code MUST be modular with reusable components. Backend MUST use routers, models, schemas, services, and dependencies structure. Frontend MUST use component composition and proper state management. Configuration MUST use environment variables (no hardcoded secrets). Code MUST be readable with clear naming conventions.

**Rationale**: Maintainable code reduces technical debt and enables team scalability. Clear structure allows new developers to contribute quickly.

### V. Modern Full-Stack Standards

REST API MUST follow defined routes and HTTP method semantics (GET for retrieval, POST for creation, PUT for full update, PATCH for partial update, DELETE for removal). Frontend MUST be responsive (mobile, tablet, desktop). Database schema MUST support multi-user separation with foreign keys and constraints. All async operations MUST show loading states and handle errors gracefully.

**Rationale**: Following industry standards ensures predictable behavior, easier integration with tools, and better developer experience for the team.

### VI. Test-Driven Development (When Requested)

When tests are explicitly requested in requirements, they MUST be written first and MUST fail before implementation begins. Tests MUST cover critical business logic, API endpoints, authentication flows, and database queries. Unit tests for services, integration tests for API endpoints, and contract tests for API contracts are required when testing is in scope.

**Rationale**: TDD ensures code meets requirements and prevents regressions. However, tests are optional unless explicitly requested to allow rapid prototyping when appropriate.

## Technology Stack Requirements

**Mandatory Technologies**:
- Frontend: Next.js 16+ with App Router (not Pages Router)
- Backend: Python FastAPI with async/await
- ORM: SQLModel for database operations
- Database: Neon Serverless PostgreSQL with connection pooling
- Authentication: Better Auth (Next.js) with JWT token verification (FastAPI)

**Technology Constraints**:
- Use TypeScript for Next.js frontend (type safety required)
- Use Pydantic models for FastAPI request/response validation
- Use Server Components by default; Client Components only when needed (interactivity, hooks)
- Use environment variables for all configuration (NEXT_PUBLIC_ prefix for client-side)
- Implement CORS properly for frontend-backend communication

**Prohibited Practices**:
- No plain text password storage (hashing required)
- No hardcoded secrets or API keys in code
- No SQL string concatenation (use parameterized queries only)
- No bypassing authentication on protected endpoints
- No exposing other users' data in API responses

## Functional Requirements

**Core Features (Basic Level)**:
The application MUST implement these 5 features as a full-stack web application:

1. **Add Todo**: Create new todo with title, description (optional), due_date (optional), auto-assigned to authenticated user
2. **View Todos**: List all todos for authenticated user with filtering (status, due_date) and sorting (created_at, due_date, priority)
3. **Update Todo**: Edit user's own todos (title, description, status, due_date, priority) with ownership validation
4. **Delete Todo**: Remove user's own todos with ownership validation
5. **Mark Complete/Incomplete**: Toggle todo status with completed_at timestamp management

**Authentication Requirements**:
- User signup with email, password, name (optional)
- User signin with email and password
- JWT session management with refresh capability
- All todo endpoints require authentication
- Logout with proper token invalidation

**API Endpoint Requirements**:
- Authentication: POST /api/auth/signup, POST /api/auth/signin, POST /api/auth/logout, GET /api/auth/me
- Todos: GET /api/{user_id}/tasks, POST /api/{user_id}/tasks, GET /api/{user_id}/tasks/{id}, PUT /api/{user_id}/tasks/{id}, DELETE /api/{user_id}/tasks/{id}, PATCH /api/{user_id}/tasks/{id}/complete

**Database Schema Requirements**:
- users table: id (UUID), email (unique), password_hash, name, created_at, updated_at
- todos table: id (UUID), user_id (FK), title, description, status (enum), priority (enum), due_date, completed_at, created_at, updated_at, deleted_at (optional)

**UI/UX Requirements**:
- Responsive design (mobile, tablet, desktop)
- Loading states for async operations
- Error messages for validation failures
- Success notifications for actions
- Confirmation dialogs for destructive actions
- Accessible UI (ARIA labels, keyboard navigation)

## Quality and Security Standards

**Security Requirements (NON-NEGOTIABLE)**:
- Password hashing with bcrypt or argon2
- JWT token validation on all protected endpoints
- Input validation and sanitization on all inputs
- SQL injection prevention (parameterized queries only)
- XSS prevention (escape user input)
- CSRF protection
- Rate limiting on authentication endpoints
- Secure environment variable management

**Error Handling Standards**:
- 401 Unauthorized: Missing or invalid JWT token
- 403 Forbidden: User mismatch or ownership violation
- 404 Not Found: Nonexistent resource under user scope
- 422 Validation Error: Invalid request payload
- 500 Internal Server Error: Unexpected server errors (with logging)

**Performance Standards**:
- Database connection pooling for serverless environment
- Proper indexes on frequently queried columns (user_id, email, status, due_date)
- Avoid N+1 query problems (use JOINs efficiently)
- Optimize frontend bundle size
- Use Next.js Image optimization for images

**Data Integrity Standards**:
- Foreign keys and constraints for referential integrity
- Timestamps (created_at, updated_at) on all tables
- Soft deletes where appropriate (deleted_at column)
- Database transactions for multi-table operations
- Validation at both frontend and backend layers

## Development Workflow

**Spec-Driven Development Mandate**:
All development MUST follow the Agentic Dev Stack workflow:
1. Write specification using `/sp.specify`
2. Generate implementation plan using `/sp.plan`
3. Break into tasks using `/sp.tasks`
4. Implement via Claude Code using `/sp.implement`
5. NO manual coding allowed - all development through agents

**Agent Usage Requirements**:
- Use `secure-auth-agent` for all authentication and authorization work
- Use `nextjs-ui-builder` for all frontend UI development
- Use `neon-db-expert` for all database schema and query work
- Use `backend-engineer` for all FastAPI endpoint and business logic work
- Coordinate agents sequentially: Database → Backend → Auth → Frontend

**Code Review Standards**:
- All changes must reference specific user stories or requirements
- Security-sensitive code (auth, data access) requires extra scrutiny
- Database migrations must be reversible
- API changes must maintain backward compatibility or be versioned
- Frontend changes must be tested on mobile and desktop

**Documentation Requirements**:
- API endpoints documented with OpenAPI/Swagger (auto-generated by FastAPI)
- README with setup instructions and environment variables
- Database schema documented in migrations
- Component usage documented in code comments where non-obvious

## Governance

**Constitution Authority**:
This constitution supersedes all other development practices and guidelines. When conflicts arise between this document and other sources, this constitution takes precedence.

**Amendment Process**:
1. Proposed amendments must be documented with rationale
2. Impact analysis required for all dependent templates and code
3. Version must be incremented according to semantic versioning:
   - MAJOR: Backward incompatible principle removals or redefinitions
   - MINOR: New principles or materially expanded guidance
   - PATCH: Clarifications, wording fixes, non-semantic refinements
4. All amendments must update LAST_AMENDED_DATE

**Compliance Verification**:
- All pull requests must verify compliance with security principles
- Code reviews must check for principle violations
- Complexity that violates principles must be explicitly justified in plan.md
- Constitution Check section in plan-template.md must be completed before implementation

**Enforcement**:
- Principle violations in security, correctness, or architecture are blocking issues
- Maintainability and standards violations should be addressed but may not block if justified
- All justifications for principle violations must be documented in Complexity Tracking section

**Version**: 1.0.0 | **Ratified**: 2026-01-22 | **Last Amended**: 2026-01-22
