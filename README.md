# JTBD Canvas — Product Requirements Document

---

## 1. Overview

**Product Name:** JTBD Canvas (also referred to as JTBD Brainstorming)

**Purpose:** JTBD Canvas is a collaborative, real-time digital workspace that enables product teams to conduct structured Jobs-to-be-Done (JTBD) research and analysis. The platform guides teams through a five-step process — from uploading interview transcripts to generating prototype plans — using AI-powered analysis based on Bob Moesta's JTBD methodology.

**Target Users:**
- Product managers conducting customer research
- UX researchers synthesising interview data
- Product design teams performing discovery work
- Innovation teams mapping customer motivations
- Small to mid-size product organisations following JTBD methodology

**Value Proposition:** JTBD Canvas eliminates the manual, fragmented process of JTBD analysis by providing a single canvas where teams can upload transcripts, extract quotes, generate JTBD statements, map the Four Forces of Progress, ideate solutions, and plan prototypes — all with AI assistance and real-time collaboration.

**Deployment Model:** Cloud-hosted web application accessible via any modern web browser at `https://jtbd.replit.app`.

---

## 2. Features

| # | Feature | Description |
|---|---------|-------------|
| F1 | **User Authentication** | Account registration and login system with session persistence |
| F2 | **Project Management** | Create, view, and delete JTBD research projects from a central dashboard |
| F3 | **Canvas Workspace** | Infinite, pannable/zoomable canvas with draggable analysis cards |
| F4 | **Pre-Populated Templates** | Option to create projects with a pre-configured five-step JTBD process workflow |
| F5 | **Interview Transcript Upload** | Upload text-based interview transcripts for AI-powered analysis |
| F6 | **AI Quote Extraction** | Automatically extract and categorise relevant quotes from transcripts |
| F7 | **JTBD Statement Generation** | AI generates structured "When… I want… so I can…" job statements from transcript data |
| F8 | **Four Forces Analysis** | Visual card mapping Push Factors, Pull Factors, Habits, and Anxieties |
| F9 | **Ideation Card** | AI-assisted brainstorming with solution generation and winning solution selection |
| F10 | **Prototype Plan Card** | Structured prototype planning with timeline, metrics, resources, and steps |
| F11 | **Product Document Generation** | Auto-generate PRDs and build prompts from analysis data |
| F12 | **UI Mockup Generation** | Generate visual mockups based on winning prototype solutions |
| F13 | **Real-Time Collaboration** | Multi-user editing with live cursor tracking via WebSocket connections |
| F14 | **Project Sharing** | Share projects via link or email invitation with configurable permissions |
| F15 | **Workflow Guide Card** | On-canvas step-by-step checklist guiding users through the JTBD process |
| F16 | **Interview Feedback** | AI-generated feedback on interview quality and technique |
| F17 | **Canvas Layout Management** | Auto-arrange cards in a horizontal workflow layout |

### Feature Screenshots

#### F1 — User Authentication
![Login Page](screenshots/01-login-page.png)
![Registration Page](screenshots/02-register-page.png)

#### F2 — Project Dashboard
![Project Dashboard](screenshots/03-project-dashboard.png)

#### F3–F4 — Canvas Workspace with Template
![Canvas Workspace](screenshots/05-canvas-workspace.png)
![Canvas with Cards (Interview Transcript, JTBD, Four Forces, Ideation)](screenshots/06-canvas-with-cards.png)

#### F5–F6 — Transcript Upload & Quote Extraction
![Transcripts Tab (Empty)](screenshots/10-transcripts-tab.png)
![Transcripts Tab (With Data)](screenshots/16-transcripts-with-data.png)

#### F7–F8 — JTBD Statement & Four Forces Analysis
![Canvas Full View with JTBD and Four Forces](screenshots/11-canvas-full-view-populated.png)
![Four Forces Detail View](screenshots/12-four-forces-detail.png)

#### F9 — Ideation Card
![Ideation Card](screenshots/07-ideation-and-prototype.png)
![Ideation Card (Populated)](screenshots/13-ideation-card-populated.png)

