---
grupo: "Backend"
tema: "Decisiones de arquitectura — Template de backend"
actualizado: 2026-12-22
---

# Backend Architecture & Development Standards

## 1. Project Vision

Build a reusable, production-oriented backend boilerplate for freelance projects.

The architecture must prioritize:

- Development speed and maintainability.
- Low operational and infrastructure complexity.
- Reusability across different client projects.
- Strong modular boundaries.
- Security by default.
- Pragmatic engineering over unnecessary abstractions.

**Architectural philosophy:** Modular Monolith with pragmatic DDD principles.

Avoid premature optimization, overengineering and unnecessary enterprise patterns.

---

## 2. Technology Stack

### Backend

- PHP 8.x (use the version defined by the project).
- Symfony LTS.
- Doctrine ORM.
- Symfony Security.
- Symfony Messenger.
- Symfony EventDispatcher.
- Symfony Validator.
- Symfony Serializer when required.

### Frontend

- Twig (Server-Side Rendering).
- Vue 3 through Symfony UX Vue.
- Vue Composition API (`<script setup>`).
- Native CSS using BEM methodology.
- Symfony AssetMapper for asset management.

**CSS policy:**

- Use standard CSS, without Tailwind CSS or utility-first frameworks.
- Follow BEM naming conventions: `Block__Element--Modifier`.
- Keep styles organized by component or functional block.
- Prefer reusable CSS classes and design tokens (CSS custom properties).
- Avoid excessive nesting and overly specific selectors.
- Use scoped styles when appropriate for Vue components.
- Maintain consistency in naming, spacing, typography and responsive behavior.

### Infrastructure

- Docker / Docker Compose.
- Relational database according to project requirements.
- Composer for dependency management.

### Observability

- Monolog for application logging.
- Sentry for error tracking (mandatory).
- Jaeger for distributed trace visualization (optional).
- OpenTelemetry for instrumentation when tracing is required.

**Important:** Respect the actual versions and dependencies defined in `composer.json`, `composer.lock` and the existing project configuration. Never upgrade or introduce dependencies without justification.

---

## 3. Architecture: Modular Monolith

The application must be structured around independent business modules within a single Symfony application.

Examples:

- Customer
- Billing
- Inventory
- Authentication
- Documents
- Notifications

Each module owns its business logic, entities, repositories and internal services.

### 3.1 Module structure

Recommended structure:

```text
src/
├── Shared/
│   ├── DTO/
│   ├── Service/
│   └── ...
│
├── Customer/
│   ├── Controller/
│   ├── DTO/
│   │   ├── Request/
│   │   └── Response/
│   ├── Entity/
│   ├── Event/
│   ├── EventSubscriber/
│   ├── Repository/
│   └── Service/
│       ├── CustomerManager.php
│       └── Public/
│           └── CustomerProvider.php
│
├── Billing/
├── Inventory/
└── Documents/
```

Adapt the structure to the complexity of each module. Do not create empty directories or unnecessary classes.

### 3.2 Module boundaries (NON-NEGOTIABLE)

1. Never import Doctrine entities directly from another business module.
2. Never access or manipulate another module's repositories or database tables directly.
3. Never bypass a module's public communication contract.
4. Internal implementation details must remain private to their module.
5. Avoid circular dependencies between modules.

### 3.3 Inter-module communication

Use the following mechanisms:

**A. Public Providers — Synchronous communication**

Use when a module requires another module to execute an operation or return information immediately.

- Located in `Service/Public/`.
- Use concrete service classes by default.
- Exchange data through DTOs.
- Never expose internal Doctrine entities.

**B. EventDispatcher — Synchronous events**

Use when a module announces something that has happened and other modules must react within the same process.

Examples:

- Customer registered.
- Consent signed.
- Invoice generated.

Symfony EventDispatcher is synchronous by default. Listener execution and database transaction boundaries must be designed explicitly.

**C. Symfony Messenger — Asynchronous processing**

Use for background operations and side effects that should not block the HTTP request.

Examples:

- Sending emails.
- Generating PDFs.
- Processing large files.
- External API integrations.

Configure asynchronous transports and appropriate failure/retry handling when required.

**Decision rule:**

- Immediate result or mandatory operation → Public Provider.
- Immediate in-process reaction → EventDispatcher.
- Background processing → Messenger.

### 3.4 Database isolation

A single relational database is shared across modules.

Allowed:

- SQL foreign keys between module tables.
- Scalar identifiers (`int`, `string`, UUID) for cross-module references.

Forbidden:

