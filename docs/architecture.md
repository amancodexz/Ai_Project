# MarketPulse — System Architecture

> **Document status:** Proposed architecture  
> **Project type:** B2B SaaS application / educational implementation  
> **Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)  
> **Product direction:** Account-based sales and marketing intelligence

MarketPulse is designed to help a business identify potential customer companies, understand their engagement, calculate buying intent, and coordinate sales and marketing work. This document describes the target design; it does not claim that these modules have already been implemented.

## 1. Architecture goals

The system should:

- Provide one workspace for companies, contacts, leads, campaigns, tasks, and sales activity.
- Support Admin, Sales Manager, Sales Representative, and Marketing Manager roles.
- Capture engagement events from a demonstration ERP website.
- Calculate and persist a buying-intent score on the backend.
- Provide database-backed analytics and role-aware dashboards.
- Keep business logic separate from Express route definitions.
- Be understandable and deliverable incrementally as an educational MERN project.

## 2. Architecture style

Use a **modular monolith** for the first release. The React client communicates with a Node.js/Express REST API. The API is divided into business modules, but the modules run in one backend application and share one MongoDB database. Socket.IO is attached to the backend HTTP server for real-time notifications.

This approach avoids the operational complexity of microservices while keeping module boundaries clear enough to change later.

The demonstration ERP website is a separate frontend surface. It sends tracking events to the same backend through a public, narrowly scoped activity-ingestion endpoint.

See [high-level-diagram.md](./high-level-diagram.md) for the system and data-flow diagrams.

## 3. System components

| Component | Responsibility | Main technology |
|---|---|---|
| MarketPulse web application | Authenticated workspace, dashboards, management screens, forms and charts | React, React Router, Tailwind CSS or Bootstrap |
| Demonstration ERP website | Fictional ERP marketing site with home, product, pricing, about and contact pages, plus brochure download | React or a lightweight web frontend |
| REST API | Authentication, validation, authorization and business endpoints | Node.js, Express.js |
| Domain/service layer | Lead workflows, intent calculation, campaign targeting, analytics and notifications | JavaScript modules |
| Data-access layer | Schemas, references, indexes and database operations | MongoDB, Mongoose |
| Real-time channel | Push notification events to connected users | Socket.IO |
| Development and verification | API checks, source control and manual/automated tests | Postman, Git, GitHub |

### 3.1 Frontend responsibilities

The MarketPulse application should use reusable layout, form, table, modal, chart and feedback components. React Router controls navigation. Protected route guards improve the user experience, but they are not a security boundary: the backend must independently validate each protected request.

Organize screens by business feature, for example:

- Dashboard
- Companies and company details
- Contacts
- Leads
- Campaigns and campaign details
- Tasks
- Notifications
- User management
- Profile

Use Axios or Fetch through a shared API client. Handle loading, empty, success and error states consistently. Search, filtering, sorting and pagination should be driven by API parameters for large collections.

### 3.2 Backend responsibilities

Keep the Express layer thin:

1. A route maps an HTTP method and path to middleware and a controller.
2. Middleware authenticates the request, checks role/ownership rules and validates input.
3. A controller translates HTTP input into a service call and formats the response.
4. A service implements the business operation.
5. Mongoose models and repositories read or write MongoDB.
6. Central error middleware maps known failures to consistent HTTP responses.

Do not place scoring rules, campaign selection logic or multi-step workflows directly inside route files.

Suggested backend structure:

