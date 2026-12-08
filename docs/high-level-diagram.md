# MarketPulse — High-Level Diagrams

> **Document status:** Proposed system view  
> These diagrams show the intended architecture and relationships. They are design artifacts, not evidence that the depicted components are already running.

## 1. System architecture

\`\`\`mermaid
flowchart TB
    subgraph Clients["User-facing applications"]
        MP["MarketPulse Workspace<br/>React + React Router"]
        DEMO["Demo ERP Website<br/>Tracked marketing pages"]
    end

    subgraph Server["Node.js / Express backend"]
        API["REST API"]
        AUTH["Authentication + RBAC"]
        MOD["Business Modules"]
        SCORE["Intent Scoring Service"]
        ANALYTICS["Analytics Service"]
        SOCKET["Socket.IO Gateway"]
    end

    DB[("MongoDB<br/>Mongoose models")]
    USERS["Sales, Marketing and Admin Users"]
    VISITORS["Demo Website Visitors"]

    USERS --> MP
    VISITORS --> DEMO
    MP -->|"HTTPS / JSON + JWT"| API
    DEMO -->|"Activity event ingestion"| API
    API --> AUTH
    AUTH --> MOD
    MOD --> SCORE
    MOD --> ANALYTICS
    MOD <--> DB
    SCORE <--> DB
    ANALYTICS --> DB
    MOD -->|"Persist notification"| DB
    MOD --> SOCKET
    SOCKET -->|"Authorized real-time updates"| MP
\`\`\`

## 2. Main business data relationships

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

**Relationship notes**

- A Company can have many Contacts, Leads and Activities.
- A Lead belongs to a Company, may refer to a Contact, and is assigned to a User.
- CampaignAccounts is the association between Campaigns and Companies.
- A Task is assigned to a User and may relate to a Company or Lead.
- Notifications are persisted for a recipient User.
- A demonstration Activity may be associated with a Company or identified by visitor/session context when no company association is available.

## 3. Activity-to-intent sequence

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

## 4. Core intent-scoring reference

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

## 5. Legend and boundaries

- **MarketPulse Workspace:** authenticated internal interface.
- **Demo ERP Website:** public demonstration surface that generates activity events.
- **REST API:** request/response interface for application data and event ingestion.
- **Business modules/services:** own domain rules and orchestration.
- **MongoDB:** persistent source of truth for users, accounts, events and workflow records.
- **Socket.IO:** live delivery channel; it does not replace persisted notification records.

The first implementation should remain a single deployable Express backend with clear modules. Separate services can be considered only if a later scale or operational requirement justifies them.