- Cross-module Doctrine ORM relationships (`ManyToOne`, `OneToMany`, etc.).
- Importing another module's entities to resolve relationships.

Database referential integrity and application-level module isolation must coexist.

---

## 4. Dependency Management and Architecture Validation

Use Deptrac to enforce module boundaries.

Installation:

```bash
composer require --dev qossmic/deptrac
```

Maintain `deptrac.yaml` at the project root.

Define:

- Shared.
- Individual business modules.
- Explicit allowed dependencies.
- Forbidden reverse dependencies.
- No circular dependencies.

Execute:

```bash
vendor/bin/deptrac analyze
```

Integrate architecture validation into CI/CD when available.

**Important:** Shared must not become a dumping ground for business logic or a way to bypass module boundaries.

---

## 5. Dependency Injection and Abstraction Strategy

Use concrete classes by default.

Do not create interfaces for every service, repository or manager.

Create interfaces only when justified by:

1. Genuine polymorphism or multiple implementations.
2. An external integration requiring interchangeable implementations.
3. A framework or library contract.
4. A specific testing or architectural requirement that cannot be handled cleanly otherwise.

Avoid unnecessary ports, adapters, abstract factories, generic repositories and interfaces without alternative implementations.

---

## 6. Backend Development Standards

### 6.1 Controllers

Controllers must remain thin and follow the Single Action Controller pattern.

**Mandatory conventions:**

- Use `__invoke()` for all single-action controllers.
- One controller class must represent one HTTP action.
- Avoid controllers with multiple public action methods.
- Use constructor dependency injection.
- Delegate all business logic to application services.
- Return appropriate HTTP responses.

Example:

```php
<?php

declare(strict_types=1);

namespace App\Customer\Controller;

use App\Customer\DTO\Request\CreateCustomerRequestDTO;
use App\Customer\Service\CustomerManager;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Attribute\Route;

final class CreateCustomerController
{
    public function __construct(
        private readonly CustomerManager $customerManager,
    ) {
    }

    #[Route('/customers', name: 'customer_create', methods: ['POST'])]
    public function __invoke(Request $request): JsonResponse
    {
        // Validate and transform input.
        // Delegate business operation to the manager.

        return new JsonResponse([], JsonResponse::HTTP_CREATED);
    }
}
```

**Naming convention:**

`CreateCustomerController`, `GetCustomerController`, `DeleteCustomerController`, etc.

Each controller must have a single responsibility and a single `__invoke()` entry point.

Do not create generic controllers handling multiple unrelated actions.

**Exception:** Multi-action controllers are discouraged. If a specific integration or framework requirement justifies one, document the reason.

### 6.2 Services

Use services to encapsulate business operations.

Recommended responsibilities:

- Business rules.
- Transaction orchestration.
- Coordination between repositories.
- Calls to other modules through public providers.

Avoid services with excessive responsibilities.

### 6.3 DTOs

Use DTOs as explicit data contracts.

Recommended locations:

- `DTO/Request/`
- `DTO/Response/`

Use DTOs for controller input/output, inter-module communication and external API contracts when appropriate.

Never expose Doctrine entities directly as public API contracts.

### 6.4 Doctrine

- Entities belong exclusively to their module.
- Repositories belong exclusively to their module.
- Avoid cross-module ORM relationships.
- Use migrations for schema changes.
- Avoid unnecessary database queries and N+1 problems.
- Keep persistence concerns separate from business rules.

---

## 7. Frontend Architecture

Use a hybrid SSR architecture.

### Twig

- Default rendering mechanism.
- Handles page structure and server-side rendering.
- Suitable for conventional forms and pages.

### Vue 3

- Use reactive components only where interaction justifies them.
- Use Symfony UX Vue.
- Use Composition API and `<script setup>`.
- Keep components focused and reusable.

Vue components must not turn the application into an independent SPA unnecessarily.

### CSS — BEM methodology

Use standard CSS with BEM naming conventions.

Naming structure:

```css
.block {
}
.block__element {
}
.block--modifier {
}
.block__element--modifier {
}
```

Rules:

- No Tailwind CSS.
- No utility-first CSS frameworks by default.
- Use semantic, descriptive class names.
- Organize styles by component or functional block.
- Use CSS custom properties for shared design tokens.
- Avoid deep selector nesting and excessive specificity.
- Maintain responsive design through standard CSS media queries.
- Reuse existing styles before introducing new ones.

### Recommended structure

```text
assets/
├── vue/
│   ├── components/
│   └── controllers/
│
├── styles/
│   ├── base/
│   ├── components/
│   ├── layout/
│   └── utilities/
│
└── app.js
```