#### F10–F11 — Prototype Plan & Document Generation
![Prototype Plan Card](screenshots/14-prototype-plan-populated.png)

#### F12 — UI Mockup Generation
![UI Mockup Generator](screenshots/08-ui-mockups-generator.png)

#### F14 — Project Sharing
![Share Dialog](screenshots/09-share-dialog.png)

#### F17 — Canvas Connections & Layout
![Canvas Connections Between Cards](screenshots/15-canvas-connections.png)

---

## 3. User Stories

### Product Manager
- As a product manager, I want to upload interview transcripts so that the AI can automatically extract insights without manual note-taking.
- As a product manager, I want to generate JTBD statements from interview data so that I can clearly articulate the job customers are trying to accomplish.
- As a product manager, I want to share my analysis project with teammates so that we can collaborate on the research in real time.
- As a product manager, I want to auto-generate a PRD from my canvas so that I can quickly move from discovery to delivery.

### UX Researcher
- As a UX researcher, I want to map the Four Forces of Progress (push, pull, habits, anxieties) so that I can understand all the factors influencing a customer's decision.
- As a UX researcher, I want to see direct quotes attributed to their source transcripts so that I can ground my analysis in real user language.
- As a UX researcher, I want to get AI feedback on my interview quality so that I can improve my interviewing technique over time.
- As a UX researcher, I want to create user profiles from transcript analysis so that the team has a shared understanding of who we're designing for.

### Product Designer
- As a product designer, I want to brainstorm solutions based on the JTBD analysis so that my designs address real customer needs.
- As a product designer, I want to generate UI mockups from the winning solution so that I can quickly visualise concepts.
- As a product designer, I want to select a winning solution from multiple ideas so that the team aligns on the best approach.

### Team Collaborator
- As a team member, I want to join a shared project via an invitation link so that I can contribute without complex onboarding.
- As a team member, I want to see other collaborators' cursors on the canvas so that I know who is working on what.
- As a team member, I want to follow a guided workflow so that I know which step comes next in the JTBD process.

---

## 4. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | The system shall allow users to register with a unique username and password. |
| FR-2 | The system shall authenticate users via username/password and maintain sessions using local storage. |
| FR-3 | The system shall display a project dashboard listing all projects the logged-in user has access to, showing project name, creation date, and last-edited date. |
| FR-4 | The system shall allow users to create a new project with a name and an option to use a pre-populated five-step template. |
| FR-5 | The system shall allow users to delete a project after confirmation; deletion removes all associated canvas elements. |
| FR-6 | The system shall render an infinite canvas supporting pan (click-and-drag on empty space) and zoom (mouse wheel or +/− controls). |
| FR-7 | The system shall support the following canvas element types: Interview Transcript, JTBD Definition, Four Forces (Motivation Framework), Ideation, Prototype Plan, Workflow Guide, AI Prompt, Process Header, User Profile. |
| FR-8 | Each canvas element shall be individually draggable to any position on the canvas. |
| FR-9 | The system shall draw visual connection lines between related canvas elements (e.g., Transcript → JTBD → Four Forces → Ideation → Prototype Plan). |
| FR-10 | The system shall accept plain-text (.txt) file uploads of interview transcripts. PDF and DOCX formats are explicitly unsupported. |
| FR-11 | Upon transcript upload, the system shall automatically process the transcript using AI to extract categorised quotes (push factor, pull factor, habit, anxiety, user profile, JTBD statement, timeline event, context, goal, constraint, workaround, metrics, resource, struggling moment). |
| FR-12 | The system shall generate one or more JTBD statements in "When [situation], I want [motivation], so I can [expected outcome]" format from selected transcripts. |
| FR-13 | Each JTBD statement shall include: the statement text, AI reasoning, a "locksmith moment" description, source attribution, and supporting quotes. |
| FR-14 | The Four Forces card shall display four tabs: Push Factors, Pull Factors, Habits, and Anxieties, each with manually addable and AI-extracted entries. |
| FR-15 | Each factor in the Four Forces card shall support source attribution showing which transcript the insight came from. |
| FR-16 | The Ideation card shall provide AI-generated solution prompts and allow users to generate, add, and manage solution ideas. |
| FR-17 | Users shall be able to select exactly one solution as the "winning solution" from the Ideation card. |
| FR-18 | The Prototype Plan card shall contain sections for: winning solution, timeline items, success metrics, required resources, and implementation steps. |
| FR-19 | The system shall support AI-generated PRDs from the canvas data (winning solution, JTBD statement, Four Forces analysis). |
| FR-20 | The system shall support AI-generated build prompts (technical implementation guidance) from canvas data. |
| FR-21 | The system shall generate UI mockups from text descriptions, with configurable device type (Mobile, Desktop, Tablet) and style (Modern, Minimal, Colorful, Dark Theme). |
| FR-22 | The system shall support real-time multi-user collaboration via WebSocket, broadcasting element updates, cursor positions, and join/leave events. |
| FR-23 | The system shall display a list of active collaborators and their live cursor positions on the canvas. |
| FR-24 | The system shall support sharing projects via a shareable link with configurable permissions (View or Edit). |
| FR-25 | The system shall support sharing projects via email invitation. |
| FR-26 | The Workflow Guide card shall display a checklist of five JTBD process steps, each individually toggle-able as complete. |
| FR-27 | The system shall provide AI-generated interview feedback analysing the quality and technique of uploaded transcripts. |
| FR-28 | The system shall provide a "Fix Layout" button that rearranges all canvas elements into a horizontal workflow layout. |
| FR-29 | The system shall support adding new canvas elements of any type via an "Add" mechanism on the Transcript card. |
| FR-30 | The system shall persist all canvas element positions, content, and project state to the database in real time. |

