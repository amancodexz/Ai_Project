# MarketPulse — High-Level Architecture Diagram

This document provides the high-level system view for the proposed MarketPulse MERN application.

## System context

\`\`\`mermaid
flowchart TB
  subgraph People["Platform users"]
    A["Admin"]
    SM["Sales Manager"]
    SR["Sales Representative"]
    MM["Marketing Manager"]
  end

  subgraph Web["Client applications"]
    UI["React dashboard<br/>MarketPulse Workspace"]
    DEMO["Demonstration ERP website<br/>Visitor tracking"]
  end

  subgraph Server["Node.js and Express backend"]
    API["REST API"]
    AUTH["JWT authentication"]
    RBAC["Role authorization"]
    DOMAIN["Domain services"]
    SCORE["Intent scoring"]
    ANALYTICS["Analytics"]
    SOCKET["Socket.IO"]
  end

  DB[("MongoDB")]
  LLM["Optional LLM integration"]

  A --> UI
  SM --> UI
  SR --> UI
  MM --> UI

  UI -->|"HTTPS requests + JWT"| API
  DEMO -->|"Activity events"| API

  API --> AUTH --> RBAC --> DOMAIN
  DOMAIN --> DB
  DOMAIN --> SCORE
  SCORE --> DB
  DOMAIN --> ANALYTICS
  ANALYTICS --> DB

  UI <-->|"Live user notifications"| SOCKET
  SOCKET <--> DB

  DOMAIN -.->|"Optional AI features"| LLM
\`\`\`

## Core business-data relationships

\`\`\`mermaid
erDiagram
  USERS ||--o{ LEADS : assigned_to
  USERS ||--o{ CAMPAIGNS : creates
  USERS ||--o{ TASKS : assigned_to
  USERS ||--o{ NOTIFICATIONS : receives

  COMPANIES ||--o{ CONTACTS : has
  COMPANIES ||--o{ LEADS : has
  CONTACTS o|--o{ LEADS : associated_with
  COMPANIES ||--o{ ACTIVITIES : records
  CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
  COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
  COMPANIES o|--o{ TASKS : related_to
  LEADS o|--o{ TASKS : related_to
\`\`\`

## Main data flow

1. Platform users authenticate through the React client and access role-permitted screens.
2. The React client calls protected Express REST endpoints.
3. Express middleware validates JWT identity and role permissions before domain services run.
4. Domain services read and write MongoDB collections for users, companies, contacts, leads, campaigns, tasks, activities and notifications.
5. The demonstration ERP website submits visitor activities; backend intent scoring updates the associated company's score and classification.
6. Marketing campaigns use company attributes and buying-intent scores to select target accounts.
7. The Analytics service aggregates persisted records for role-aware dashboards.
8. Socket.IO delivers user-specific notifications while MongoDB preserves notification history.

## Scope notes

- This is a proposed architecture derived from the MarketPulse project specification, not a diagram of existing application code.
- The core application is a **MERN modular monolith**; microservices are not required for the educational scope.
- The four platform roles are Admin, Sales Manager, Sales Representative and Marketing Manager. Backend authorization must enforce their permissions.
- The buying-intent score is calculated on the backend from tracked activities, normalized to a maximum of 100, and classified as Low, Medium or High Intent.
- Anonymous visitor-to-company enrichment is not included; use a simulated company identity or an explicit demonstration form.
- AI functionality, such as company summaries, a sales assistant, natural-language search or AI campaign generation, is an optional extension after mandatory platform workflows are complete.
- Socket.IO provides real-time delivery; MongoDB remains the persistent source of truth for notifications.
