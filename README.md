# FrontDesk AI

**An AI-powered business communication and operations platform for home-service companies.**

FrontDesk AI is designed to help home-service businesses manage customer interactions, capture leads, schedule appointments, and automate routine front-office operations through AI-powered voice, SMS, and website chat.

The platform acts as an intelligent front-office employee that helps businesses respond to customer inquiries, qualify opportunities, coordinate bookings, and hand conversations over to human staff when necessary.

> **Vision:** Help service businesses capture every customer opportunity without requiring someone to be available around the clock.

---

## Project Status

**Status:** Architecture & Foundation Phase

FrontDesk AI is currently in its architecture and initial development phase. The system design, service boundaries, database ownership, technology choices, and implementation roadmap have been defined.

Features and integrations are planned; they should not be considered production-ready until implemented and tested.

---

## The Problem

Home-service businesses frequently lose potential customers because of:

- Missed calls during busy working hours.
- Unanswered inquiries after business hours.
- Delayed responses to website and SMS inquiries.
- Manual lead qualification and customer follow-ups.
- Scheduling conflicts and inefficient appointment management.
- Customer information scattered across different systems.

These operational gaps can result in lost leads, missed appointments, and unnecessary administrative work.

## The Solution

FrontDesk AI provides an AI-powered communication layer that connects customer conversations with business operations.

It is designed to:

- Answer inbound customer calls.
- Handle approved outbound customer calls.
- Communicate through SMS and website chat.
- Understand customer requirements and qualify leads.
- Check service availability and business operating hours.
- Schedule appointments through Google Calendar.
- Synchronize relevant customer and job information with Jobber.
- Escalate complex conversations to human staff.
- Maintain conversation history and operational records.

FrontDesk AI is designed to integrate with existing business software rather than replace established field-service management platforms.

---

## Core Features

| Feature | Description |
|---|---|
| AI Voice Receptionist | Handles inbound calls and approved outbound interactions. |
| Website Chat | Answers customer questions and captures inquiries. |
| SMS Communication | Supports customer follow-ups and two-way messaging. |
| Lead Management | Captures, qualifies, and tracks potential customers. |
| Appointment Scheduling | Checks availability and manages bookings. |
| Human Handoff | Escalates conversations when AI assistance is insufficient. |
| Customer History | Maintains customer and conversation context. |
| Business Knowledge | Uses business-specific services, hours, policies, and service areas. |
| Integrations | Connects with Google Calendar and Jobber. |
| Usage & Billing | Tracks platform usage and subscription information. |

---

## System Architecture

FrontDesk AI follows a **microservices architecture** with independently owned services and databases.

The architecture separates customer-facing communication, business operations, AI execution, and external integrations into distinct responsibilities.

### High-Level Architecture

```mermaid
flowchart TB
    Customer[Customers]
    Dashboard[Next.js Dashboard]
    Website[Business Website]
    Phone[Phone Calls / SMS]

    Nginx[Nginx Reverse Proxy]
    Gateway[NestJS API Gateway]

    Customer --> Dashboard
    Customer --> Website
    Customer --> Phone

    Dashboard --> Nginx
    Website --> Nginx
    Phone --> Nginx

    Nginx --> Gateway

    Gateway --> Auth[Auth Service]
    Gateway --> Tenant[Tenant Service]
    Gateway --> CRM[CRM Service]
    Gateway --> Booking[Booking Service]
    Gateway --> Communication[Communication Service]
    Gateway --> Integration[Integration Service]
    Gateway --> Billing[Billing Service]

    Communication <--> AI[Python AI Runtime]

    AI --> Tenant
    AI --> CRM
    AI --> Booking
    AI --> Communication

    Booking --> Integration

    Services[Domain Services] -.-> RabbitMQ[(RabbitMQ)]
    RabbitMQ -.-> Services

    Auth --> AuthDB[(Auth DB)]
    Tenant --> TenantDB[(Tenant DB)]
    CRM --> CRMDB[(CRM DB)]
    Booking --> BookingDB[(Booking DB)]
    Communication --> CommunicationDB[(Communication DB)]
    Integration --> IntegrationDB[(Integration DB)]
    AI --> AIDB[(AI DB)]
    Billing --> BillingDB[(Billing DB)]

    Services -.-> Redis[(Redis)]
```

### Architectural Principles

- Independent service ownership.
- Database per service.
- API-based synchronous communication.
- Event-driven asynchronous communication.
- Tenant-aware authorization and data isolation.
- Idempotent operations for critical workflows.
- Resilient external integrations.
- AI tools with explicit permissions and validation.
- Observability across service boundaries.

---

## Microservices