Adapt the structure to the actual AssetMapper and Vue integration.

### AssetMapper

Prefer Symfony AssetMapper to avoid introducing a Node.js build pipeline unnecessarily.

Validate compatibility with the chosen Vue integration and actual project dependencies before introducing additional tooling.

---

## 8. Security Standards

Security is mandatory, not optional.

### Authentication

For standard web applications:

- Use Symfony Security.
- Use native Symfony session authentication.
- Use HttpOnly session cookies.
- Use the same authentication context for Twig pages and browser-based API requests belonging to the same application.
- Configure Twig and browser API routes to share the same stateful firewall and session context when they use session-based authentication.
- Do not implement separate authentication mechanisms for Twig pages and browser-based API requests.
- Do not store authentication tokens or session credentials in localStorage or sessionStorage.
- Do not introduce JWT authentication without an explicit architectural requirement.

### Twig and API Authentication

- Protect private Twig pages and API endpoints through Symfony Security.
- API endpoints must independently enforce authentication and authorization.
- Twig routes should return HTML responses and redirect unauthenticated users to the login page when appropriate.
- API routes must return JSON responses and appropriate HTTP status codes.
- Unauthenticated API requests must return HTTP 401 instead of redirecting to the login page.
- Authenticated users without sufficient permissions must receive HTTP 403.
- Frontend API consumers must handle session expiration appropriately.

### CSRF Protection

All state-changing requests authenticated through session cookies must include CSRF protection, regardless of the frontend technology used.

For AJAX and Vue requests, transmit the CSRF token using:

```http
X-CSRF-TOKEN: <token>
```

Validate the token on the Symfony backend using:

```php
$this->isCsrfTokenValid($tokenId, $submittedToken);
```

Apply appropriate CSRF protection to POST, PUT, PATCH and DELETE operations.

### General Rules

- Validate all external input.
- Never trust frontend validation alone.
- Enforce authorization on the backend for every protected resource and operation.
- Never expose secrets or credentials in source code.
- Use environment variables for sensitive configuration.
- Avoid leaking internal exceptions or sensitive data in HTTP responses.

### Cookie Management and Consent

Cookie usage must follow applicable data protection and privacy regulations, including GDPR and the applicable ePrivacy rules.

#### Essential cookies

- Use HttpOnly session cookies for native Symfony session authentication.
- Configure Secure in production environments using HTTPS.
- Configure an appropriate SameSite policy.
- Use the minimum session lifetime required by the application.
- Cookies strictly necessary to provide a service explicitly requested by the user, such as session authentication, are exempt from consent requirements under applicable cookie regulations.
- This exemption must not be extended to analytics, advertising, tracking or other non-essential purposes.
- Document their purpose and relevant information in the privacy or cookie policy where appropriate.

#### Non-essential cookies

- Analytics, advertising, tracking and other non-essential cookies must not be stored or activated before obtaining valid user consent.
- Users must be able to accept, reject or configure non-essential cookies.
- Rejecting non-essential cookies must be as accessible as accepting them.
- Users must be able to modify or withdraw their consent.
- Consent preferences must be respected across the application.
- Consent must be obtained before loading or activating any service that uses non-essential cookies.
- Consent must be specific, informed, freely given and unambiguous.

#### Consent Management Platform (CMP)

- Do not introduce a CMP by default when the application only uses essential cookies.
- When non-essential cookies are required, integrate a CMP to manage consent.
- Prefer open-source and self-hosted solutions when they satisfy the application's requirements.
- Klaro is the preferred open-source CMP option when a CMP is required, subject to project-specific requirements.
- The CMP must be independent of the Authentication module.
- Third-party scripts and services that use non-essential cookies must be blocked until the corresponding consent is granted.
- Keep the cookie inventory, CMP configuration and cookie policy consistent.

#### Architectural considerations

- Cookie consent management is a cross-cutting application concern, not part of the Authentication module.
- Do not introduce unnecessary backend persistence or infrastructure for consent preferences unless the application's requirements justify it.
- Evaluate legal, functional and technical requirements before selecting or introducing a CMP.

---

## 9. Observability and Error Handling

Implement observability proportionally to project complexity.

### 9.1 Mandatory: Sentry

Sentry is mandatory in every project.

Responsibilities:

- Capture unhandled exceptions.
- Track HTTP 500 errors.
- Report production errors.
- Provide stack traces and contextual information.
- Enable alerting for critical application failures.

Use the Symfony integration (`sentry/sentry-symfony`).

Configure environments appropriately:

- Development.
- Testing.
- Production.

Avoid sending sensitive information, credentials or personal data unnecessarily.

