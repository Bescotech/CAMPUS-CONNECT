# Campus Connect — Architecture and Technology Decisions

**Course:** BU-209 Backend Engineering · Week 5  
**Status:** Proposed MVP design  
**Source:** *BU-209 Week 5 Campus Connect Architecture*, supplied lecture presentation (20 slides).

## 1. Purpose and scope

Campus Connect is a student marketplace. Consider Ada, who wants to sell a power bank before exams, and Tunde, who needs one for his hostel. The backend must let Ada publish and manage the listing, allow Tunde to find it and contact her, and give an administrator a way to review reports. The aim is to meet those needs without burdening a two-person team with infrastructure it does not yet require.

The requirements below are taken from the Week 5 slides. The separate Week 4 PRD was not supplied, so this design should be checked against it before the team adopts the decisions. In particular, payments remain unconfirmed.

| Functional requirements | Backend module | Responsibility |
| --- | --- | --- |
| FR-01 | Authentication | Student registration and login |
| FR-02, FR-03, FR-07 | Listings | Create, edit and mark listings as sold |
| FR-04, FR-05 | Browse and search | Browse products and search by keyword |
| FR-06 | Messaging | Enable buyers to contact sellers |
| FR-08, FR-09 | Reports | Report listings and allow admins to review them |

Validation, authorization, error handling and logging are shared concerns. (Lecture slides 3, 7.)

## 2. System Context Diagram (Member 1)

```mermaid
flowchart TB
    Seller["Seller (Ada)<br/>Lists and manages products"] -->|Creates and manages listings| CC
    Buyer["Buyer (Tunde)<br/>Finds products and contacts sellers"] -->|Browses and contacts| CC
    Admin["Administrator<br/>Reviews reports"] -->|Reviews reported listings| CC
    CC["Campus Connect<br/>Student marketplace"] -->|Verifies identity| Auth["Authentication provider"]
    CC -->|Sends notifications| Email["Email service"]
    CC -->|Stores product photos| Images["Image storage"]
    CC -.->|Only if confirmed| Payment["Payment provider (unconfirmed)"]
```

The context diagram shows Campus Connect as a single system rather than exposing its internal implementation. Sellers, buyers and administrators interact with it. Authentication, email and image storage are proposed external dependencies. The dashed connection to payments represents an unresolved decision, not an agreed feature. (Lecture slide 10.)

## 3. ADR-001 — Use a modular monolith (Member 1)

**Status:** Proposed

**Context.** We have five core modules, a two-person team and requirements that may change. We need an architecture that is manageable to deploy and debug while giving each feature a clear home.

**Decision.** Use one Node.js and Express application divided into Authentication, Listings, Browse/Search, Messaging and Reports modules. Deploy the application as one unit and use PostgreSQL for shared persistent data. Keep each module's business logic and data access responsibilities clear.

**Alternatives considered.** A plain monolith is easy to start with, but features can become entangled as the code grows. Microservices would allow independent deployment and scaling, but would also introduce network failures, service monitoring and additional deployment work. Those costs are difficult to justify for the present MVP.

**Consequences.** The modular monolith gives the team one application to deploy and debug. It creates a path to separate a module later if a genuine need arises. The trade-off is that the application scales as a whole, and the developers must actively maintain module boundaries.

**Review trigger.** Reconsider this decision if search needs independent scaling, multiple teams need independent releases, or modules routinely interfere with one another. (Lecture slides 8–9, 19.)

## 4. Container Diagram (Member 2)

```mermaid
flowchart LR
    Client["Client app<br/>Web or mobile"] -->|HTTPS / JSON| API
    subgraph Boundary["Campus Connect backend"]
      API["API server<br/>Node.js + Express<br/>Auth · Listings · Search · Messaging · Reports"]
      DB[("PostgreSQL<br/>Users, listings, messages, reports")]
      API -->|Queries and transactions| DB
    end
    API -->|Verifies identity and tokens| Auth["Auth provider"]
    API -->|Stores and retrieves product images| Image["Image storage"]
    API -->|Requests notifications| Email["Email service"]
```

The client is the presentation tier, the Express API is the application tier, and PostgreSQL is the data tier. The client never connects directly to the database. The API checks the identity and permissions of the requester, validates input and decides which information can be returned. External service vendors have not been selected. (Lecture slides 4, 11.)

### Request walkthrough

When Ada submits `POST /api/listings` for a power bank priced at ₦12,000, the request passes through these layers:

| Step | Layer | Action |
| --- | --- | --- |
| 1 | Routes | Match the method and path to the listing controller. |
| 2 | Middleware | Check identity and validate title, price and category. |
| 3 | Controller | Call the listing model with the validated data. |
| 4 | Model | Prepare and execute a parameterized INSERT. |
| 5 | Database | Store the listing and return its ID. |
| 6 | Controller | Respond with `201 Created` and the listing as JSON. |

