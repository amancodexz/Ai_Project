# MarketPulse — High-Level Diagrams

> **Document status:** Proposed system view  
> These diagrams show the intended architecture and relationships. They are design artifacts, not evidence that the depicted components are already running.

## 1. High-Level System Architecture

This view shows the two frontend applications, the MERN backend, its core services, and MongoDB as the persistent data store.

\`\`\`mermaid
flowchart TB
    subgraph CLIENTS["Frontend Applications"]
        A["MarketPulse Workspace<br/>React.js"]
        B["Demo ERP Website<br/>Visitor Tracking"]
    end

    subgraph BACKEND["Node.js + Express Backend"]
        C["REST API"]
        D["Authentication & RBAC"]
        E["Business Logic Modules"]
        F["Intent Scoring Engine"]
        G["Analytics Service"]
        H["Socket.IO"]
    end

    I[("MongoDB Database")]

    A -->|"JWT + API Requests"| C
    B -->|"Activity Events"| C
    C --> D
    D --> E
    E --> F
    E --> G
    E <--> I
    F <--> I
    G --> I
    E --> H
    H -->|"Real-time Notifications"| A
\`\`\`

### Component responsibilities

| Component | Responsibility |
|---|---|
| MarketPulse Workspace (React.js) | Authenticated user interface for Admin, Sales Managers, Sales Representatives and Marketing Managers |
| Demo ERP Website | Public demonstration pages that produce visitor activity events |
| REST API | Receives frontend requests and exposes the application's HTTP endpoints |
| Authentication & RBAC | Validates JWTs and enforces role- and record-level permissions |
| Business Logic Modules | Coordinates company, contact, lead, campaign, task and notification workflows |
| Intent Scoring Engine | Calculates company buying-intent scores from qualifying activity records |
| Analytics Service | Builds dashboard metrics and chart data from persisted records |
| Socket.IO | Delivers real-time notification events to authorized workspace users |
| MongoDB | Persists users, companies, contacts, leads, activities, campaigns, tasks and notifications |

### Main interaction paths

1. The MarketPulse Workspace sends authenticated API requests to the REST API using JWT credentials.
2. The Demo ERP Website submits visitor activity events to the REST API.
3. Authentication & RBAC validates protected workspace requests before they reach business logic.
4. Business Logic Modules coordinate domain operations and use MongoDB for persistent records.
5. The Intent Scoring Engine reads activity data and updates a company's score and classification in MongoDB.
6. The Analytics Service reads database records to produce dashboard metrics.
7. Business workflows create persisted notification records and use Socket.IO for real-time delivery to the workspace.

> **Boundary note:** Socket.IO is a delivery channel, not the notification data store. MongoDB remains the source of truth. The demonstration site's activity-ingestion endpoint should be narrowly scoped and should not grant it access to authenticated workspace operations.

## 2. Main Business Data Relationships

\`\`\`mermaid
erDiagram
    USERS ||--o{ LEADS : "assigned to"
    USERS ||--o{ TASKS : "assigned to"
    USERS ||--o{ CAMPAIGNS : "created by"
    USERS ||--o{ NOTIFICATIONS : "receives"

    COMPANIES ||--o{ CONTACTS : "has"
    COMPANIES ||--o{ LEADS : "has"
    CONTACTS o|--o{ LEADS : "associated with"
    COMPANIES ||--o{ ACTIVITIES : "has engagement"
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : "targeted in"
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : "includes"
    COMPANIES o|--o{ TASKS : "related to"
    LEADS o|--o{ TASKS : "followed up by"

    USERS {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role
    }
    COMPANIES {
        ObjectId _id PK
        string name
        string industry
        string location
        string companySize
        string status
        number intentScore
        string intentClassification
    }
    CONTACTS {
        ObjectId _id PK
        ObjectId companyId FK
        string firstName
        string lastName
        string email
        string designation
    }
    LEADS {
        ObjectId _id PK
        ObjectId companyId FK
        ObjectId contactId FK
        ObjectId assignedTo FK
        string status
        number opportunityValue
    }
    ACTIVITIES {
        ObjectId _id PK
        ObjectId companyId FK
        string visitorId
        string eventId UK
        string eventType
        string page
        string sessionId
        date occurredAt
    }
    CAMPAIGNS {
        ObjectId _id PK
        ObjectId createdBy FK
        string name
        string status
        date startDate
        date endDate
    }
    CAMPAIGN_ACCOUNTS {
        ObjectId _id PK
        ObjectId campaignId FK
        ObjectId companyId FK
    }
    TASKS {
        ObjectId _id PK
        ObjectId assignedTo FK
        ObjectId companyId FK
        ObjectId leadId FK
        string status
        date dueDate
    }
    NOTIFICATIONS {
        ObjectId _id PK
        ObjectId recipientId FK
        string type
        string message
        boolean read
    }
\`\`\`

### Relationship notes

- A Company can have many Contacts, Leads and Activities.
- A Lead belongs to a Company, may refer to a Contact, and is assigned to a User.
- CampaignAccounts is the association between Campaigns and Companies.
- A Task is assigned to a User and may relate to a Company or Lead.
- Notifications are persisted for a recipient User.
- A demonstration Activity may be associated with a Company or identified by visitor/session context when no company association is available.

## 3. Activity-to-Intent Sequence

\`\`\`mermaid
sequenceDiagram
    autonumber
    actor Visitor
    participant Demo as Demo ERP Website
    participant API as Express Activity API
    participant DB as MongoDB
    participant Scoring as Intent Scoring Service
    participant Socket as Socket.IO
    participant UI as MarketPulse Workspace

    Visitor->>Demo: Visit page / download brochure / submit enquiry
    Demo->>API: POST activity event
    API->>API: Validate event and company/visitor context
    API->>DB: Check event identifier for duplicate
    alt New event
        API->>DB: Store Activity
        API->>Scoring: Recalculate company intent
        Scoring->>DB: Read qualifying activities
        Scoring->>Scoring: Sum points and cap at 100
        Scoring->>DB: Update Company score and classification
        opt High-intent notification condition met
            Scoring->>DB: Persist Notification
            Scoring->>Socket: Emit notification-created event
            Socket-->>UI: Push to authorized user room
        end
        API-->>Demo: Event accepted
    else Duplicate event
        API-->>Demo: Return duplicate-safe response
    end
    UI->>API: Fetch company / activity / dashboard data
    API->>DB: Read authorized records
    API-->>UI: Return current score and activity timeline
\`\`\`

## 4. Intent-Scoring Reference

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated website visit | +10 |

- Stored score: sum of qualifying, unique activity events, capped at 100.
- Low Intent: 0–39.
- Medium Intent: 40–69.
- High Intent: 70–100.

The repeated-visit qualification rule should be made explicit in the tracking implementation. Duplicate delivery of the same event identifier must not award points twice.

## 5. Legend and Boundaries

- **MarketPulse Workspace:** authenticated internal interface.
- **Demo ERP Website:** public demonstration surface that generates activity events.
- **REST API:** request/response interface for application data and event ingestion.
- **Authentication & RBAC:** validates identity and authorization for protected routes.
- **Business Logic Modules:** own domain rules and orchestration.
- **Intent Scoring Engine:** computes explainable buying-intent scores.
- **Analytics Service:** returns database-backed dashboard data.
- **MongoDB:** persistent source of truth for users, accounts, events and workflow records.
- **Socket.IO:** live delivery channel; it does not replace persisted notification records.

The first implementation should remain a single deployable Express backend with clear modules. Separate services can be considered only if a later scale or operational requirement justifies them.
