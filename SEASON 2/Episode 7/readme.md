<div align="center">

# Namaste AI Notes — Season 2, Episode 7: Building the Project Scaffold Using AI

**By Manikant Mishra** · 27 Dec, 2026 · 9 min read

![Author](https://img.shields.io/badge/Author-Manikant%20Mishra-informational?style=for-the-badge)
![Date](https://img.shields.io/badge/Updated-27%20Dec%2C%202026-lightgrey?style=for-the-badge)
![Series](https://img.shields.io/badge/Series-Namaste%20AI-blueviolet?style=for-the-badge)
![Season](https://img.shields.io/badge/Season%2002-Episode%2007-blue?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-Scaffolding%20%7C%20Git%20%26%20GitHub%20%7C%20Cursor%20%7C%20Maker--Checker-success?style=for-the-badge)

</div>

---

## Table of Contents
1. [Transitioning From Blueprints to Code](#transitioning-from-blueprints-to-code)
2. [Step 0: Local Environment, AI IDE, and Git/GitHub Setup](#step-0-local-environment-ai-ide-and-gitgithub-setup)
3. [Organizing the SDD docs Folder in Your Repository](#organizing-the-sdd-docs-folder-in-your-repository)
4. [What Is Scaffolding (and Why We Never Build Everything at Once)?](#what-is-scaffolding-and-why-we-never-build-everything-at-once)
5. [The Two-Pass AI Scaffolding Workflow (Read First, Build Second)](#the-two-pass-ai-scaffolding-workflow-read-first-build-second)
6. [Real-World AI Pitfall: Binary PDF Extraction Failures](#real-world-ai-pitfall-binary-pdf-extraction-failures)
7. [Standard Project Folder Structure and First Localhost Run](#standard-project-folder-structure-and-first-localhost-run)
8. [The Maker-Checker Governance Pattern in AI Coding](#the-maker-checker-governance-pattern-in-ai-coding)
9. [Pushing to GitHub, Dual-Backend Vision, and Next Steps](#pushing-to-github-dual-backend-vision-and-next-steps)
10. [Season 2 Episode 7 Action Checklist](#season-2-episode-7-action-checklist)

---

## Transitioning From Blueprints to Code

Up through Episode 6, we built our complete pre-development foundation—four technical specification documents plus AI-designed UI screens covering our **SaaS landing page**, **dedicated wedding landing page**, and **wedding dashboard** (with auth pages coming next).

In Episode 7, we finally open our **AI code editor**, wire up version control with **Git and GitHub**, feed our specifications into the repository, and command the AI to generate a clean, runnable **project scaffold** on `localhost`.

```mermaid
flowchart LR
    P1["UI Screens &<br/>4 SDD Docs Ready"] --> P2["Step 0: Git, GitHub<br/>& AI IDE Setup"]
    P2 --> P3["Place Specs in<br/>docs/ Folder"]
    P3 --> P4["Pass 1: AI Reads Docs<br/>& Plans Folder Tree"]
    P4 --> P5["Pass 2: AI Generates<br/>Runnable Scaffold"]
    P5 --> P6["Verify on Localhost<br/>& Push to GitHub"]

    style P1 fill:#475569,stroke:#1e293b,color:#ffffff
    style P2 fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style P3 fill:#4f46e5,stroke:#312e81,color:#ffffff
    style P4 fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style P5 fill:#0d9488,stroke:#134e4a,color:#ffffff
    style P6 fill:#16a34a,stroke:#14532d,color:#ffffff
```

---

## Step 0: Local Environment, AI IDE, and Git/GitHub Setup

Before asking AI to generate a single file, establish a clean local developer workspace linked to remote version control.

### Local Prerequisites & Editor Choices
| Component | Requirement / Options | Role in Development |
| :--- | :--- | :--- |
| **Runtime** | **Node.js** | Required locally to run frontend tooling (Next.js) and any Node.js backend services. |
| **Version Control** | **Git** | Tracks every local code change, manages history, and syncs commits to a remote repository. |
| **Code Hosting** | **GitHub** *(alternatives: Bitbucket, GitLab)* | Hosts the remote repository (`Easy Marriage Planner`) so code is backed up, visible, and open to collaboration. |
| **AI Code Editor** | **Cursor** *(instructor's starting IDE)* or **VS Code + Codex Extension** *(or any AI IDE)* | Reads repository specs directly, proposes architecture, and scaffolds code locally. |

### The 6-Step Workspace Initialization Flow
1. **Install your editor:** Set up **VS Code** or a dedicated AI-native editor like **Cursor**.
2. **Enable your AI coding agent:** Install the required extension (such as **Codex** for VS Code), or use the built-in agent inside your AI editor directly.
3. **Create a GitHub account:** Sign up if you do not already have one.
4. **Initialize a new repository:** Create a remote repository on GitHub (e.g., `Easy Marriage Planner`).
5. **Link local to remote via Git:** Clone the repo locally (or initialize locally and add the remote origin).
6. **Open the repo in your IDE:** Launch the cloned folder inside your AI editor so every file edit is tracked by Git.

> [!TIP]
> **Stuck on Git Setup?** You do not have to wrestle with Git commands manually—if you already have an AI code editor installed, you can ask the editor's AI assistant to walk you through or run the Git initialization and remote setup steps for you.

---

## Organizing the SDD docs Folder in Your Repository

Because we followed **Specification-Driven Development (SDD)** across Episodes 2, 4, and 5, our coding agent does not have to guess what we are building. Create a dedicated **`docs/`** folder inside your repository root and place all four blueprint documents inside it:

| File Inside `docs/` | Source Episode | What the AI Coding Agent Extracts From It |
| :--- | :---: | :--- |
| `Make My Marriage PRD` | Episode 2 | Product scope, user roles, core features, and user workflows |
| `Make My Marriage System Design` | Episode 4 | Modular monolith layout, Next.js + FastAPI + MongoDB Atlas + GCS stack, integrations |
| `Make_My_Marriage_Database_Design` | Episode 5 | Wedding-centric collections, connecting IDs, junction collections, soft-delete rules |
| `Make_My_Marriage_API_Design` | Episode 5 | REST endpoints, request/response contracts, auth, and signed-URL upload flows |

With GitHub linked and `docs/` populated inside the repo, the IDE has full architectural context in one place.

---

## What Is Scaffolding (and Why We Never Build Everything at Once)?

### Definition
In software engineering, **scaffolding** is an automated technique that rapidly generates the **basic project skeleton, directory layout, configuration files, and minimal starter boilerplate** for a new application or feature.

> **The Construction Analogy:** Just like physical metal scaffolding supports a building while workers construct its walls and floors, **software scaffolding** supports a developer by automating boring, repetitive setup work so you can focus immediately on real features.

### Why You Must Scaffold Before Building Features
* **Avoids One-Shot Chaos:** Asking an AI agent to *"build the entire Make My Marriage SaaS in one prompt"* overwhelms context windows, creates tangled dependencies, and produces brittle code that is painful to debug.
* **Establishes Clean Boundaries Early:** Scaffolding locks down where `frontend/`, `backend/`, environment variables, Docker config, and `docs/` live before business logic starts growing.
* **Proves the Pipeline Works:** Getting a minimal dummy application booting on `localhost` validates your runtime, dependencies, and repo structure on Day 1.

---

## The Two-Pass AI Scaffolding Workflow (Read First, Build Second)

Instead of blindly commanding your IDE to start writing code, combine **ChatGPT (as Prompt Architect)** with a disciplined **two-pass workflow inside your AI IDE**:

```mermaid
flowchart TD
    A["1. Upload All 4 Docs to ChatGPT<br/>Ask it to craft a Lead Architect<br/>scaffolding prompt for your IDE"] --> B["2. Pass 1 in AI IDE (Read-Only)<br/>Paste prompt & instruct IDE ONLY to<br/>read docs/ and plan the folder structure"]
    B --> C["3. Audit the AI's Understanding<br/>Check which docs parsed cleanly,<br/>spot missing info & refine structure"]
    C --> D["4. Pass 2 in AI IDE (Execute)<br/>Approve the planned folder tree and<br/>instruct IDE to generate the scaffold"]
    D --> E["5. Boot & Verify Locally<br/>Confirm dummy frontend + backend<br/>run cleanly on localhost"]

    style A fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style B fill:#4f46e5,stroke:#312e81,color:#ffffff
    style C fill:#d97706,stroke:#78350f,color:#ffffff
    style D fill:#7c3aed,stroke:#4c1d95,color:#ffffff
    style E fill:#16a34a,stroke:#14532d,color:#ffffff
```

### Step 1: Use ChatGPT to Write Your Lead Architect Prompt
Hand all four specification documents to ChatGPT and ask it to generate a comprehensive scaffolding prompt tailored for your AI IDE:

> *"You are the lead software architect for this project. We are building: MAKE MY MARRIAGE — A wedding planning and management SaaS. I have already prepared project documentation in this repository..."*

### Step 2: Run a Read-Only Planning Pass First
When you paste that prompt into **Cursor** (or your chosen AI IDE), explicitly tell the agent **not to install packages or build features yet**:
* Ask it to **read and summarize** every document in `docs/`.
* Ask it to **propose a folder structure** based strictly on those documents.
* Use ChatGPT to ask clarifying questions about the proposed structure if anything feels unclear.

### Step 3: Approve and Execute Scaffolding
Once the proposed layout aligns with your System Design, instruct the IDE to generate the scaffold. Within a few minutes, your editor builds a runnable skeleton complete with frontend, backend, environment templates, and Docker configuration.

---

## Real-World AI Pitfall: Binary PDF Extraction Failures

During Pass 1 in this episode, the AI IDE surfaced a classic, hugely instructive real-world failure mode:

> **Actual IDE Diagnostic Output:**
> *"I've read **PRD**, **System Design**, and **API Design** in full. **Database Design** is a compressed PDF (ReportLab binary streams), so field-level schemas from that file couldn't be extracted as text — collection inventory below comes from System Design §3, which should align with it."*

### Why This Moment Matters for Real Engineers
1. **Why Pass 1 (Read-Only) Saved the Project:** Because we asked the AI to summarize what it read *before* coding, we immediately discovered that the AI could **not** read the field-level schemas inside `Make_My_Marriage_Database_Design`.
2. **Hidden Risk of Blind Prompting:** If you skip the read-only pass, an AI agent can silently fall back to guesswork or partial summaries, inventing mismatched database field names that break your APIs later.
3. **Best Practice Fix:** Whenever storing specifications inside `docs/` for AI coding agents (Cursor, Codex, Claude Code), **prefer plain Markdown (`.md`) files over compressed/ReportLab PDFs**—or export a Markdown copy alongside each PDF—so every agent parses 100% of your schemas with zero binary extraction errors.

---

## Standard Project Folder Structure and First Localhost Run

There is no single "perfect" directory structure in software engineering—however, following **widely recognized standard conventions** makes your codebase instantly readable to teammates, open-source contributors, and AI coding agents alike.

### Generated Root Scaffold Layout
```text
make-my-marriage/
├── frontend/             # Next.js web application (landing page, wedding site, dashboard)
├── backend/              # Backend API service (FastAPI / Node.js modules)
├── docs/                 # SDD blueprints (PRD, System Design, DB Design, API Design)
├── .gitignore            # Excludes node_modules, virtualenvs, secrets & build artifacts
├── .env.example          # Template documenting required environment variables (no real keys!)
├── docker-compose.yml    # Container orchestration for consistent local multi-service startup
└── README.md             # Project overview, architecture guide & setup instructions
```

| Root Entry | Why Every Production Scaffold Includes It |
| :--- | :--- |
| **`frontend/` & `backend/`** | Keeps modular monolith client and server code cleanly separated under one repository. |
| **`docs/`** | Preserves version-controlled specifications directly alongside the code that implements them. |
| **`.gitignore`** | Prevents accidental commits of heavy dependencies (`node_modules`, `__pycache__`) and secret `.env` files. |
| **`.env.example`** | Documents every required API key/URI (MongoDB, Google OAuth, GCS, Resend) without leaking secrets. |
| **`docker-compose.yml`** | Enables spinning up services with identical local configurations across machines. |

After scaffolding finishes, launching the app produces a **live, working starter application running on `localhost`** with both frontend and backend directories initialized and ready for feature work.

---

## The Maker-Checker Governance Pattern in AI Coding

AI scaffolding generates dozens of files and hundreds of lines of boilerplate within minutes. Reviewing *every single boilerplate line* manually at scaffold time is neither practical nor scalable—yet shipping unverified AI code blindly is dangerous.

Enter the **Maker-Checker** pattern:

> **Maker-Checker Definition:** In AI software development, **Maker-Checker** is a security and governance control pattern where the entity that generates code, proposes infrastructure changes, or executes tool calls (the **"Maker"**) is **strictly separated** from the entity that validates and approves them (the **"Checker"**).

```mermaid
flowchart LR
    M["MAKER<br/>AI Coding Agent<br/>(Generates Scaffold, Code,<br/>Config & Tool Calls)"] -->|"Proposes Changes / PR"| B{{"Strict Separation<br/>of Duties"}}
    B --> C["CHECKER<br/>Independent Validator<br/>(Human Engineer, Separate AI Reviewer,<br/>Automated Tests & Linters)"]
    C -->|"Issues Found"| M
    C -->|"Validated & Approved"| P["Merged / Pushed to<br/>GitHub Repository"]

    style M fill:#4f46e5,stroke:#312e81,color:#ffffff
    style B fill:#d97706,stroke:#78350f,color:#ffffff
    style C fill:#0284c7,stroke:#0c4a6e,color:#ffffff
    style P fill:#16a34a,stroke:#14532d,color:#ffffff
```

### Applying Maker-Checker in Your Daily AI Workflow
* **Never let the same agent self-certify critical changes:** Treat AI code output as a pull request from a fast junior developer—not as automatically verified truth.
* **Verify at the right level:** For initial scaffolding, verify the **architecture, folder boundaries, `.gitignore`/`.env.example` safety, and live `localhost` execution** rather than obsessing over every boilerplate line.
* **Use layered checkers as complexity grows:** Combine your own engineering review, automated test suites, linters, and even a second AI model/review pass before merging core auth, database, or payment logic.

---

## Pushing to GitHub, Dual-Backend Vision, and Next Steps

With the initial scaffold verified on `localhost`:
1. **Commit and push to GitHub:** The generated skeleton is pushed to the project repository (`Easy Marriage Planner — GitHub Repository`), creating a clean baseline commit so every future feature can be tracked or rolled back safely.
2. **Open for Review & Collaboration:** Pushing early enables peer code review and open-source contributions right from the foundational commit.
3. **Dual-Backend Exploration:** Alongside building the planned **Python (FastAPI)** backend, the instructor also plans to experiment with a **Node.js** backend implementation—reinforcing Episode 1's lesson that once your SDD blueprints are solid, the exact backend language becomes flexible.
4. **Up Next:** Incrementally implementing real modules (Authentication, Wedding Setup, Events, Dashboard, Guests, and Media Uploads) directly on top of this verified scaffold.

---

## Season 2 Episode 7 Action Checklist

- [ ] Verify **Node.js** and **Git** are installed on your machine, and set up your AI IDE (**Cursor** or **VS Code + Codex**).
- [ ] Create a new **GitHub repository**, clone it locally, and open it inside your AI editor.
- [ ] Create a **`docs/`** folder and place your 4 SDD blueprints inside it *(convert any compressed PDFs like `Database Design` to `.md` so your AI editor extracts 100% of fields cleanly)*.
- [ ] Use **ChatGPT** to draft a Lead Architect scaffolding prompt, then run **Pass 1 (Read-Only)** in your IDE to inspect its document summary and proposed folder structure.
- [ ] Run **Pass 2 (Execute)** to generate the scaffold (`frontend/`, `backend/`, `docs/`, `.gitignore`, `.env.example`, `docker-compose.yml`, `README.md`) and verify it runs cleanly on **`localhost`**.
- [ ] Apply the **Maker-Checker** mindset—validate structure, secrets hygiene, and runtime behavior—then commit and push your clean scaffold baseline to **GitHub**.

---

<div align="center">
  <sub>Notes by <b>Manikant Mishra</b> · Updated 27 Dec, 2026 · Namaste AI Series (Season 2)</sub>
</div>