---

## 5. Business Rules

### Authentication & Access
- BR-1: Usernames must be unique across the system.
- BR-2: Passwords are hashed before storage; plain-text passwords are never persisted.
- BR-3: A user session persists in local storage until the user explicitly logs out.
- BR-4: Unauthenticated users are redirected to the login page; only the login and project join pages are publicly accessible.

### Project Management
- BR-5: A project must have a non-empty name to be created.
- BR-6: Only the project creator or an invited collaborator can access a project.
- BR-7: Deleting a project permanently removes all associated canvas elements, transcripts, quotes, and collaborator relationships.

### Canvas & Elements
- BR-8: When a pre-populated template is selected, the system creates six default elements: Transcript Card, JTBD Definition Card, Four Forces Card, Ideation Card, Prototype Plan Card, and Workflow Guide Card, arranged in a horizontal workflow sequence.
- BR-9: Canvas elements maintain their position state between sessions.
- BR-10: Connection lines between elements are calculated automatically based on element type and position.

### Transcript Processing
- BR-11: Only plain-text (.txt) files are processed for transcript analysis. PDF and DOCX files are explicitly rejected with a warning message.
- BR-12: Multiple transcript files can be uploaded simultaneously.
- BR-13: Transcripts transition through processing states: pending → processing → completed (or failed).
- BR-14: Quote extraction categorises each quote into one of 14 predefined categories.

### AI Analysis
- BR-15: JTBD statement generation requires at least one processed transcript to be selected.
- BR-16: The AI uses Bob Moesta's JTBD methodology as its analytical framework, focusing on progress, Four Forces, struggling moments, and actual user language.
- BR-17: AI-generated content (JTBD statements, solutions, insights) always includes source attribution and reasoning.
- BR-18: Only one JTBD statement can be active (selected) at a time per JTBD Definition Card.
- BR-19: Only one solution can be designated as the "winning solution" at a time per Ideation Card.

### Collaboration
- BR-20: WebSocket connections authenticate using the user's session data.
- BR-21: Element updates from one collaborator are broadcast to all other connected users in real time.
- BR-22: Share links include the project join URL and inherit the permission level set by the sharer.

---

## 6. Domain Concepts

### Project
A named container for a complete JTBD research initiative. Each project owns its own canvas, transcripts, and collaborator list. Projects are created by a user and can be shared with others.

### Canvas
The central workspace within a project — an infinite, zoomable, pannable surface where all analysis cards are placed and connected. The canvas visualises the progression from raw interview data through to a prototype plan.