### 9.2 Monolog — Logging

Use Symfony Monolog for:

- Application logs.
- Warnings and errors.
- Operational events.
- Relevant business and technical diagnostics.

Logs must provide sufficient context to investigate failures without exposing sensitive data.

### 9.3 Optional: OpenTelemetry + Jaeger

Use distributed tracing only when justified by performance investigations or system complexity.

**OpenTelemetry:**

- Standard for observability instrumentation.
- Provides APIs, SDKs and instrumentation to generate telemetry data.
- Supports traces, metrics and logs.
- Allows exporting telemetry to compatible backends.

**Jaeger:**

- Distributed tracing backend and visualization interface.
- Useful for investigating slow requests, execution paths and performance bottlenecks.

Relationship:

```text
Symfony Application -> OpenTelemetry Instrumentation -> Telemetry Export -> Jaeger
```

Rules:

- Jaeger is optional, not part of the default infrastructure.
- Introduce OpenTelemetry instrumentation when tracing is required.
- Prefer Docker profiles to activate optional observability services.
- Do not deploy a tracing infrastructure without a concrete operational need.

### 9.4 Default observability strategy

For typical freelance projects:

1. Sentry: mandatory.
2. Monolog: application logging.
3. OpenTelemetry + Jaeger: optional, activated when tracing is justified.
4. Prometheus + Grafana: only when infrastructure metrics and dashboards justify their operational cost.
5. Loki / Elastic: only when centralized log aggregation is required.

Avoid deploying an unnecessarily complex observability stack for small applications.

---

## 10. Code Style and Quality

### PHP

- PSR-12.
- `declare(strict_types=1);`
- Typed properties.
- Constructor property promotion where appropriate.
- Explicit return types.
- Strong typing.
- Clear and descriptive naming.
- Small, focused methods.

### Vue

- Vue 3 Composition API.
- `<script setup>`.
- Single File Components.
- Clear separation of responsibilities.
- Reusable components where justified.

### CSS

- Standard CSS.
- BEM methodology.
- Consistent naming conventions.
- Reusable design tokens.
- Responsive layouts.

### General

- Follow existing project conventions.
- Prefer readable code over clever implementations.
- Avoid speculative generalization.
- Do not introduce unnecessary dependencies.

---

## 11. AI Agent Operating Rules

These rules apply to every development task.

### Before implementing

1. Inspect the existing project structure.
2. Read relevant configuration and dependencies.
3. Identify the affected business module.
4. Understand existing architectural conventions.
5. Check whether a suitable service, DTO or component already exists.
6. Identify potential cross-module dependencies.

Never assume a file, class, dependency or feature exists without checking.

### During implementation

1. Respect module boundaries.
2. Prefer existing project conventions.
3. Keep changes scoped to the requested task.
4. Avoid unrelated refactoring.
5. Do not introduce unnecessary abstractions.
6. Maintain strict typing and code quality.
7. Consider security, validation and error handling.
8. Update migrations when database schema changes.
9. Never silently change established architectural decisions.
10. Follow BEM for all CSS changes.
11. Never introduce Tailwind CSS.

### After implementation

1. Run relevant tests.
2. Validate PHP syntax.
3. Run static analysis and architecture checks when configured.
4. Check for broken dependencies or circular references.
5. Report any checks that could not be executed.

### Handling uncertainty

If a requirement is ambiguous:

- Do not invent business rules.
- Inspect existing implementations and documentation.
- Ask for clarification when ambiguity affects architecture, security or business behavior.
- Otherwise, choose the simplest consistent implementation and state the assumption.

---

## 12. Fundamental Architectural Principles

Prioritize these principles in every decision:

1. Modular Monolith over Microservices.
2. Pragmatism over architectural ceremony.
3. Clear module boundaries over unrestricted code reuse.
4. Concrete services over unnecessary interfaces.
5. DTOs over exposing internal entities.
6. Providers for mandatory synchronous dependencies.
7. EventDispatcher for synchronous reactions.
8. Messenger for asynchronous tasks.
9. Database integrity without cross-module ORM coupling.
10. Twig SSR with Vue islands instead of unnecessary SPAs.
11. Standard CSS with BEM instead of utility-first frameworks.
12. Native Symfony solutions before introducing additional infrastructure.
13. Sentry mandatory for error tracking.
14. OpenTelemetry and Jaeger optional for distributed tracing.
15. Production reliability without overengineering.

**Final decision criterion:**

Choose the simplest maintainable solution that satisfies the functional requirements, preserves architectural boundaries and minimizes long-term maintenance costs.