| Service | Responsibility | Technology |
|---|---|---|
| API Gateway | External entry point, routing, authentication checks, and rate limiting. | NestJS |
| Auth Service | Authentication, JWT, sessions, and identity management. | NestJS |
| Tenant Service | Business profiles, memberships, roles, and configurations. | NestJS |
| CRM Service | Customers, leads, activities, and follow-up tasks. | NestJS |
| Booking Service | Availability, appointments, reservations, and booking workflows. | NestJS |
| Communication Service | Calls, SMS, conversations, and human handoff. | NestJS |
| Integration Service | External provider connections, synchronization, and webhooks. | NestJS |
| AI Runtime | LLM orchestration, agent sessions, and controlled tool execution. | Python / FastAPI |
| Billing Service | Plans, subscriptions, usage tracking, and billing events. | NestJS |

The frontend is a separate Next.js application.

---

## Technology Stack

### Frontend
- Next.js
- React
- TypeScript

### Backend
- NestJS
- Node.js
- TypeScript
- Python
- FastAPI

### Data & Messaging
- PostgreSQL
- pgvector
- Redis
- RabbitMQ

### AI & Communication
- Large Language Models (LLMs)
- AI tool calling
- Twilio (voice and SMS)
- Streaming voice interactions

### Integrations
- Google Calendar
- Jobber

### Infrastructure & DevOps
- Docker
- Nginx
- AWS ECS Fargate
- Amazon RDS
- Amazon ElastiCache
- Amazon S3
- Terraform
- OpenTelemetry
- Prometheus / Grafana

---

## Database Architecture

FrontDesk AI follows a database-per-service ownership model.

Each domain service owns its data, migrations, database credentials, and persistence logic.

| Database | Owner | Main Data |
|---|---|---|
| auth_db | Auth Service | Users, sessions, credentials, refresh tokens |
| tenant_db | Tenant Service | Tenants, memberships, business profiles, roles |
| crm_db | CRM Service | Customers, leads, activities, follow-ups |
| booking_db | Booking Service | Appointments, reservations, booking history |
| communication_db | Communication Service | Calls, messages, conversations, recordings metadata |
| integration_db | Integration Service | OAuth connections, provider mappings, sync jobs |
| ai_db | AI Runtime | Agents, prompts, sessions, tool executions, knowledge |
| billing_db | Billing Service | Subscriptions, plans, invoices, usage records |

**Data ownership rules:**

- Services must not directly access another service's database.
- Cross-service relationships use stable identifiers.
- Services communicate through APIs and events.
- Cross-service transactions use reliable workflow patterns rather than distributed database transactions.
- Tenant isolation is enforced at the application and database levels.

---

## Communication Architecture

FrontDesk AI uses two communication patterns.

### Synchronous Communication

REST APIs are the default for service-to-service communication.

Examples:

- API Gateway → Auth Service
- AI Runtime → CRM Service
- AI Runtime → Booking Service
- Booking Service → Integration Service

### Asynchronous Communication

RabbitMQ handles background workflows and domain events.

Example events:

- `tenant.created.v1`
- `lead.created.v1`
- `lead.qualified.v1`
- `call.completed.v1`
- `message.received.v1`
- `booking.confirmed.v1`
- `booking.cancelled.v1`
- `jobber.sync_requested.v1`
- `usage.recorded.v1`

The architecture uses transactional outbox patterns, idempotent consumers, retries, and dead-letter queues for reliable event processing.

---

## AI Execution Model

The AI Runtime does not have unrestricted access to business databases.

Instead, it interacts with approved business capabilities through controlled tools.

Examples:

| Tool | Owning Service |
|---|---|
| `get_business_information` | Tenant |
| `search_business_services` | Tenant |
| `check_service_area` | Tenant |
| `get_customer_history` | CRM |
| `create_lead` | CRM |
| `update_lead` | CRM |
| `check_availability` | Booking |
| `create_booking` | Booking |
| `reschedule_booking` | Booking |
| `cancel_booking` | Booking |
| `send_customer_message` | Communication |
| `transfer_to_human` | Communication |

Each tool execution is validated for tenant context, authorization, business rules, input validity, and idempotency where applicable.

This keeps AI decision-making separate from business-critical execution.

---

## Important Booking Reliability Rule

A booking must not be reported as confirmed until the booking workflow receives confirmation from the configured calendar provider.

The intended workflow is:

1. Customer requests an appointment.
2. AI collects the required information.
3. Booking Service checks availability.
4. Customer confirms the proposed slot.
5. Booking Service creates a temporary reservation.
6. Integration Service creates the external calendar event.
7. Booking Service confirms the appointment after successful provider confirmation.
8. Relevant events trigger customer notifications and downstream synchronization.

The workflow is designed to handle provider failures, duplicate requests, and synchronization problems through idempotency, retries, reconciliation, and explicit booking states.

---

## Security & Multi-Tenancy

Security is a foundational requirement.

Planned security controls include:

- JWT-based authentication.
- Asymmetric token signing.
- Refresh token rotation.
- Role-based access control.
- Tenant-aware authorization.
- Database-level tenant isolation safeguards.
- Encrypted external integration credentials.
- Webhook signature verification.
- Rate limiting and request validation.
- Audit logging.
- Secure service-to-service communication.
- Recording retention and deletion policies.

