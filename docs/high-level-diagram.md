# MarketPulse — High-Level Architecture Diagram

This diagram shows the proposed MarketPulse MERN application architecture and its core data relationships.

## System architecture

```mermaid
flowchart TB
  subgraph PEOPLE["Platform users"]
    ADMIN["Admin"]
    SM["Sales Manager"]
    SR["Sales Representative"]
    MM["Marketing Manager"]
  end

  subgraph CLIENT["Client applications"]
    WEB["React dashboard<br/>MarketPulse Workspace"]
    DEMO["Demo ERP website<br/>Visitor tracking"]
  end

  subgraph BACKEND["Node.js + Express backend"]
    API["REST API"]
    AUTH["JWT authentication"]
    RBAC["Role-based authorization"]
    SERVICES["Business services<br/>Companies · Contacts · Leads · Campaigns"]
    SCORE["Buying-intent scoring"]
    ANALYTICS["Analytics service"]
    NOTIFY["Notification service"]
    SOCKET["Socket.IO gateway"]
  end

  DB[("MongoDB") ]
  AI["Optional AI / LLM services"]

  ADMIN --> WEB
  SM --> WEB
  SR --> WEB
  MM --> WEB
  WEB -->|"HTTPS + JWT"| API
  DEMO -->|"Visitor activity events"| API
  API --> AUTH --> RBAC --> SERVICES
  SERVICES <--> DB
  SERVICES --> SCORE
  SCORE -->|"Update intent score"| DB
  SERVICES --> ANALYTICS
  ANALYTICS -->|"Read metrics"| DB
  SERVICES --> NOTIFY
  NOTIFY -->|"Persist notifications"| DB
  NOTIFY --> SOCKET
  SOCKET -->|"Real-time events"| WEB
  SERVICES -.->|"Optional AI features"| AI
```

## Core data relationships

```mermaid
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
```

## Main flow

1. Users sign in through the React dashboard; the backend verifies JWTs and role permissions.
2. The dashboard and demo ERP send requests or visitor activity events to the Express API.
3. Business services read and write application records in MongoDB.
4. Intent scoring processes tracked activity and updates the associated company's buying-intent score.
5. Analytics aggregates stored data for dashboards and campaign targeting.
6. The notification service stores notifications in MongoDB and uses Socket.IO to deliver live events to users.
7. Optional AI/LLM capabilities can be added after the core workflows are implemented.

## Scope

- This is a proposed MERN modular-monolith architecture, not a claim about already implemented code.
- Backend authorization enforces the Admin, Sales Manager, Sales Representative and Marketing Manager roles.
- Buying-intent scores are calculated on the backend, capped at 100, and classified as Low, Medium or High.
- Visitor-to-company identity can be simulated; anonymous company enrichment is outside the required scope.
- MongoDB is the persistent source of truth; Socket.IO is used for real-time delivery.
- AI features are optional extensions.