### Canvas Element (Card)
A discrete unit of content on the canvas. Each card represents a specific stage in the JTBD analysis process (transcript, JTBD statement, Four Forces, ideation, prototype plan, etc.). Cards can be dragged, edited, and deleted.

### Interview Transcript
A text record of a customer/user interview that has been uploaded to the system. Transcripts are the raw input for the entire analysis pipeline. They are processed by AI to extract categorised quotes.

### Quote
A specific passage from an interview transcript that has been extracted and categorised. Quotes serve as evidence for JTBD statements, Four Forces factors, and other analytical outputs. Categories include push factors, pull factors, habits, anxieties, JTBD statements, timeline events, and more.

### JTBD Statement
A structured articulation of the "job" a customer is trying to accomplish, formatted as: "When [situation], I want [motivation], so I can [expected outcome]." Each statement includes AI reasoning, a "locksmith moment" (the key triggering event), source attribution, and supporting quotes.

### Four Forces of Progress
A framework describing the four competing forces that influence whether a customer will adopt a new solution:
- **Push Factors:** Pain points or dissatisfaction pushing the customer away from their current situation.
- **Pull Factors:** Attractions or benefits pulling the customer toward a new solution.
- **Habits:** Existing behaviours or routines that resist change (inertia of the present).
- **Anxieties:** Fears or concerns about adopting the new solution (anxiety of the new).

### Locksmith Moment
The specific triggering event or realisation that causes a customer to begin seeking a new solution. Named after Bob Moesta's metaphor of the moment someone decides to call a locksmith. This is captured as part of JTBD statement analysis.

### Ideation Solution
A proposed idea or concept generated during the brainstorming phase, either manually entered or AI-generated. One solution can be selected as the "winning solution" to carry forward into prototyping.

### Prototype Plan
A structured plan for testing the winning solution, including a timeline with milestones, success metrics, required resources, and step-by-step implementation instructions.

### Collaborator
A user who has been granted access to a project (either as creator or invitee). Collaborators can see each other's live cursors on the canvas and receive real-time updates when elements are modified.

### Workflow Guide
A five-step checklist embedded on the canvas that tracks team progress through the JTBD process: (1) Transcript Analysis → (2) User Profile & Motivation Framework → (3) Job-to-be-Done Statement → (4) Ideation Solutions → (5) Prototype Plan.

### User Profile
A synthesised representation of a customer archetype, generated from transcript analysis. Includes a name, description, key characteristics, and motivation factors (Four Forces).

---

## 7. User Flows

### 7.1 First-Time User Flow

1. User navigates to the application URL.
2. The login page is displayed with Login and Register tabs.
   ![Login Page](screenshots/01-login-page.png)
3. User clicks the "Register" tab.
   ![Registration Page](screenshots/02-register-page.png)
4. User enters a username and password, then clicks "Create Account."
5. Upon successful registration, the user is automatically logged in and redirected to the Project Dashboard.
   ![Project Dashboard](screenshots/03-project-dashboard.png)

### 7.2 Creating a New JTBD Project

1. From the Project Dashboard, user clicks "+ New Project."
2. The Create New Project dialog appears with a name field and a checkbox for the pre-populated template.
   ![Create Project Dialog](screenshots/04-create-project-dialog.png)
3. User enters a project name (e.g., "Customer Research Q2 2026").
4. User leaves the "Use pre-populated canvas template" checkbox enabled (recommended).
5. User clicks "Create Project."
6. The system creates the project with six pre-configured cards arranged horizontally and navigates to the Canvas view.
   ![Canvas Workspace](screenshots/05-canvas-workspace.png)

### 7.3 Uploading and Analysing Transcripts

1. From the Canvas view, user clicks the "Transcripts" tab.
   ![Transcripts Tab (Empty State)](screenshots/10-transcripts-tab.png)
2. In the left panel, user clicks "Choose Files" and selects one or more .txt transcript files.
3. User clicks "Upload Transcript."
4. The system processes each transcript, extracting and categorising quotes using AI.
5. Processed transcripts appear in the list with a green checkmark.
   ![Transcripts Tab (With Data)](screenshots/16-transcripts-with-data.png)
