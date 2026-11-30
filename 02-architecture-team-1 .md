# ResponsePoint — Architecture and Technology Decisions

**Course:** BU-209 Backend Engineering, Week 5  
**Project:** ResponsePoint, Babcock University  
**Prepared by:** Team Member 1  
**Status:** Proposed MVP architecture

*Reach out once. Get heard.*

## 1. Project Overview

ResponsePoint helps students report hall faults without having to visit different offices or repeatedly follow up on complaints. Students provide their hall, room number, matric number, fault type and description. They can also attach a photo or flag an unsafe situation.

Staff receive reports through a dashboard and update their status. Students use a tracking code to follow the progress: Reported → Seen → In progress → Resolved.

The MVP focuses on hall faults. Other complaint categories, appointments and automatic officer assignment will be considered later.

## 2. Level 1: System Context Diagram

ResponsePoint connects students with authorised university staff. At this level, the application is shown as one system, without exposing its internal architecture. Authentication and private photo storage are proposed external services.

```mermaid
flowchart TB
    S[Student]
    T[Authorised university staff]
    R[ResponsePoint]
    A[Identity provider]
    P[Private photo storage]
    S -->|Submit faults and request status| R
    R -->|Tracking code and status| S
    T -->|Review reports and update status| R
    R -->|Reports and notifications| T
    R <-->|Identity verification| A
    R <-->|Store and retrieve photos| P
```

For example, a student who notices a leaking pipe in their hall can report it through ResponsePoint. Staff can acknowledge the complaint and update its status once repairs begin. The student can follow these updates without visiting the hall administrator again.

## 3. ADR-001: Modular Monolith Architecture

**Decision owner:** Team Member 1  
**Status:** Proposed

### Context

We are a team of two building an MVP. Since report submission, tracking and staff notifications all depend on the same data, we need an architecture that is straightforward to develop and maintain.

### Decision

We propose a modular monolith using Node.js and Express, with an HTML, CSS and JavaScript frontend and PostgreSQL as the database. The backend will run as one application, with separate modules for authentication, reports, attachments, tracking, staff workflow and notifications.

The code will follow the backend layers discussed in class: routes, middleware, controllers, models and database. Keeping module responsibilities separate will help us avoid mixing report logic with authentication and other features.

### Alternatives Considered

| Architecture | Assessment |
| --- | --- |
| Traditional monolith | Simple to start, but the code may become harder to maintain without clear module boundaries. |
| Microservices | Allows independent scaling and deployment, but introduces unnecessary infrastructure for our small team. |
| Modular monolith | Keeps the code organised while requiring only one backend deployment. Our preferred option. |

### Consequences

A modular monolith makes deployment and debugging easier. It also allows a new report, its initial status and staff notification to be saved in one database transaction.

The main drawback is that a backend outage could affect the entire application. We also need to maintain clear module boundaries as new features are added.

### Review Trigger

We will reconsider this architecture if individual modules need independent scaling or deployment, or if changes in one module regularly affect others.

## References

- ResponsePoint, Week 4 `PRD.md` — MVP scope, functional and non-functional requirements.
- BU-209 Backend Engineering, Week 5, *From what to how* — slides 3–11 and 19–20.
