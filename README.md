# MarketPulse

### Build. Analyze. Prioritize. Convert.

**MarketPulse** is a planned B2B sales and marketing intelligence platform built around account-based marketing (ABM) concepts. It is designed to help businesses organize potential customer companies, manage contacts and sales leads, understand website engagement, calculate buying intent, and coordinate campaigns and follow-ups.

The project is inspired by the category of capabilities offered by platforms such as Demandbase. It is an educational implementation of selected B2B account-based sales and marketing workflows, not a reproduction of a complete commercial product.

> **Project status:** Planning and architecture documentation. The repository currently contains the project documentation and roadmap; the application modules are planned work and should not be assumed to be implemented or runnable yet.

---

## The problem

Sales and marketing teams can waste effort when they approach many companies without knowing which accounts are showing genuine interest. MarketPulse aims to provide a shared view of account information and engagement so teams can prioritize relevant opportunities.

The intended workflow is:

1. Organize potential customer companies and their contacts.
2. Create and assign sales leads.
3. Record activity from a demonstration ERP marketing website.
4. Calculate a buying-intent score for each company.
5. Prioritize high-intent accounts.
6. Build campaigns for selected target audiences.
7. Manage follow-up tasks and notifications.
8. Monitor performance through analytics dashboards.

## Planned capabilities

| Module | Planned functionality |
|---|---|
| Authentication and users | Registration, login, JWT authentication, password hashing, profiles and role-based access |
| Company accounts | Company profiles, search, filters, sorting and pagination |
| Contacts and leads | Company contacts, lead assignment, pipeline stages, notes and follow-ups |
| Website activity | Demonstration ERP site and visitor event tracking |
| Buying intent | Backend scoring, score classification, activity timeline and score breakdown |
| Campaigns | Audience criteria, selected accounts and campaign performance |
| Analytics | Database-backed KPIs and charts |
| Tasks and notifications | Assigned follow-ups, persisted notifications and real-time updates |

### User roles

- **Admin:** user and role management, application-wide visibility and system oversight.
- **Sales Manager:** team assignments, lead conversion and sales performance.
- **Sales Representative:** assigned accounts and leads, notes, interactions and follow-up tasks.
- **Marketing Manager:** campaign creation, audience selection and marketing analytics.

All permissions are intended to be enforced by the backend, not only by frontend navigation.

## Buying-intent model

The initial scoring rules are deterministic and explainable:

| Website activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

The score is calculated by the backend, capped at 100, and classified as:

- **Low Intent:** 0–39
- **Medium Intent:** 40–69
- **High Intent:** 70–100

Duplicate event processing must be prevented so replaying the same event does not inflate a company's score. The educational project may associate tracked visitors with simulated company identities; commercial-grade anonymous company identification and IP-based enrichment are outside the initial scope.

## Technology stack

| Layer | Planned technology |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Styling | Tailwind CSS or Bootstrap |
| Routing and API | React Router, Axios or Fetch API |
| Charts | Recharts or Chart.js |
| Backend | Node.js, Express.js, REST APIs |
| Authentication | JWT and bcrypt |
| Database | MongoDB with Mongoose |
| Real-time updates | Socket.IO |
| Development and testing | Git, GitHub and Postman |

The primary application architecture will remain MERN. Additional libraries may be introduced where they support the requirements.

## Architecture overview

The planned system consists of two user-facing web surfaces and one modular backend:

- **MarketPulse Workspace:** authenticated React application used by Admin, Sales and Marketing users.
- **Demo ERP Website:** fictional public-facing site that sends page-view, download and enquiry events to the backend.
- **Express API:** authenticates and authorizes users, exposes REST endpoints and coordinates business services.
- **MongoDB:** stores users, companies, contacts, leads, activities, campaigns, tasks and notifications.
- **Socket.IO:** delivers real-time notification updates to authorized users.

The first release is planned as a modular monolith rather than a microservices system.

## Documentation

The documentation in this repository describes the target design and delivery sequence:

- [System Architecture](docs/architecture.md) — components, module boundaries, data model, API surface, scoring, security and request flows.
- [Implementation Plan](docs/implementation-plan.md) — phased milestones, deliverables, exit criteria, testing and acceptance checklist.
- [High-Level Diagrams](docs/high-level-diagram.md) — Mermaid system architecture, entity relationships and activity-to-intent sequence.

## Planned application pages

Login, Register, Dashboard, Companies, Company Details, Contacts, Leads, Campaigns, Campaign Details, Tasks, Notifications, User Management and Profile.

## Development roadmap

1. Repository and application foundation.
2. Requirements analysis, UI planning and database design.
3. React shell and reusable UI components.
4. Authentication and role-based authorization.
5. Company, contact and lead management.
6. Demonstration website, activity tracking and intent scoring.
7. Marketing campaign management.
8. Analytics dashboard.
9. Task management, notifications and Socket.IO.
10. Integration testing, security hardening and deployment.

Optional future AI extensions include company activity summaries, a sales assistant, natural-language company search, advanced intent scoring and an AI campaign generator. These are not prerequisites for the core application.

## Running the project

**There is no runnable application setup published yet.** The frontend, backend, dependency manifests and environment configuration need to be implemented before installation or start commands can be provided accurately.

Once the project foundation is committed, this section should be updated with verified prerequisites, setup commands, environment variables, database instructions and development scripts. Do not add real credentials or API keys to the repository.

## Project scope and expectations

The intended result is a working educational B2B sales intelligence application. Evaluation should focus on functional workflows, database relationships, backend business logic, access control, API quality, testing and the ability to explain technical decisions—not only visual presentation.

The project is expected to include, as implementation progresses:

- Frontend and backend source code.
- MongoDB schema design and relationships.
- API documentation and a Postman collection.
- A safe \`.env.example\`.
- Installation and deployment instructions.
- Screenshots and a project walkthrough.

## Contributing

Focused contributions and suggestions are welcome.

1. Open an issue describing the feature, bug or design question.
2. Explain the expected behavior and affected module.
3. Submit a focused pull request with clear implementation and test notes.

Never commit passwords, database credentials, JWT secrets or other sensitive configuration.

---

<p align="center">
  <strong>Build. Analyze. Prioritize. Convert.</strong><br />
  <sub>MarketPulse · Turning account engagement into actionable direction.</sub>
</p>
