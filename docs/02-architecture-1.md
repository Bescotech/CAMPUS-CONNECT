# Campus Connect — Architecture and Technology Decisions

**BU-209: Backend Engineering | Week 5**

## 1. Architecture overview

Campus Connect is a student marketplace that allows students to list products, browse available items and contact sellers. Administrators review reported listings. For example, a student who wants to sell a power bank before exams should be able to publish a listing, while another student looking for one should be able to find it and contact the seller.

The proposed architecture for the minimum viable product (MVP) is a modular monolith. Since the project is being developed by a team of two, the backend needs to be straightforward to maintain and deploy without making future changes unnecessarily difficult.

## 2. System context diagram (Level 1)

The diagram shows Campus Connect as a single software system and identifies the people and external services it interacts with. It describes the system boundary without exposing implementation details such as the API server or database.

```mermaid
flowchart TB
    seller["Student seller (Ada)<br/>Lists and manages products"]
    buyer["Student buyer (Tunde)<br/>Finds products and contacts sellers"]
    admin["Administrator<br/>Reviews reported listings"]

    campus["Campus Connect<br/>Software system: student marketplace"]

    auth["Authentication service<br/>Verifies user identity"]
    email["Email service<br/>Sends notifications"]
    storage["Image storage<br/>Stores product photos"]
    payments["Payment service<br/>Unconfirmed integration"]

    seller -->|Lists and manages products| campus
    buyer -->|Browses, searches and contacts sellers| campus
    admin -->|Reviews reported listings| campus

    campus -->|Requests identity verification| auth
    campus -->|Requests notification delivery| email
    campus -->|Stores and retrieves product photos| storage
    campus -.->|Processes payments if approved| payments

    style payments stroke-dasharray: 5 5
```

*The dashed box and arrow indicate a possible integration, not a confirmed MVP requirement.*

The seller uses Campus Connect to create and manage listings. The buyer uses the same system to browse products, search by keyword and contact sellers. Administrators interact with the reporting functionality to review listings that users have flagged.

Authentication, email and image storage are proposed external services. Payment processing remains an open question from Week 4 and is not treated as a confirmed part of the MVP. It should only be included once the founder confirms the requirement.

<!-- Member 2: insert the Level 2 container diagram and its explanation here. -->

## 3. Architecture decision records (ADRs)

### ADR-001: Use a modular monolith

**Status:** Proposed

#### Context

The Campus Connect MVP has five main backend components: authentication, listings, browse and search, messaging, and reports. The requirements are still evolving, and the project has only two team members. At this stage, there is no established need for any component to be deployed or scaled independently.

The functional requirements referenced in the Week 5 material provide a practical basis for separating the backend into modules:

| Module | Requirement(s) | Responsibility |
| --- | --- | --- |
| Authentication | FR-01 | Student registration and login |
| Listings | FR-02, FR-03, FR-07 | Create, edit and mark listings as sold |
| Browse and search | FR-04, FR-05 | Browse products and search by keyword |
| Messaging | FR-06 | Allow buyers to contact sellers |
| Reports | FR-08, FR-09 | Report listings and allow administrators to review reports |

Validation, error handling and logging are shared concerns rather than separate business modules.

#### Decision

We propose building the backend as a single Node.js and Express application, divided into five modules according to the responsibilities above. The modules will share one PostgreSQL database, with database access handled through the model layer. The application will be deployed as a single unit.

Each module should have a clear responsibility and expose defined functions where interaction with another module is necessary. For instance, when Ada creates her power bank listing, the application checks her identity through authentication, handles the creation of the listing and makes the product available through browse and search. These responsibilities can remain separate in the code without requiring three independently deployed services.

#### Alternatives considered

| Architecture | Reason for considering it | Reason for not selecting it |
| --- | --- | --- |
| Plain monolith | Simple to develop, deploy and debug. | Without clear module boundaries, the code may become increasingly difficult to maintain as features change. |
| Microservices | Individual services can be deployed and scaled independently. | Managing several deployments, network communication and service failures would introduce unnecessary operational complexity for a two-person MVP team. |

The modular monolith retains the deployment simplicity of a plain monolith while giving the team clearer boundaries between the main areas of functionality. It is a better fit for the current project size than microservices.

#### Consequences

A single deployment makes the application easier for two developers to run and troubleshoot. The team can work on different modules without immediately taking on the additional infrastructure required by microservices. Clear module boundaries also make it easier to consider extracting a component into a separate service in the future.

There are trade-offs. The entire application scales as one unit, even if only the search functionality needs more resources. A failure within the application can affect other modules, and shared database access can lead to tight coupling if boundaries are not respected. Maintaining those boundaries requires discipline from both developers.

#### Review triggers

We should revisit this decision if keyword search needs to scale independently, if the project grows to the point where multiple teams need separate release schedules, or if changes in one module repeatedly break other modules. These conditions would justify assessing whether a particular module should be extracted into an independent service.

<!-- Member 2: insert ADR-002 (PostgreSQL) here, using the same ADR format. -->
<!-- Member 2: add the build vs buy table and hosting plan after the ADRs. -->

## Source and scope

- BU-209, Week 5, *Campus Connect: Architecture and Technology Decisions*, slides 3–4 (requirements and client-server architecture), 7–10 (components, architecture selection and context diagram), and 19–20 (ADR format and assignment).

The requirement identifiers above follow the Week 5 presentation. The original Week 4 PRD was not supplied for this write-up, so the team should cross-check them against its PRD before final submission.