6. User can click "View Quotes" to see extracted quotes, or "Get Interview Feedback" for AI analysis of interview quality.

### 7.4 Generating a JTBD Statement

1. On the Canvas tab, user interacts with the JTBD Definition Card (Step 2).
2. User clicks "Generate/Select JTBD" button.
3. The system uses AI to analyse selected transcripts and generates multiple JTBD statement options.
4. Each option shows the statement, reasoning, locksmith moment, and source.
5. User selects the most appropriate JTBD statement.
6. The selected statement is displayed on the card and connected visually to the Transcript and Four Forces cards.
   ![Canvas with JTBD and Four Forces](screenshots/11-canvas-full-view-populated.png)

### 7.5 Mapping the Four Forces

1. The Four Forces Analysis Card (Step 3) displays four tabs: Push Factors, Pull Factors, Habits, Anxieties.
   ![Four Forces Detail View](screenshots/12-four-forces-detail.png)
2. AI automatically populates initial factors from transcript quotes.
3. User can manually add factors using the input fields at the bottom of each tab.
4. Each factor shows its source attribution (transcript name or "JTBD Reasoning").

### 7.6 Brainstorming Solutions

1. The Ideation Card (Step 4) presents AI-generated prompts and solution ideas.
   ![Ideation and Prototype Cards](screenshots/07-ideation-and-prototype.png)
2. User clicks "Generate Solution Ideas" for AI-assisted brainstorming.
3. User can manually add solutions with "Add New Solution."
4. User reviews all solutions and clicks "Select as Winning Solution" on the best option.
   ![Ideation Card (Populated with Solutions)](screenshots/13-ideation-card-populated.png)

### 7.7 Creating a Prototype Plan

1. The Prototype Plan Card (Step 5) activates once a winning solution is selected.
   ![Prototype Plan Card (Populated)](screenshots/14-prototype-plan-populated.png)
2. User defines timeline milestones, success metrics, required resources, and implementation steps.
3. User can generate a PRD by clicking "Generate PRD."
4. User can generate a Build Prompt for technical implementation guidance.
5. User can generate UI mockups by entering a description, selecting device type and style, and clicking "Generate Mockup."
   ![UI Mockup Generator](screenshots/08-ui-mockups-generator.png)

### 7.8 Collaborating with Team Members

1. From the Canvas view, user clicks the "Share" button.
   ![Share Dialog](screenshots/09-share-dialog.png)
2. User copies the share link or enters email addresses for invitation.
3. User sets the permission level (Can view or Can edit).
4. Invited collaborators access the project via the shared link.
5. Active collaborators see each other's live cursors on the canvas.
6. Changes made by any collaborator are immediately visible to all others.

### 7.9 Complete Canvas Workflow

When all steps are completed, the canvas shows a connected visual workflow spanning from transcript analysis through to prototype planning:

![Complete Canvas with Connections](screenshots/15-canvas-connections.png)

---

## 8. Edge Cases

### Authentication & Sessions
- EC-1: If a user attempts to register with an already-taken username, the system displays a "Username already taken" error.
- EC-2: If session data in local storage is corrupted or expired, the user is redirected to the login page.
- EC-3: If a user navigates directly to a project URL without being logged in, they are redirected to login with the project URL saved for post-login redirect.

### Transcript Processing
- EC-4: If a user uploads a PDF or DOCX file, the system displays a warning that only .txt files are supported and rejects the upload.
- EC-5: If AI transcript processing fails (e.g., API timeout), the transcript status is set to "failed" and a retry option is available.
- EC-6: If a transcript contains no extractable quotes, the system completes processing with an empty quote list and displays an appropriate message.

### AI Operations
- EC-7: If the AI API key is not configured or invalid, AI-dependent features (JTBD generation, quote extraction, solution generation, mockup generation) fail gracefully with informative error messages.
- EC-8: If JTBD generation is attempted with no transcripts selected, the system notifies the user to select at least one transcript.
- EC-9: If AI response format is unexpected, the system falls back to displaying raw text rather than crashing.