A negative price should produce `400 Bad Request` before the database is touched. The parameterized-query safeguard is a proposed implementation detail. (Lecture slides 5–6.)

### Language and framework

The proposed backend uses JavaScript, Node.js and Express. The lecture assumes both team members know JavaScript, which would make this a practical starting point; the team should verify that assumption. Django offers a built-in admin interface, while Spring Boot offers stronger built-in structure. Express is lightweight, but the team must define its own conventions for routes, middleware, controllers and models. (Lecture slides 12–13.)

## 5. ADR-002 — Use PostgreSQL (Member 2)

**Status:** Proposed

**Context.** Campus Connect stores related data: users own listings, and messages and reports relate to marketplace activity. FR-05 requires keyword search. The team needs reliable data storage without introducing a separate search service for the initial MVP.

**Decision.** Use managed PostgreSQL behind the model layer. Use foreign keys and constraints to maintain relationships, transactions where consistency matters, and PostgreSQL full-text search for initial keyword search.

For example, Ada's row in `users` is linked to her power-bank row in `listings` through `seller_id`. This makes the relationship explicit and allows the system to associate a listing with its owner.

**Alternatives considered.** Cloud Firestore and MongoDB are document-oriented alternatives. They would require a different data model for the relationships in this application. PostgreSQL is preferred because relational queries, transactions and full-text search fit the requirements described in the lecture.

**Consequences.** PostgreSQL supports joins, data constraints and transactions. The team must still manage schema migrations, connection settings and backup arrangements. A managed database reduces infrastructure upkeep, but the team remains responsible for its data and recovery plan.

**Review trigger.** Reassess if measured search requirements exceed PostgreSQL's full-text capabilities or managed database costs rise significantly. (Lecture slides 14, 19.)

## 6. Build vs Buy (Member 2)

| Capability | Decision | Reason |
| --- | --- | --- |
| Listings, search, messaging and reports | Build | The marketplace rules and features are the core product. |
| Authentication | Buy / integrate | Identity and credential security are specialized; integrate a trusted provider through middleware. |
| Email | Buy / integrate | Delivery infrastructure is specialized and not the core product. |
| Image storage | Buy / integrate | Managed storage avoids maintaining our own file servers. |
| Hosting and PostgreSQL | Buy / managed | Reduces infrastructure administration for the two-person team. |
| Payments | Defer; buy if confirmed | Payments are not a confirmed MVP requirement. If approved, integrate a specialist provider rather than handling card data ourselves. |

Here, “buy” includes adopting a managed or third-party service; it does not imply a paid contract has been signed. (Lecture slide 18.)

## 7. Hosting plan (Member 2)

A managed application platform is the proposed starting point. Render is an example named in the lecture, but no provider has been selected or purchased. We would compare actual costs, service region, free-tier restrictions, database retention, backups and application sleeping behavior before committing.

A virtual server would provide more control but require us to install, patch and secure the operating system and services. Serverless hosting reduces server administration, but cold starts and execution limits may complicate a long-lived Express application. A managed platform is a better initial fit for the proposed architecture and small team.

**Deployment steps:**

1. Commit and push the reviewed backend code to the shared GitHub repository.
2. Connect the repository to the selected managed application platform and configure build and start commands.
3. Provision managed PostgreSQL and configure `DATABASE_URL` as a secret environment variable. Run schema migrations as part of the agreed deployment process.
4. Deploy the API over HTTPS and verify its endpoints, logs and error responses before making it available to users.

Revisit the hosting model if costs grow disproportionately, the application needs more control over infrastructure or a module must scale independently. (Lecture slides 15–17.)

## 8. Joint review and safeguards

The API must enforce the security boundary. As proposed implementation safeguards, authenticate protected requests, validate inputs, allow only owners to edit their listings, restrict moderation to administrators, and avoid returning private phone numbers in public listing responses. Use HTTPS, parameterized database queries and environment variables for secrets. Agree on backup and restore responsibilities before launch.

Before submission, both members should verify the requirement mapping against the actual Week 4 PRD, confirm their team skills, check provider limits and resolve any questions about payments. Both ADRs should remain proposed until reviewed by the team.

The final deliverable is this single file at `/docs/02-architecture.md` in the shared repository. Member 1 assembles the document; Member 2 contributes the container diagram, database ADR, build-versus-buy table and hosting plan. (Lecture slides 12, 17–20.)

## Source

*BU-209 Week 5 Campus Connect Architecture — 20 slides*, course presentation provided with the assignment. Slide references above identify the basis for the design. No external sources or current hosting prices were consulted.