\`\`\`text
backend/
  src/
    config/
    models/
    routes/
    controllers/
    middleware/
    services/
    validators/
    utils/
    sockets/
    app.js
    server.js
  tests/
  .env.example
  package.json
\`\`\`

Suggested frontend structure:

\`\`\`text
frontend/
  src/
    app/
    components/
    features/
      auth/
      dashboard/
      companies/
      contacts/
      leads/
      campaigns/
      tasks/
      notifications/
      users/
    services/
    hooks/
    utils/
    styles/
  package.json
\`\`\`

The demonstration website may live in a separate \`demo-website/\` application or a separately deployed frontend. Keep its tracking client small and send only the event data required by the platform.

## 4. Main business modules

### 4.1 Authentication and user management

Responsibilities:

- Register, log in and log out users.
- Hash passwords with bcrypt; never store plaintext passwords.
- Issue and validate JWT-based authentication.
- Support profile updates and password changes.
- Protect frontend routes and backend endpoints.
- Enforce role-based authorization on the server.

The backend is authoritative for identity, role and resource access. A role check alone is not enough where records are assigned to a particular representative; the service must also enforce record ownership or team scope.

### 4.2 Company and account management

A Company is a potential business customer. Store company name, website, industry, location, employee count, annual revenue, company size, account status, intent score and timestamps.

Provide create, read, update, archive/delete, search, filter, sort and server-side pagination operations. Common filters include industry, location, size and status. Sorting should include intent score and revenue.

### 4.3 Contact and lead management

A Company can have multiple Contacts. Each contact stores a name, email, phone, designation and reference to its Company.

A Lead represents a sales opportunity and may reference a Company, a Contact and an assigned sales representative. Support notes, follow-up scheduling, assignment and status changes.

Lead stages:

\`New → Contacted → Qualified → Proposal → Negotiation → Converted\`

A lead may also move to \`Lost\`. Validate status values on the backend and record relevant changes so reporting can be explained.

### 4.4 Website activity tracking

The demonstration ERP website should include Home, Product, Pricing, About and Contact pages and a brochure download. Its tracking client posts relevant events to the activity-ingestion endpoint.

Track at least:

- Homepage visit
- Product page visit
- Pricing page visit
- Brochure download
- Contact form submission
- Repeated website visit

An Activity should record its event type, page, timestamp, session identifier, optional event metadata, and a Company ID or visitor ID. For this educational implementation, a demonstration form or simulated company identity can associate a visitor with a company. Commercial-grade anonymous identification and IP-based company enrichment are out of scope.

When a contact enquiry is submitted, record the activity and optionally create a Lead.

### 4.5 Buying-intent scoring

Implement scoring in a backend service and trigger recalculation when a valid activity is recorded.

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

Calculate the total from qualifying, non-duplicate activities and cap the stored score at 100:

\`intentScore = min(100, sum(activityPoints))\`

Classify the result as:

| Score | Classification |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

Store the current score on the Company for efficient listing and sorting. Company details should also expose a score breakdown so the result is explainable. The score is derived data: the activity records remain the underlying evidence.

**Duplicate protection:** Give each ingested event a stable event identifier (or equivalent idempotency key) and enforce uniqueness at the persistence boundary. Repeated delivery of the same event must not award points twice. The product specification defines the repeated-visit activity as +10; the exact qualification rule for a return visit should be made explicit in the tracking implementation.

### 4.6 Marketing campaigns

Marketing Managers create campaigns with a name, description, target criteria, start/end dates, status and creator. Target criteria can include industry, location, minimum intent score and company size.

Use a CampaignAccount association collection to record which companies are selected for a campaign. Campaign analytics should report targeted companies, targeted contacts, enquiries, converted leads and conversion rate.

Email delivery and advertising integrations are not required for the educational release. Engagement may be simulated or recorded through the demonstration website.

### 4.7 Analytics dashboard

Fetch metrics from backend endpoints and MongoDB aggregation pipelines, not hardcoded frontend constants.

Required overview metrics:

- Total companies and contacts
- Total leads and converted leads
- High-intent accounts
- Active campaigns
- Conversion rate
- Revenue pipeline from open opportunities

Required charts:

- Leads by status
- Companies by industry
- Monthly lead generation
- Campaign performance
- High-intent companies
- Sales representative performance

Apply the caller's role and data scope to analytics queries; users must not receive records they are not allowed to see.

### 4.8 Tasks and notifications

Tasks may be assigned to users and associated with a Company or Lead. Store a description, due date, status and relevant references. Support Pending, In Progress, Completed and Overdue views.

Generate notifications for high-intent companies, new lead assignments, approaching task due dates, lead status changes and campaign targets reached. Persist notification records in MongoDB and use Socket.IO to deliver live updates to connected users. The database remains the source of truth; a socket message is only the delivery mechanism.

## 5. Data model

Use Mongoose schemas with validation, timestamps, references and indexes. Avoid duplicating full records across collections.

| Collection | Purpose | Key relationships |
|---|---|---|
| Users | Application users, credentials and roles | Assigned to Leads and Tasks; creator of Campaigns |
| Companies | Target customer accounts and current intent score | Parent of Contacts; referenced by Leads, Activities, Tasks and CampaignAccounts |
| Contacts | People at a company | References one Company; may be referenced by Leads |
| Leads | Sales opportunities, status and assignment | References Company, optional Contact and assigned User |
| Activities | Website engagement events | References Company or visitor identity; used by intent scoring |
| Campaigns | Campaign definition and target criteria | References creator User |
| CampaignAccounts | Company membership in a campaign | References Campaign and Company |
| Tasks | Follow-up work | References assigned User and optional Company/Lead |
| Notifications | Persisted user notifications | References recipient User and optional related record |

Recommended indexes should be chosen around real query patterns. Examples include unique user email, company name/search fields, Company references on Contacts and Leads, assigned user and status on Leads, event identifier on Activities, campaign/company pair on CampaignAccounts, due date/status on Tasks, and recipient/read state on Notifications. Confirm index definitions against the final schema and query patterns before deployment.

## 6. API boundaries

Use versionable REST-style endpoints under \`/api\`. The following routes form the initial contract; add detail, update and delete endpoints as each module is implemented.

| Area | Method and endpoint | Purpose |
|---|---|---|
| Auth | POST \`/api/auth/register\` | Register user |
| Auth | POST \`/api/auth/login\` | Authenticate user |
| Users | GET \`/api/users\` | List users (authorized roles) |
| Companies | GET/POST \`/api/companies\` | List and create companies |
| Companies | GET/PUT/DELETE \`/api/companies/:id\` | Read, update and remove/archive a company |
| Contacts | GET/POST \`/api/contacts\` | List and create contacts |
| Leads | GET/POST \`/api/leads\` | List and create leads |
| Leads | PUT \`/api/leads/:id\` | Update lead |
| Activities | GET/POST \`/api/activities\` | Read activity and record events |
| Campaigns | GET/POST \`/api/campaigns\` | List and create campaigns |
| Tasks | GET/POST \`/api/tasks\` | List and create tasks |
| Notifications | GET \`/api/notifications\` | Read notifications |
| Analytics | GET \`/api/analytics/dashboard\` | Dashboard aggregates |

Add supporting endpoints for company activity timelines, campaign details/target selection, task updates, notification read state, profile management and password changes as implementation requires. Public activity ingestion must be limited to the fields and operations needed by the demonstration site.

Use appropriate HTTP status codes and a consistent JSON error shape. Validate request bodies, query parameters and MongoDB ObjectIds. Do not expose password hashes, secrets or internal error traces.

## 7. Role and access-control model

| Capability | Admin | Sales Manager | Sales Representative | Marketing Manager |
|---|---|---|---|---|
| Manage users and roles | Full | Team-level as defined by policy | No | No |
| View companies | All | Team/business scope | Assigned scope | Targeting scope |
| Assign leads | Full | Team | No | No |
| Update assigned lead and notes | Full | Team | Assigned leads | No |
| Manage campaigns | Full | View relevant | View relevant | Create/manage |
| View analytics | Application-wide | Sales scope | Personal scope | Marketing scope |
| Manage tasks | Full | Team | Assigned tasks | Relevant tasks |

This is a starting permission matrix. Implement explicit server-side policies for every route and record operation. Where the initial project brief does not define an exact permission, document and test the chosen policy rather than relying on hidden frontend assumptions.

## 8. Core request flows

### 8.1 Authenticated workspace request

1. User signs in and receives an authentication token.
2. The frontend attaches the token to protected API requests.
3. Authentication middleware validates the token and identifies the user.
4. Authorization middleware and service-level ownership checks enforce permissions.
5. The service executes the operation through Mongoose.
6. The API returns a sanitized response; errors pass through centralized middleware.

### 8.2 Visitor event to intent score

1. A visitor opens a tracked page or performs a tracked action on the demonstration ERP website.
2. The tracking client sends an event with event type, page, session and company/visitor association.
3. The API validates and de-duplicates the event.
4. The Activity is persisted.
5. The intent-scoring service calculates the company's updated score and classification.
6. The Company is updated; a high-intent notification is created when the relevant condition is met.
7. Connected users may receive the notification over Socket.IO; dashboards read the persisted data from the API.

### 8.3 Lead follow-up

1. A lead is created and associated with a Company and optionally a Contact.
2. An authorized manager or administrator assigns it to a sales representative.
3. The representative updates status, adds notes and schedules a Task.
4. Status and assignment changes can create persisted Notifications.
5. Dashboard aggregation queries reflect the updated lead and task records.

## 9. Real-time notifications

Use Socket.IO for authenticated user connections. Rooms should be scoped to the authenticated user (and, where needed, an authorized team). Never trust a client-supplied user ID to select a notification room. Create the notification in MongoDB before or as part of the delivery workflow, then emit a small event such as a notification-created signal. On reconnect, the client should fetch persisted notifications through the REST API.

## 10. Security, reliability and performance

- Hash passwords using bcrypt and keep secrets in environment variables.
- Validate JWTs and enforce role and record-level authorization on the backend.
- Validate and sanitize user input; validate ObjectIds and handle missing records.
- Never return password hashes or sensitive configuration values.
- Use centralized error handling and appropriate HTTP status codes.
- Use server-side pagination, query indexes and MongoDB aggregation for reporting.
- Debounce frontend search where appropriate and avoid unnecessary API requests or React re-renders.
- Prevent duplicate activity ingestion and make scoring updates safe against repeated event delivery.
- Test invalid credentials, unauthorized access, role boundaries and failed API responses.
- Restrict Socket.IO delivery to authenticated and authorized users.

## 11. Configuration and environment

Keep environment-specific values out of source control. Provide a \`.env.example\` with variable names and safe placeholders, for example:

- \`PORT\`
- \`MONGODB_URI\`
- \`JWT_SECRET\`
- \`JWT_EXPIRES_IN\`
- \`CLIENT_ORIGIN\`
- \`DEMO_SITE_ORIGIN\`
- \`NODE_ENV\`

The exact names can be aligned with the implementation. Never commit real credentials, API keys or database passwords.

## 12. Optional AI extensions

These are post-core extensions, not prerequisites for the first working release:

- AI-generated company activity summaries.
- A sales assistant that recommends which accounts to contact.
- Natural-language company search translated into validated filters.
- Advanced intent scoring using activity frequency, recency, company size and sales history.
- AI-assisted campaign descriptions and marketing content.

AI features should consume authorized application data through backend services and should not replace the deterministic baseline scoring engine.

## 13. Architecture decisions and scope

| Decision | Rationale |
|---|---|
| MERN as the primary stack | Matches the project requirements and keeps the learning path cohesive |
| Modular monolith | Simpler to develop and deploy than multiple services while preserving feature boundaries |
| REST for core workflows | Clear API contract for React and Postman testing |
| MongoDB references | Supports the specified collections and avoids unnecessary duplication |
| Backend-owned intent scoring | Keeps scores consistent and prevents clients from manipulating business logic |
| Socket.IO plus persisted notifications | Supports live updates without losing notification history |
| Separate demonstration site | Isolates the visitor-facing experience from the authenticated workspace |

The first release is an educational demonstration of B2B account-based sales intelligence. It is not intended to reproduce Demandbase's complete commercial capabilities or to perform commercial-grade anonymous visitor identification.