### Canvas & Collaboration
- EC-10: If a WebSocket connection drops, the system attempts automatic reconnection with exponential backoff.
- EC-11: If two users simultaneously edit the same canvas element, the last write wins and both users see the final state upon refresh.
- EC-12: If the canvas has no elements, the system displays a default empty state with add-element options.

### Data Integrity
- EC-13: If database connection fails, the system falls back to in-memory storage for development environments.
- EC-14: If a project is deleted while collaborators are viewing it, connected users receive a notification and are redirected to the dashboard.

---

## 9. Non-Functional Requirements

### Performance
- NFR-1: The canvas shall render smoothly at 60fps during pan and zoom operations with up to 20 cards visible.
- NFR-2: AI operations (JTBD generation, quote extraction) shall complete within 60 seconds.
- NFR-3: WebSocket messages shall be delivered to connected clients within 500ms of the originating event.
- NFR-4: Transcript upload and initial processing acknowledgement shall complete within 5 seconds for files under 1MB.

### Scalability
- NFR-5: The system shall support at least 10 concurrent collaborators on a single project canvas.
- NFR-6: The system shall support storage of at least 100 transcripts per project.

### Reliability
- NFR-7: WebSocket connections shall automatically reconnect after disconnection, with up to 3 retry attempts.
- NFR-8: The application shall display meaningful error messages for all failure scenarios rather than blank screens or generic errors.

### Security
- NFR-9: User passwords shall be hashed using a secure algorithm before database storage.
- NFR-10: API keys shall be stored as environment variables and never exposed to the client.
- NFR-11: Protected routes shall require authentication; unauthenticated API requests shall return 401.

### Accessibility
- NFR-12: The application shall be responsive and functional across desktop browsers (Chrome, Firefox, Safari, Edge).
- NFR-13: Interactive elements shall be keyboard-navigable.

### Data Persistence
- NFR-14: All canvas element positions, content, and project metadata shall be persisted to the database.
- NFR-15: The system shall support both database and in-memory storage backends, switchable via environment configuration.

---

## 10. Assumptions and Unknowns

### Assumptions
- A-1: Users have access to plain-text (.txt) versions of their interview transcripts. The system does not perform audio-to-text transcription.
- A-2: Users are familiar with the Jobs-to-be-Done methodology and understand concepts like the Four Forces of Progress.
- A-3: A large language model API is available and adequate for JTBD analysis, quote extraction, solution generation, and mockup generation.
- A-4: The application will be primarily used on desktop/laptop browsers; mobile use is secondary.
- A-5: Each project represents a single research initiative; there is no cross-project analysis capability.
- A-6: A demo account with pre-configured credentials is available for evaluation purposes.

### Unknowns
- U-1: **Monetisation model** — It is unclear whether this product is intended to be free, freemium, or subscription-based. No pricing or payment integration exists in the codebase.
- U-2: **User quotas** — There are no limits on the number of projects, transcripts, or AI operations a user can perform. It is unknown whether usage caps are planned.
- U-3: **Data retention policy** — No data archival or deletion policies are defined beyond manual project deletion.
- U-4: **Offline capability** — The application requires a persistent internet connection. No offline or local-first capability exists.
- U-5: **Multi-language support** — The application is English-only. It is unknown whether internationalisation is planned.
- U-6: **Concurrent editing conflicts** — The system uses a "last write wins" strategy for simultaneous edits. It is unknown whether more sophisticated conflict resolution (e.g., operational transforms) is planned.
- U-7: **Scalability beyond current deployment** — The current deployment has inherent scaling limitations. Migration to a production cloud provider may be needed for larger-scale use.
- U-8: **Mockup generation fidelity** — UI mockups are generated as static images via AI. The quality, consistency, and usefulness of these mockups in production workflows is unvalidated.
- U-9: **Interview Feedback scoring** — AI-generated interview feedback exists but it is unclear how the quality assessments are calibrated or validated.
- U-10: **Role-based access control** — Currently, permissions are binary (view or edit). It is unclear whether more granular roles (e.g., admin, commenter) are planned.