Outbound calling and messaging must respect customer consent, applicable regulations, permitted calling hours, and suppression requirements.

---

## Repository Structure

```text
frontdesk-ai/
│
├── apps/
│   ├── frontend/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── tenant-service/
│   ├── crm-service/
│   ├── booking-service/
│   ├── communication-service/
│   ├── integration-service/
│   ├── billing-service/
│   └── ai-service/
│
├── contracts/
│   ├── openapi/
│   ├── events/
│   └── protobuf/
│
├── packages/
│   ├── shared-types/
│   ├── api-clients/
│   ├── observability/
│   ├── security/
│   └── config/
│
├── database/
│   ├── auth/
│   ├── tenant/
│   ├── crm/
│   ├── booking/
│   ├── communication/
│   ├── integration/
│   ├── ai/
│   └── billing/
│
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   ├── terraform/
│   ├── aws/
│   └── monitoring/
│
├── docs/
│   ├── architecture/
│   ├── services/
│   ├── database/
│   ├── api/
│   ├── events/
│   └── security/
│
├── docker-compose.yml
├── package.json
└── README.md
```

---

## Development Roadmap

### Phase 0 — Architecture Foundation
- [x] Define product direction and scope.
- [x] Establish microservices architecture.
- [x] Define service responsibilities.
- [x] Define database ownership.
- [x] Select core technologies.
- [ ] Document Architecture Decision Records (ADRs).

### Phase 1 — Infrastructure Foundation
- [ ] Initialize monorepo and workspace.
- [ ] Configure Docker Compose.
- [ ] Configure Nginx.
- [ ] Implement API Gateway.
- [ ] Configure PostgreSQL databases.
- [ ] Configure Redis and RabbitMQ.
- [ ] Establish service-to-service authentication.
- [ ] Implement health checks and observability foundations.

### Phase 2 — Identity & Tenant Management
- [ ] User registration and login.
- [ ] JWT authentication and refresh rotation.
- [ ] Tenant creation and onboarding.
- [ ] Membership and role management.
- [ ] Tenant isolation tests.

### Phase 3 — CRM
- [ ] Customer management.
- [ ] Lead capture and qualification.
- [ ] Customer activity history.
- [ ] Follow-up task management.
- [ ] Domain event publishing.

### Phase 4 — Booking
- [ ] Availability management.
- [ ] Appointment creation and cancellation.
- [ ] Google Calendar integration.
- [ ] Reservation concurrency protection.
- [ ] Booking saga and reconciliation.

### Phase 5 — Communication
- [ ] Twilio integration.
- [ ] Inbound voice calls.
- [ ] SMS communication.
- [ ] Conversation history.
- [ ] Human handoff.
- [ ] Recording metadata and retention.

### Phase 6 — AI Runtime
- [ ] FastAPI AI service.
- [ ] LLM provider abstraction.
- [ ] Streaming voice support.
- [ ] Controlled tool execution.
- [ ] Business knowledge retrieval.
- [ ] AI evaluation and safety guardrails.

### Phase 7 — Integrations & Billing
- [ ] Jobber integration.
- [ ] Usage metering.
- [ ] Subscription management.
- [ ] Billing workflows.
- [ ] Integration monitoring and retries.

### Phase 8 — Production Readiness
- [ ] AWS infrastructure.
- [ ] Terraform deployment.
- [ ] CI/CD pipelines.
- [ ] Monitoring and alerting.
- [ ] Security testing.
- [ ] Load and failure testing.
- [ ] Backup and recovery validation.

---

## Engineering Principles

The project is being developed around the following principles:

1. **Separation of Concerns:** Each service has a clearly defined responsibility.
2. **Independent Ownership:** Services own their data and business operations.
3. **Reliability First:** Critical operations must handle failures and duplicate requests safely.
4. **Security by Design:** Tenant isolation and authorization are enforced at every relevant boundary.
5. **AI with Guardrails:** AI can request actions, but domain services validate and execute them.
6. **Integration First:** Work with existing business platforms instead of unnecessarily replacing them.
7. **Observability:** Logs, metrics, and traces should make distributed workflows understandable.
8. **Incremental Delivery:** Build and validate working capabilities before expanding the system.

---

## Long-Term Vision

FrontDesk AI aims to evolve beyond an AI receptionist into an intelligent operations layer for service businesses.

The long-term direction includes:

- AI-powered customer support.
- Automated lead management.
- Appointment and workflow coordination.
- Customer retention and follow-up automation.
- Business performance insights.
- Marketing assistance.
- Deeper field-service management integrations.
- Multi-location business support.

The goal is to help service businesses spend less time managing repetitive administrative work and more time delivering quality services.

---

## License

License: To be determined.

---

**FrontDesk AI — Every customer conversation is an opportunity.**
