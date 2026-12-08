# MarketPulse — Implementation Plan

> **Document status:** Proposed delivery roadmap  
> **Approach:** Incremental MERN implementation, validated module by module  
> **Source of requirements:** MarketPulse project specification

This plan turns the project requirements into an ordered implementation sequence. Complete each phase's exit criteria before treating that phase as finished. The repository currently contains project documentation only; the phases below describe work to be implemented, not completed functionality.

## Delivery principles

1. Design the data model and API contract before building dependent screens.
2. Build a small end-to-end slice before expanding each module.
3. Keep business rules in backend services and enforce authorization on the server.
4. Test APIs independently with Postman before frontend integration.
5. Use real MongoDB records for lists, charts and dashboard metrics.
6. Keep optional AI extensions outside the core delivery path.

## Phase 0 — Repository and project foundation

**Goal:** Establish a maintainable application workspace.

### Work items

- Confirm the repository layout for \`frontend/\`, \`backend/\`, \`demo-website/\`, \`docs/\` and tests.
- Initialize the React frontend and Express backend.
- Add development scripts, linting/formatting conventions and a Git ignore file.
- Add \`.env.example\` files with placeholder values only.
- Configure MongoDB connection handling and an Express health-check endpoint.
- Document local setup only after runnable scripts and prerequisites exist.

### Deliverables

- Working frontend and backend skeletons.
- Database connection configuration.
- Health-check route.
- Agreed folder structure and environment-variable documentation.

### Exit criteria

- Frontend starts locally.
- Backend starts locally and reports database connection status.
- No secrets are committed.
- A clean clone can follow the documented setup.

## Phase 1 — Requirements, UX and database design

**Goal:** Agree on the data and user workflows before feature implementation.

### Work items

- Convert the four roles into an explicit permission matrix.
- Map the primary journeys: add company, manage contact, create/assign lead, record activity, target campaign and complete follow-up.
- Sketch the required screens and navigation.
- Define Mongoose schemas for Users, Companies, Contacts, Leads, Activities, Campaigns, CampaignAccounts, Tasks and Notifications.
- Define references, required fields, enums, validation and timestamps.
- Identify query patterns and create an initial index plan.
- Define the API request/response and error conventions.
- Define the event de-duplication key and repeated-visit qualification rule.

### Deliverables

- Approved schema/data relationship diagram.
- UI wireframes or page outlines.
- Role/permission matrix.
- Initial API contract and validation checklist.

### Exit criteria

- Every required collection and relationship is documented.
- Lead stages, task states, campaign states and intent classifications are agreed.
- The team can explain how a visitor event becomes an updated company intent score.

## Phase 2 — Frontend shell and navigation

**Goal:** Build the responsive application frame before connecting business modules.

### Work items

- Create shared layout, sidebar/top navigation and page container.
- Configure React Router.
- Add reusable buttons, inputs, forms, tables, modal, toast/alert and loading components.
- Create placeholder pages for all required modules.
- Add responsive layouts and accessible form labels.
- Set up a shared API client and common error handling.

### Deliverables

- Navigable React application shell.
- Reusable UI component foundation.
- Responsive page layouts and module placeholders.

### Exit criteria

- All required pages can be navigated.
- Shared components have consistent behavior.
- Loading, empty and failure states have a defined UI pattern.

## Phase 3 — Authentication and authorization

**Goal:** Secure access to the workspace and its APIs.

### Work items

- Implement registration and login endpoints.
- Hash passwords using bcrypt.
- Add JWT creation and verification.
- Add authentication and role-authorization middleware.
- Implement logout/session-token handling appropriate to the chosen token strategy.
- Add protected frontend routes and current-user state.
- Add profile update and password change flows.
- Seed or otherwise provision the initial Admin account securely; do not hardcode production credentials.

### Deliverables

- Working registration/login flow.
- Protected API and frontend routes.
- Role-aware navigation and backend policy enforcement.
- User profile and password update endpoints.

### Exit criteria

- Valid users can sign in and access authorized pages.
- Invalid credentials are rejected with safe messages.
- Unauthenticated requests cannot access protected endpoints.
- Tests prove that each role is blocked from disallowed operations.
- Passwords are never stored or returned in plaintext.

## Phase 4 — Company, contact and lead management

**Goal:** Implement the core account and sales pipeline.

### Work items

**Companies**
- Build company create/read/update/archive operations.
- Add search, industry/location/size/status filters, sorting and server-side pagination.
- Build company list and detail screens.

**Contacts**
- Implement contact CRUD and company association.
- Add contact search and company-scoped contact lists.

**Leads**
- Implement lead creation, company/contact association and representative assignment.
- Support New, Contacted, Qualified, Proposal, Negotiation, Converted and Lost states.
- Add notes, follow-up scheduling and status history where useful.
- Apply manager/team and representative/assigned-record access rules.

### Deliverables

- Company, contact and lead APIs.
- Connected management screens and detail views.
- Validated relationships and role-aware list queries.

### Exit criteria

- Company, contact and lead data persist in MongoDB.
- Search, filters, sort and pagination work against backend data.
- A representative sees only the permitted lead scope.
- Managers can view and manage their team scope.

## Phase 5 — Demonstration website, activity tracking and intent scoring

**Goal:** Capture engagement and translate it into explainable buying intent.

### Work items

- Build the fictional ERP demonstration website with Home, Product, Pricing, About and Contact pages.
- Add brochure download and contact enquiry interactions.
- Create a tracking client for page visits, brochure downloads, enquiries and repeated visits.
- Implement a narrowly scoped activity-ingestion endpoint.
- Associate events with a demonstration Company or visitor/session identity.
- Validate event shape and persist Activity records.
- Add idempotency/duplicate protection.
- Implement backend scoring using the specified activity weights and a maximum score of 100.
- Persist score and Low/Medium/High classification on the Company.
- Display the activity timeline and score breakdown on company details.
- Create a notification when an account reaches the high-intent condition.

### Deliverables

- Demonstration ERP website.
- Activity ingestion and timeline.
- Backend intent-scoring service.
- Company score and classification displays.

### Exit criteria

- Each required visitor action records an Activity.
- Replaying the same event does not award points twice.
- Score updates are performed by the backend.
- Scores are capped at 100 and use the documented classification ranges.
- Company details show the source activities behind the score.

## Phase 6 — Marketing campaign management

**Goal:** Allow marketing users to define target audiences and evaluate campaign outcomes.

### Work items

- Implement campaign create/read/update/archive operations.
- Store campaign description, target criteria, dates, status and creator.
- Query companies using industry, location, minimum intent score and company size.
- Persist selected companies in CampaignAccounts.
- Build campaign list and detail screens.
- Calculate targeted companies, targeted contacts, enquiries, converted leads and conversion rate.
- Record or simulate engagement through the demonstration website.

### Deliverables

- Campaign APIs and UI.
- Target audience selection and CampaignAccount associations.
- Campaign performance metrics.

### Exit criteria

- A campaign selects the expected companies from database criteria.
- Campaign associations are persisted without duplicate company membership.
- Campaign analytics are calculated from actual records.
- Draft, Active and Completed states are validated.

## Phase 7 — Analytics dashboard

**Goal:** Provide reliable, role-aware operational insights.

### Work items

- Implement dashboard aggregation endpoints using MongoDB aggregation pipelines.
- Calculate total companies, contacts, leads, high-intent companies, active campaigns and converted leads.
- Calculate conversion rate and open-opportunity revenue pipeline.
- Build charts for leads by status, companies by industry, monthly lead generation, campaign performance, high-intent companies and representative performance.
- Apply role-aware query scope to every metric.
- Add loading, no-data and error states.

### Deliverables

- Dashboard API.
- Database-backed KPI cards and charts.
- Role-aware analytics views.

### Exit criteria

- Dashboard values are derived from MongoDB records, not hardcoded data.
- Metrics change when underlying records change.
- Users cannot infer data outside their authorized scope.
- Chart values reconcile with the corresponding list/detail records.

## Phase 8 — Tasks and notifications

**Goal:** Support follow-up execution and timely updates.

### Work items

- Implement task creation, assignment, due dates and status updates.
- Support Pending, In Progress, Completed and Overdue states.
- Build task views for assigned, pending and overdue work.
- Persist notifications for high-intent accounts, lead assignments, approaching due dates, lead status changes and campaign target milestones.
- Attach Socket.IO to the backend server.
- Authenticate socket connections and scope rooms to authorized users.
- Emit notification events and fetch persisted notifications on reconnect.
- Build notification history and read-state UI.

### Deliverables

- Task APIs and screens.
- Persisted notification system.
- Authenticated real-time notification delivery.

### Exit criteria

- Users can create, update and complete authorized tasks.
- Required notification triggers create database records.
- Connected authorized users receive live updates.
- Users can retrieve notification history after reconnecting.

## Phase 9 — Integration testing, hardening and deployment

**Goal:** Verify the complete workflow and prepare a reproducible demonstration.

### Work items

- Test registration, login, invalid credentials and protected endpoints.
- Test every role boundary and record ownership rule.
- Test company/contact/lead CRUD and relationship validation.
- Test visitor event ingestion, event replay and intent-score calculations.
- Test campaign filters and campaign metrics.
- Test dashboard aggregations, task transitions and notification triggers.
- Verify frontend handling of failed APIs, loading and empty states.
- Test responsive layouts and primary end-to-end workflows.
- Prepare deployment configuration, production environment variables and a safe database setup.
- Publish the application and add screenshots, API documentation and a demo walkthrough.
- Verify that secrets and credentials are not present in Git history or tracked files.

### Deliverables

- Tested source code and GitHub repository.
- Postman collection.
- \`.env.example\` and installation guide.
- API and architecture documentation.
- Deployed application URL, screenshots and demo video.

### Exit criteria

- The core end-to-end workflow works in the deployed environment.
- Critical authorization and scoring tests pass.
- Setup instructions have been verified from a clean environment.
- No production secrets are committed.
- The team can explain the data model, API boundaries and business logic.

## Suggested implementation order

\`\`\`text
Foundation
   ↓
Requirements + Database Design
   ↓
Frontend Shell
   ↓
Authentication + RBAC
   ↓
Companies → Contacts → Leads
   ↓
Demo Website → Activity Tracking → Intent Scoring
   ↓
Campaign Management
   ↓
Analytics Dashboard
   ↓
Tasks + Notifications + Socket.IO
   ↓
Integration Testing + Deployment
   ↓
Optional AI Extensions
\`\`\`

Some UI work can proceed in parallel with backend foundations once the API contract is agreed. Do not treat mock data as completed backend functionality.

## Test strategy

| Test layer | What to verify |
|---|---|
| Unit tests | Scoring weights, score cap, classification, validators and status transitions |
| API/integration tests | Authentication, authorization, CRUD, filtering, pagination and error responses |
| Data tests | References, required fields, indexes and duplicate-event protection |
| Workflow tests | Visitor event → activity → intent score → notification |
| UI tests | Form validation, protected routes, loading/error states and navigation |
| End-to-end tests | Company-to-lead workflow, campaign targeting and follow-up completion |
| Manual acceptance | Responsive layout, Postman scenarios and deployed demonstration |

## Final acceptance checklist

- [ ] Four user roles are enforced by backend authorization.
- [ ] Companies support search, filtering, sorting and pagination.
- [ ] Contacts and leads maintain valid company/contact references.
- [ ] Lead assignment, status changes, notes and follow-ups work.
- [ ] Demonstration website records every required activity type.
- [ ] Duplicate event delivery does not inflate intent scores.
- [ ] Scores are calculated on the backend, capped at 100 and classified correctly.
- [ ] Marketing users can define audiences and view campaign outcomes.
- [ ] Dashboard metrics and charts use database records and respect permissions.
- [ ] Tasks and notifications persist and are role-aware.
- [ ] Socket.IO sends real-time notification updates to authorized users.
- [ ] API tests, setup instructions and deployment documentation are included.
- [ ] No secrets or credentials are committed.

## After the core release: optional AI work

Only after the deterministic core is stable, consider AI company summaries, an AI sales assistant, natural-language company search, advanced intent scoring and an AI campaign generator. Keep these as separately testable extensions.
