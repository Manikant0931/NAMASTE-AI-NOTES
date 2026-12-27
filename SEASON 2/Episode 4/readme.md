<div align="center">

# Namaste AI Notes — Season 2, Episode 4: System Design Architecture Documentation Using AI

**By Manikant Mishra** · 27 Dec, 2026 · 10 min read

![Author](https://img.shields.io/badge/Author-Manikant%20Mishra-informational?style=for-the-badge)
![Date](https://img.shields.io/badge/Updated-27%20Dec%2C%202026-lightgrey?style=for-the-badge)
![Series](https://img.shields.io/badge/Series-Namaste%20AI-blueviolet?style=for-the-badge)
![Season](https://img.shields.io/badge/Season%2002-Episode%2004-blue?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-System%20Design%20%7C%20Modular%20Monolith%20%7C%20Signed%20URLs%20%7C%20Cloud%20Architecture-success?style=for-the-badge)

</div>

---

## Table of Contents
1. [The Role Shift: From Project Manager to Engineering Lead](#the-role-shift-from-project-manager-to-engineering-lead)
2. [How to Prompt AI for System Design (and Reverse Prompting)](#how-to-prompt-ai-for-system-design-and-reverse-prompting)
3. [Modular Monolith Architecture and Core Data Flows](#modular-monolith-architecture-and-core-data-flows)
4. [Tech Stack and Architectural Decisions Deep Dive](#tech-stack-and-architectural-decisions-deep-dive)
5. [Media Storage and Security: Why Images Never Live in MongoDB](#media-storage-and-security-why-images-never-live-in-mongodb)
6. [Scalability Brainstorming: Mass Email and MVP Restraint](#scalability-brainstorming-mass-email-and-mvp-restraint)
7. [Complete Module-by-Module System Design (Make My Marriage)](#complete-module-by-module-system-design-make-my-marriage)
8. [Deployment Baseline and Cloud Migration Roadmap](#deployment-baseline-and-cloud-migration-roadmap)
9. [Season 2 Episode 4 Action Checklist](#season-2-episode-4-action-checklist)

---

## The Role Shift: From Project Manager to Engineering Lead

Everything completed up through Episode 2—**Ideation → Feature Brainstorming → Feature Filtering → PRD**—mirrors the responsibilities of a **Project / Product Manager**.

With the PRD finalized, the blueprint is formally handed off to the **Engineering Team**. You now step into the role of **Tech Lead / Systems Architect**:
* You remain the **supervisor** directing AI rather than blindly accepting outputs.
* Every single feature listed in the PRD must now be mapped to **who** interacts with it and **what** technology, service, or data flow makes it work.
* You evaluate trade-offs across **cost, security, performance, and simplicity** before writing a single line of application code.

> [!IMPORTANT]
> **The Golden Rule of AI Engineering:** *"The more time you spend discussing and designing with AI upfront, the less time you will spend debugging your project later."*

---

## How to Prompt AI for System Design (and Reverse Prompting)

When moving from a PRD to System Architecture, you have two powerful ways to collaborate with your LLM (ChatGPT, Claude, Gemini, etc.):

### 1. Provide Explicit Tech Preferences Upfront
When you already know your preferred stack or constraints, state them directly so the architecture aligns with your goals from the first draft:

> *"PRD looks good to me. Let's develop a system design architecture diagram for me, and let me provide our preferences. I want a monolithic app. Use Next.js for frontend, for DB use MongoDB, and in backend we will use FastAPI + MongoDB. For image storage, we will use S3."*

### 2. Use Reverse Prompting When Unsure
If you are undecided about frameworks, cloud storage, queues, or hosting, flip the script: **ask the AI to interview you**.
* Tell your LLM: *"Ask me clarifying questions about scale, budget, team skills, and security so we can finalize the best tech stack and architecture together."*
* Interrogate every output: ask *where files will live*, *where the backend will reside*, and *how each service communicates* until you understand every box and arrow in the diagram.

```mermaid
flowchart LR
    A["Finalized PRD<br/>(PM Handoff)"] --> B["Share Preferences OR<br/>Ask AI to Interview You"]
    B --> C["Generate V1 System<br/>Architecture Diagram"]
    C --> D["Challenge Every Feature<br/>(Storage, Security, Email, Hosting)"]
    D --> E{"Everything Clear<br/>& Justified?"}
    E -- "Refine with Follow-Up Prompts" --> C
    E -- "Yes" --> F["System Design Baseline<br/>(PDF + Diagram Ready)"]

    style A fill:#1e293b,stroke:#475569,color:#ffffff
    style B fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style C fill:#4f46e5,stroke:#312e81,color:#ffffff
    style D fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style F fill:#16a34a,stroke:#14532d,color:#ffffff
```

> [!TIP]
> **Architecture Is Iterative, Not Carved in Stone:** Even if AI generates a solid diagram in one shot, treat it as **Baseline V1**. Your initial preference (like AWS S3) may naturally evolve during discussion (such as switching to Google Cloud Storage) based on cost, ecosystem fit, or practical needs. Focus on understanding the reasoning rather than copying someone else's diagram.

---

## Modular Monolith Architecture and Core Data Flows

For **Make My Marriage**, we intentionally choose a **Modular Monolithic Architecture** rather than jumping prematurely into complex microservices:
* **Single Deployable Environment:** Next.js and FastAPI operate cleanly together without distributed-systems overhead during early development.
* **Clear Internal Module Boundaries:** Domains (Auth, Weddings, Events, Guests, Expenses, Vendors, Invitations, Gallery, Documents) are cleanly separated inside the codebase so any high-traffic module can be extracted into an independent service later if the product scales.

```mermaid
flowchart TD
    subgraph Clients["Client Layer"]
        U1["Admin / Manager / Member<br/>(Google OAuth Login)"]
        U2["Wedding Guests & Visitors<br/>(No Login Required / QR Upload)"]
    end

    subgraph App["Modular Monolithic Application Environment"]
        FE["Frontend: Next.js<br/>Landing Page, Ashu's Demo,<br/>Dashboard, Public Wedding Sites,<br/>Initial Image Processing"]
        BE["Backend / API: FastAPI (Python)<br/>Modular Domains: Auth, Events, Guests,<br/>Tasks, Shopping, Expenses, Vendors,<br/>Invitations, Gallery, Signed URL Issuer"]
    end

    subgraph Data["Managed Data & Media Layer"]
        DB[("MongoDB Atlas<br/>Application Data &<br/>File Metadata / URLs")]
        GCS[("Google Cloud Storage (GCS)<br/>Photos, Contracts,<br/>Receipts & Documents")]
        CDN["Google Cloud CDN<br/>(Optional Later at Scale)"]
    end

    subgraph External["External Integrations"]
        OAUTH["Google OAuth<br/>(Organizer Login)"]
        MAPS["Google Maps / Places API<br/>(Nearby Vendor Discovery)"]
        YT["YouTube Live<br/>(Event Stream URLs)"]
        RESEND["Resend API<br/>(Transactional Emails)"]
    end

    U1 --> FE
    U2 --> FE
    FE <-->|"REST APIs"| BE
    BE <-->|"Read / Write App Data"| DB
    BE -->|"1. Issue Expiring Signed URL"| FE
    FE -.->|"2. Direct Secure Upload"| GCS
    GCS -->|"Fast Gallery Delivery"| CDN
    CDN --> FE

    BE <--> OAUTH
    BE <--> MAPS
    BE --> RESEND
    FE --> YT

    style FE fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style BE fill:#4f46e5,stroke:#312e81,color:#ffffff
    style DB fill:#16a34a,stroke:#14532d,color:#ffffff
    style GCS fill:#0d9488,stroke:#134e4a,color:#ffffff
    style CDN fill:#0d9488,stroke:#134e4a,color:#ffffff
    style OAUTH fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style MAPS fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style YT fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style RESEND fill:#7c3aed,stroke:#4c1d95,color:#ffffff
```

**Three Core Architectural Flows to Remember:**
1. **Main Application Flow:** `Next.js → FastAPI → MongoDB Atlas`
2. **Secure Media Upload Flow:** `Client → FastAPI (generates Signed URL) → Direct Upload to GCS` *(with optional Google Cloud CDN for fast gallery reads)*
3. **External Integrations:** `Google OAuth` (auth), `Google Maps / Places` (vendor discovery), `YouTube` (live streams), and `Resend` (emails).

---

## Tech Stack and Architectural Decisions Deep Dive

| Layer | Chosen Technology | Key Role & Engineering Rationale |
| :--- | :--- | :--- |
| **Architecture Style** | **Modular Monolith** | Fast to build, debug, and deploy as a single unit while keeping strict domain boundaries for future extraction. |
| **Frontend** | **Next.js** | Powers the SaaS landing page, interactive demo, Organizer Dashboard, auto-generated public wedding sites, and initial image processing. |
| **Backend / API** | **FastAPI (Python)** | High-performance API layer handling business logic, role permissions, external integrations, and signed URL generation. |
| **Database** | **MongoDB Atlas (Free Tier)** | Managed NoSQL document database storing wedding entities, guests, events, expenses, and media metadata/URLs (never raw image binaries). |
| **Media & Document Storage** | **Google Cloud Storage (GCS)** *(evolved from initial S3 idea)* | Durable object storage for event photos, vendor contracts, bills, and receipts. Alternatives include AWS S3 + CloudFront. |
| **Media Delivery (Scale)** | **Google Cloud CDN** *(Phase 2)* | Deferred until traffic scales; initially Next.js handles image optimization to keep MVP lean. |
| **Authentication** | **Google OAuth** | Frictionless sign-in for Admins, Managers, and Members; guests bypass login completely. |
| **Vendor Discovery** | **Google Maps / Places API** | Enables searching real nearby photographers, caterers, decorators, tent houses, and hotels. |
| **Email Service** | **Resend API** | Developer-friendly transactional email provider offering **100 free emails/day**; WhatsApp and SMS are mocked initially. |
| **Live Streaming** | **YouTube Live** | Stores per-event YouTube Live URLs and embeds/displays them directly on the public wedding site—zero custom video infrastructure needed. |
| **Deployment** | **Vercel / Netlify → AWS EC2** | Start fast on managed PaaS (e.g., Vercel or single monolithic environment), then learn real cloud migration by moving to **AWS** later. |

> [!NOTE]
> **Watch for Stack Consistency During Design:** In the notes, **Mongoose** was initially considered for querying MongoDB alongside a **FastAPI (Python)** backend. In practice, Mongoose is a Node.js ODM—when building with Python + FastAPI, you swap to a Python MongoDB driver/ODM (such as `Motor`, `PyMongo`, or `Beanie`), or switch the backend to Node.js/Express if using Mongoose. Catching these mismatches during architecture review is exactly why engineers must verify AI choices actively!

---

## Media Storage and Security: Why Images Never Live in MongoDB

### 1. Database vs. Object Storage Separation
A common beginner mistake is storing physical image files directly inside the database. Think of it the same way developers separate code and heavy assets:
* **MongoDB Atlas** = *like GitHub for structured records* → stores lightweight JSON documents, metadata, and **URLs/file paths** pointing to images.
* **Google Cloud Storage (GCS) / AWS S3** = *like Google Drive for binary blobs* → stores the actual high-resolution wedding photos, vendor contracts, and PDF receipts.

### 2. Solving Guest Photo Uploads Without Getting Spammed
In **Make My Marriage**, guests can scan a QR code and upload wedding photos **without creating an account**. That raises a critical security question:

> **Can we expose a permanent public upload URL directly to our storage bucket or database?**
> **No.** An open public upload endpoint invites bots and malicious users to spam gigabytes of junk files and overwhelm both your storage bill and database.

**The Production Solution — Expiring Token-Based Signed (Presigned) URLs:**
1. The guest or organizer requests permission to upload a photo via a valid wedding/QR session.
2. **FastAPI** validates the request and generates a **time-limited, token-based Signed URL** for Google Cloud Storage.
3. The browser uploads the image **directly to GCS** using that temporary URL (keeping heavy binary traffic off the FastAPI server).
4. Once the timer expires, the URL becomes completely useless.
5. Only the resulting **GCS file path and metadata** are saved in MongoDB Atlas.

```mermaid
sequenceDiagram
    actor Guest as Guest / Member (QR Page)
    participant FE as Next.js Frontend
    participant BE as FastAPI Backend
    participant GCS as Google Cloud Storage
    participant DB as MongoDB Atlas

    Guest->>FE: Selects wedding photo to upload
    FE->>BE: Request upload permission (event_id, file metadata)
    BE->>BE: Validate QR/wedding token & rules
    BE-->>FE: Return expiring Signed / Presigned URL (short TTL)
    FE->>GCS: Direct PUT upload using Signed URL
    GCS-->>FE: 200 OK (Upload Complete)
    FE->>BE: Confirm upload (file path + metadata)
    BE->>DB: Save photo metadata & GCS path (NOT raw image bytes)
    DB-->>BE: Saved
    BE-->>FE: Photo added to Event Album
```

---

## Scalability Brainstorming: Mass Email and MVP Restraint

System design is also about knowing **what NOT to over-engineer on Day 1** while still understanding how production systems scale.

Consider sending digital wedding invitations via **Resend API** (which provides **100 emails/day** on its free tier):

> **Architectural Thought Experiment:** *What happens if a wedding needs to email 1,000 guests at once? Should your backend loop through and fire 1,000 synchronous API calls in a single request?*

* **Why Naive Loops Fail:** Firing 1,000 API calls at once causes request timeouts, hits API rate limits immediately, blocks backend workers, and leaves partial failures unrecoverable.
* **How Real Mass Email Systems Work:** Production bulk email relies on **message queues / background workers**, **batching**, **rate-limit throttling**, **retries with dead-letter queues**, and dedicated bulk email providers.
* **Our MVP Decision:** Keep it simple and focused. Initially **mock Email, WhatsApp, and SMS** broadcast flows, use **Resend** for lightweight real transactional emails (such as organizer invites), and revisit bulk email queues only when real volume demands it.

> [!TIP]
> **Stay Curious About Scale:** Whenever a seemingly simple feature ("send invites to everyone") hits a real-world limit ("1,000 guests at once"), pause and ask your AI assistant *how high-scale systems solve it*—even if you deliberately choose a simpler MVP implementation today.

---

## Complete Module-by-Module System Design (Make My Marriage)

### Role-Based Access & Multi-User Model
| Role | Auth Method | Capabilities |
| :--- | :--- | :--- |
| **Admin** *(Bride / Groom)* | Google OAuth | Owns the wedding (`1 account → 1 wedding`), invites family members via email link, assigns roles, creates custom events, manages all modules & gallery sharing. |
| **Manager / Member** *(e.g., sibling Rahul)* | Google OAuth *(via invite link)* | Collaborates on the shared wedding dashboard, tasks, guests, vendors, expenses, and media according to assigned role permissions. |
| **Guest / Public Visitor** | **No Login Required** | Views auto-generated public wedding website, submits RSVP, watches YouTube Live embed, uploads photos via QR code, and views shared gallery links. |

### Functional Module Breakdown
| Module | Core System Behavior & Data Responsibilities |
| :--- | :--- |
| **Wedding Dashboard** | Central command center summarizing wedding countdown, events, guest counts, RSVP status, tasks, shopping progress, expenses, vendors, and recent activity. |
| **Events Module** | Pre-populated with default Indian wedding events (**Haldi, Mehndi, Sangeet, Wedding, Reception**) plus custom Admin events. Each event scopes its own guests, tasks, expenses, vendors, photos, and YouTube Live link. |
| **Guest Management** | Maintains **one central guest collection** per wedding, linked to individual events through event-wise attendance and RSVP mapping (avoiding duplicate guest entries). |
| **Tasks vs. Shopping** | Cleanly separated into two dedicated modules: **Tasks** track wedding responsibilities and activities; **Shopping** independently tracks items to purchase and their buying status. |
| **Expenses & Budget** | Tracks total wedding budget, event-wise expenses, vendor payments, and uploaded payment receipts. |
| **Vendor Discovery & Management** | Split into two workflows: (1) **Discovery** powered by **Google Maps / Places APIs**, and (2) **Wedding Vendor Management** attaching chosen vendors to events with quotes, payments, contracts, and contact details. |
| **Digital Invitations** | Pre-built digital invitation templates with shareable links and QR codes. Email, WhatsApp, and SMS delivery are mocked initially; real emails use **Resend**. |
| **Public Wedding Website** | Automatically generated from live wedding data—displaying couple details, countdown timer, event itinerary, venue info, RSVP form, photo gallery, and live stream. |
| **Photo Gallery & QR Uploads** | Event-based albums stored in **GCS**. Galleries are **private by default** until a shareable link is generated. Guests upload without login using QR-triggered signed URLs. |
| **Live Stream** | Stores per-event **YouTube Live URLs** and renders them directly on the public wedding website. |
| **Documents Vault** | Stores vendor contracts, receipts, bills, and booking PDFs securely in **GCS** with metadata in MongoDB. |
| **Landing Page & Demo** | Public SaaS landing page paired with a fully populated **"Ashu's Marriage"** interactive demo wedding so visitors can explore every feature immediately. |

---

## Deployment Baseline and Cloud Migration Roadmap

Just like databases and storage, hosting starts lean and evolves with learning goals:

| Phase | Target Infrastructure | Purpose |
| :--- | :--- | :--- |
| **Phase 1: Initial Launch** | **Vercel / Netlify** *(or single monolithic cloud environment)* + **MongoDB Atlas** + **GCS** | Zero-friction deployment to get the Next.js + FastAPI monolith live quickly and validate real users. |
| **Phase 2: Cloud Migration** | **Amazon EC2 (AWS)** + Managed DB & Object Storage | Hands-on migration from Vercel to AWS to master real-world server provisioning, reverse proxies, and cloud operations. |

> **What is an Amazon EC2 Instance?**
> An **Amazon EC2 (Elastic Compute Cloud) instance** is a virtual server in the Amazon Web Services (AWS) cloud that lets you configure, run, and scale your own applications on demand.

**Deliverable Produced in This Episode:**
* `Make My Marriage System Design` — Complete System Design Architecture PDF and Architecture Diagram (baseline input for **Database Design** and **API Design**).

---

## Season 2 Episode 4 Action Checklist

- [ ] Hand your finalized **PRD** from Episode 2 into your AI assistant and prompt it to design your **System Architecture Diagram**.
- [ ] Practice **reverse prompting**: ask the AI to ask *you* clarifying questions about scale, cost, security, and hosting before locking down the stack.
- [ ] Verify that your architecture separates **application data (MongoDB Atlas)** from **binary media files (GCS / S3)** using **expiring Signed URLs** for guest uploads.
- [ ] Audit every external integration in your system (**Google OAuth, Maps/Places, YouTube, Resend**) and explicitly mark which channels stay mocked for MVP.
- [ ] Export and review your **System Design Architecture PDF & Diagram**, ensuring you can explain every arrow and component in plain words.
- [ ] Prepare for **Season 2, Episode 5**, where we translate this architecture into formal **Database Design (DDD)** and **API Design Documentation**.

---

<div align="center">
  <sub>Notes by <b>Manikant Mishra</b> · Updated 27 Dec, 2026 · Namaste AI Series (Season 2)</sub>
</div>
