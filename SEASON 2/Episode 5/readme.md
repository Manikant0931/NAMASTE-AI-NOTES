<div align="center">

# Namaste AI Notes — Season 2, Episode 5: Database and API Design Documentation Using AI

**By Manikant Mishra** · 27 Dec, 2026 · 9 min read

![Author](https://img.shields.io/badge/Author-Manikant%20Mishra-informational?style=for-the-badge)
![Date](https://img.shields.io/badge/Updated-27%20Dec%2C%202026-lightgrey?style=for-the-badge)
![Series](https://img.shields.io/badge/Series-Namaste%20AI-blueviolet?style=for-the-badge)
![Season](https://img.shields.io/badge/Season%2002-Episode%2005-blue?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Database%20Design%20%7C%20API%20Design%20%7C%20Soft%20Delete%20%7C%20SDD-success?style=for-the-badge)

</div>

---

## Table of Contents
1. [From System Architecture to Concrete Technical Blueprints](#from-system-architecture-to-concrete-technical-blueprints)
2. [What Is a Database Design Document (DDD)?](#what-is-a-database-design-document-ddd)
3. [Wedding-Centric Database Model and Entity Relationships](#wedding-centric-database-model-and-entity-relationships)
4. [Four Core Data Modeling Patterns in Make My Marriage](#four-core-data-modeling-patterns-in-make-my-marriage)
5. [Application-Layer Integrity: FastAPI vs. MongoDB Responsibilities](#application-layer-integrity-fastapi-vs-mongodb-responsibilities)
6. [Soft Delete vs. Hard Delete in Database Design](#soft-delete-vs-hard-delete-in-database-design)
7. [Generating the API Design Document Using AI](#generating-the-api-design-document-using-ai)
8. [Specification-Driven Development (SDD)](#specification-driven-development-sdd)
9. [Season 2 Episode 5 Action Checklist](#season-2-episode-5-action-checklist)

---

## From System Architecture to Concrete Technical Blueprints

By the end of Episode 4, we locked in two foundational artifacts using AI:
1. **Product Requirements Document (`Make My Marriage PRD`)** — *what* we are building and *why*.
2. **System Design Architecture (`Make My Marriage System Design`)** — *which* technologies, flows, and external services connect together.

In Episode 5, we stay inside the same AI planning thread—preserving full context—and generate the final two backend engineering specifications before touching UI or code:
* **Database Design Document (`Make_My_Marriage_Database_Design`)**
* **API Design Document (`Make_My_Marriage_API_Design`)**

> [!NOTE]
> **Treat Your First Draft as V1:** Your AI-generated Database Design Document may contain minor flaws or assumptions that shift once real coding starts. Treat it as **Version 1 (V1)**—your understanding of the exact schemas and relationships will sharpen further during development, and you can refine the document whenever needed.

---

## What Is a Database Design Document (DDD)?

A **Database Design Document (DDD)** is a formal technical blueprint that defines the **structure, relationships, constraints, and organization** of a database system.

It bridges the gap between product vision and actual code by translating high-level business requirements into an actionable data plan for **developers and database administrators (DBAs)**.

### Prompt Used to Generate the DDD
Inside the same ChatGPT conversation that already holds your finalized PRD and System Design Architecture, issue a direct continuation prompt:

> *"All looks good, let's build the database design doc."*

---

## Wedding-Centric Database Model and Entity Relationships

The entire **Make My Marriage** database is designed around one central parent entity: **the Wedding**.

Whenever a primary user creates a wedding, the system generates a unique **`wedding_id`**. Almost every other collection in MongoDB stores this `wedding_id` so the application always knows exactly which wedding a record belongs to, while specialized IDs (**`event_id`**, **`guest_id`**, **`vendor_id`**, and **`user_id`**) stitch relationships across collections.

```mermaid
erDiagram
    WEDDINGS ||--o{ WEDDING_MEMBERS : "grants roles via"
    USERS ||--o{ WEDDING_MEMBERS : "participates as"
    WEDDINGS ||--o{ EVENTS : "organizes"
    WEDDINGS ||--o{ GUESTS : "stores once"
    GUESTS ||--o{ EVENT_ATTENDANCE : "invited via"
    EVENTS ||--o{ EVENT_ATTENDANCE : "tracks RSVP"
    WEDDINGS ||--o{ VENDORS : "registers once"
    VENDORS ||--o{ VENDOR_EVENT_LINKS : "attached via"
    EVENTS ||--o{ VENDOR_EVENT_LINKS : "assigned to"
    WEDDINGS ||--o{ TASKS_SHOPPING_EXPENSES : "tracks"
    EVENTS |o--o{ TASKS_SHOPPING_EXPENSES : "optional event_id"
    WEDDINGS ||--o{ PHOTOS_DOCUMENTS : "stores GCS metadata"
    EVENTS |o--o{ PHOTOS_DOCUMENTS : "optional event_id"
    WEDDINGS ||--o{ INVITATIONS_PUBLIC_LINKS : "creates"

    WEDDINGS {
        string wedding_id PK
    }
    USERS {
        string user_id PK
    }
    WEDDING_MEMBERS {
        string wedding_id FK
        string user_id FK
        string role "Admin | Manager | Member"
    }
    EVENTS {
        string event_id PK
        string wedding_id FK
    }
    GUESTS {
        string guest_id PK
        string wedding_id FK
        boolean is_deleted
    }
    EVENT_ATTENDANCE {
        string wedding_id FK
        string event_id FK
        string guest_id FK
        string rsvp_status
    }
    VENDORS {
        string vendor_id PK
        string wedding_id FK
    }
    VENDOR_EVENT_LINKS {
        string wedding_id FK
        string vendor_id FK
        string event_id FK
    }
    TASKS_SHOPPING_EXPENSES {
        string wedding_id FK
        string event_id "FK (Optional)"
    }
    PHOTOS_DOCUMENTS {
        string wedding_id FK
        string event_id "FK (Optional)"
        string gcs_file_path
    }
    INVITATIONS_PUBLIC_LINKS {
        string wedding_id FK
        string guest_id "FK (Where Required)"
        string event_id "FK (Where Required)"
    }
```

### Complete Collection and Key Connector Reference

| Collection / Domain | Connecting Keys | Relationship & Role in the System |
| :--- | :--- | :--- |
| **`weddings`** *(Main Parent)* | `wedding_id` | Root record representing a single Indian wedding; owns all downstream data. |
| **`users`** | `user_id` | Registered Google OAuth accounts for organizers and family members. |
| **`wedding_members`** | `wedding_id`, `user_id` | Connects users to a wedding and stores their access role (**Admin**, **Manager**, or **Member**). |
| **`events`** | `event_id`, `wedding_id` | Stores default events (Haldi, Mehndi, Sangeet, Wedding, Reception) and custom Admin events. |
| **`guests`** | `guest_id`, `wedding_id` | Central single source of truth for every guest invited to the wedding (stored once, never duplicated). |
| **`event_attendance`** | `wedding_id`, `event_id`, `guest_id` | Maps an existing guest to a specific event and tracks their individual **RSVP / attendance status**. |
| **`vendors`** | `vendor_id`, `wedding_id` | Stores each hired or shortlisted vendor once per wedding. |
| **`vendor_event_links`** | `wedding_id`, `vendor_id`, `event_id` | Connects a single wedding vendor (e.g., photographer or caterer) to one or multiple events. |
| **`tasks`, `shopping_items`, `expenses`** | `wedding_id`, optional `event_id` | Belong to the overall wedding and can optionally attach to a specific event. |
| **`photos`, `documents`** | `wedding_id`, optional `event_id` | Stores only **GCS file paths and metadata** in MongoDB; raw binaries live in Google Cloud Storage. |
| **`invitations`, `rsvp_responses`, `public_links`** | `wedding_id`, optional `guest_id` / `event_id` | Links digital cards, RSVP tracking, and shareable public/gallery URLs to the wedding and target guest or event. |

---

## Four Core Data Modeling Patterns in Make My Marriage

Even in a NoSQL database like **MongoDB**, clean relational thinking prevents messy bugs later:

1. **Root Tenant Isolation (`wedding_id` Everywhere):** Tagging every child collection with `wedding_id` guarantees fast wedding-scoped queries and prevents data from ever leaking across two different weddings.
2. **Junction Collections to Eliminate Duplication:**
   * Instead of creating duplicate guest rows when someone is invited to Haldi, Sangeet, *and* Reception, we store the person once in **`guests`** and link them via **`event_attendance`**.
   * Instead of duplicating a caterer or photographer across multiple events, we store them once in **`vendors`** and map them via **`vendor_event_links`**.
   * Instead of embedding messy role arrays, we connect accounts via **`wedding_members`**.
3. **Optional Event Scoping (`event_id` Nullable):** Some items are wedding-wide (e.g., *buying the wedding lehenga* or *overall venue deposit*), while others are event-specific (e.g., *Haldi marigold decor* or *Sangeet DJ*). Making `event_id` optional on tasks, expenses, shopping items, photos, and documents cleanly supports both cases.
4. **Metadata-Only Media References:** MongoDB never stores heavy image or PDF payloads—only the **GCS file path** and descriptive metadata, keeping database queries lightweight and cheap.

---

## Application-Layer Integrity: FastAPI vs. MongoDB Responsibilities

Because MongoDB is a document database and does not enforce strict SQL-style foreign key constraints automatically out of the box, responsibility is cleanly split across two layers:

| Layer | Core Responsibility |
| :--- | :--- |
| **MongoDB Atlas** | Persists the actual structured JSON/BSON documents, IDs (`wedding_id`, `event_id`, `guest_id`, `vendor_id`, `user_id`), and media metadata/file paths. |
| **FastAPI (Backend)** | Enforces business rules, validates that referenced IDs exist and belong to the same `wedding_id`, manages cross-collection relationships, and checks `wedding_members` role permissions (**Admin / Manager / Member**) on every request. |

---

## Soft Delete vs. Hard Delete in Database Design

One of the most important real-world database design decisions is how your system handles deletion requests.

```mermaid
flowchart TD
    REQ["User / Admin Triggers Delete"] --> CHOICE{"Deletion Strategy"}

    CHOICE -->|"Hard Delete"| HD1["Permanently Erases Document<br/>from MongoDB"]
    HD1 --> HD2["Example: Cancel 'Bridal Shower' Event"]
    HD2 --> HD3["Event + All Linked Guest RSVPs<br/>Gone Forever (Unrecoverable)"]

    CHOICE -->|"Soft Delete"| SD1["Updates Status Flag<br/>(is_deleted: true)"]
    SD1 --> SD2["Example: Guest 'John Doe'<br/>Cancels Attendance"]
    SD2 --> SD3["Hidden from Active Guest List<br/>History & Links Intact → Easy Restore"]

    style REQ fill:#1e293b,stroke:#475569,color:#ffffff
    style HD1 fill:#b91c1c,stroke:#7f1d1d,color:#ffffff
    style HD3 fill:#dc2626,stroke:#7f1d1d,color:#ffffff
    style SD1 fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style SD3 fill:#16a34a,stroke:#14532d,color:#ffffff
```

### Real-World Wedding Scenarios
* **Why Hard Delete Hurts ("Bridal Shower" Example):** Suppose a couple cancels a *"Bridal Shower"* event and the backend runs a **hard delete**. The event document and all attached guest RSVPs are wiped permanently—if the family changes its mind or needs historical records, the data cannot be recovered.
* **Why Soft Delete Protects You ("John Doe" Example):** Suppose guest *"John Doe"* cancels his attendance and the backend applies a **soft delete** by setting **`is_deleted: true`**. His record disappears from the active guest list, yet remains safely preserved in the database:
  * If John changes his mind a week later, the wedding planner can **restore his RSVP instantly**.
  * Database history stays intact without breaking relational links between `events`, `guests`, and `event_attendance`.

### Side-by-Side Comparison

| Dimension | Hard Delete | Soft Delete (`is_deleted: true`) |
| :--- | :--- | :--- |
| **Database Action** | Permanently removes the record from disk/collection. | Keeps the record and flips a boolean/timestamp flag (`is_deleted: true`). |
| **Data Recovery** | Impossible (unless restoring from full DB backups). | Trivial—flip `is_deleted` back to `false`. |
| **Link Integrity** | High risk of orphaned references or cascading data loss. | Preserves historical references across events, RSVPs, and expenses. |
| **Query Complexity** | Standard queries. | Every active read query must filter out `is_deleted: true`. |
| **Storage Cost** | Frees storage space immediately. | Retains data in the database, increasing storage footprint over time. |

> [!WARNING]
> **Balance Safety With Cloud Storage Cost:** As a general engineering rule, **avoid hard deleting core user data**—it is risky development practice. However, remember that every retained record still consumes storage you pay your cloud provider for. Ultimately, decide thoughtfully *which* entities require soft deletes (critical wedding data, guests, expenses, events) and *which* temporary or low-value records can safely be hard deleted or purged later.

---

## Generating the API Design Document Using AI

Once the database collections, IDs, and relationships are clear, generating the API contract takes one focused prompt in the same AI thread so every endpoint aligns directly with your schema:

> *"This Looks really good, lets make a API design document now"*

**Deliverable Produced:** `Make_My_Marriage_API_Design` (PDF) — defining the REST endpoints, request/response structures, route parameters (using `wedding_id`, `event_id`, `guest_id`, `vendor_id`), authentication rules, and signed-URL upload routes that bridge Next.js and FastAPI.

---

## Specification-Driven Development (SDD)

Everything completed across Episodes 2, 4, and 5 follows an industry-grade workflow called **Specification-Driven Development (SDD)**:

> **Specification-Driven Development (SDD):** A software engineering methodology where you **clearly define all product requirements and technical specifications upfront**, and then use those written specifications as the authoritative blueprint to guide implementation.

In the AI coding era, **SDD is a massive force multiplier**. When you drop these four specifications directly into your AI code editor later (Episode 7), the coding agent does not guess your routes, schema fields, or role rules—it builds strictly against your verified blueprints.

```mermaid
flowchart LR
    D1["1. PRD<br/>What & Why<br/>(Episode 2)"] --> D2["2. System Design<br/>Architecture & Stack<br/>(Episode 4)"]
    D2 --> D3["3. Database Design<br/>Collections & Keys<br/>(Episode 5)"]
    D3 --> D4["4. API Design<br/>Endpoints & Contracts<br/>(Episode 5)"]
    D4 --> NEXT["UI/UX Design &<br/>AI Code Scaffolding<br/>(Episodes 6 & 7)"]

    style D1 fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style D2 fill:#4f46e5,stroke:#312e81,color:#ffffff
    style D3 fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style D4 fill:#0d9488,stroke:#134e4a,color:#ffffff
    style NEXT fill:#16a34a,stroke:#14532d,color:#ffffff
```

### Complete SDD Artifact Stack So Far

| # | Document | File Reference | Question It Answers |
| :---: | :--- | :--- | :--- |
| **1** | **Product Requirements Document** | `Make My Marriage PRD` | *What features are we building, for whom, and why?* |
| **2** | **System Design Architecture** | `Make My Marriage System Design` | *What tech stack, cloud services, security flows, and integrations power the app?* |
| **3** | **Database Design Document (DDD)** | `Make_My_Marriage_Database_Design` | *How are collections, parent/child IDs, junction tables, and delete rules structured?* |
| **4** | **API Design Document** | `Make_My_Marriage_API_Design` | *What exact endpoints, payloads, and permissions connect the frontend to the backend?* |

---

## Season 2 Episode 5 Action Checklist

- [ ] Inside your existing AI planning thread (containing your PRD and System Design), generate your **V1 Database Design Document (`DDD`)**.
- [ ] Trace every collection back to your root parent ID (`wedding_id`) and verify there is **zero unnecessary duplication** (use junction collections like `wedding_members`, `event_attendance`, and `vendor_event_links`).
- [ ] Confirm that binary media files (**photos and documents**) are mapped to object storage (**GCS**) while MongoDB holds only metadata and file paths.
- [ ] Define your **Soft Delete (`is_deleted`) vs. Hard Delete** policy per collection, balancing recoverability and link integrity against database storage costs.
- [ ] Prompt your AI to generate the **API Design Document** aligned directly with your DDD and export both PDFs.
- [ ] Get ready for **Season 2, Episode 6**, where we shift from backend blueprints to visual design with **UI & UX Design Using AI (Google Stitch & `DESIGN.md`)**.

---

<div align="center">
  <sub>Notes by <b>Manikant Mishra</b> · Updated 27 Dec, 2026 · Namaste AI Series (Season 2)</sub>
</div>
