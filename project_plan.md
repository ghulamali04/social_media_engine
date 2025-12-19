# Project Plan: Social Media Content Engine (n8n)

## Project Overview
**Goal:** Build a practical content operations engine to automate idea generation, asset creation, and publishing for social media using n8n and Airtable.
**Core Stack:** Airtable (Database & UI), n8n (Orchestration), AI Services (Text/Image), Publishing Tools.
**Total Timeline:** 2 Weeks (10 Days Development + 4 Days Testing).

---

## Milestones & Timeline

### Milestone 1: System Architecture & Foundation
**Duration:** 2 Days (Days 1-2)
**Focus:** Database setup, environment configuration, and state machine logic.

**Deliverables:**
- **Airtable Base Setup:**
  - Tables: PRODUCTS, IDEAS, POSTS
  - Fields & Relations created as per Data Model spec.
  - Views configured (Drafts, Approved, Scheduled, etc.).
  - Interfaces set up for Operator usage.
- **n8n Configuration:**
  - Connection to Airtable established.
  - Basic error handling and logging structure defined.
- **Product Catalog Population:**
  - Import/Entry of products with color weights/logic.

**Payment:** 20% release upon completion.

---

### Milestone 2: Idea Generation & Management (Phases 1 & 2)
**Duration:** 2 Days (Days 3-4)
**Focus:** Automating the "top of funnel" – creating and vetting ideas.

**Deliverables:**
- **WF-01 (Generate Ideas):**
  - AI Prompt engineering for idea generation.
  - Batch ID generation and JSON parsing logic.
  - 10 ideas created per trigger.
- **WF-02 (Idea Review):**
  - Status change triggers (New -> Approved/Discarded).
  - Validation that only active products are referenced.

**Payment:** 20% release upon completion.

---

### Milestone 3: Asset Creation Engine (Phases 3, 4, 5, 6)
**Duration:** 4 Days (Days 5-8)
**Focus:** The core "factory" – turning text ideas into visual posts with copy.

**Deliverables:**
- **WF-03 (Create Post):**
  - Implementation of **Weighted Product Selection** logic (Color weight -> Product pick).
  - Linking Idea + Product to create a Post draft.
- **WF-04 (Image Generation):**
  - Integration with Image AI.
  - Prompt construction using Product + Idea + Base Image.
  - "Regenerate" functionality logic.
- **WF-05 (Copy Generation):**
  - Prompt engineering for channel-specific tone.
  - JSON output parsing and mapping.
- **WF-06 (Approval Gate):**
  - Logic to prevent approval if assets are missing.

**Payment:** 30% release upon completion.

---

### Milestone 4: Scheduling & Publishing Integration (Phases 7 & 8)
**Duration:** 2 Days (Days 9-10)
**Focus:** Getting content out the door and ensuring system reliability.

**Deliverables:**
- **WF-07 (Scheduling):**
  - Validation of `scheduled_at` times (Asia/Nicosia).
  - State transition to 'Scheduled'.
- **WF-08 (Publishing):**
  - Integration with Scheduler (Metricool/Buffer) OR Direct APIs.
  - Auto-publish Cron jobs.
- **Handover Materials:**
  - One-Page Operating Guide.

**Payment:** 30% release upon completion of Development Phase.

---

### Testing Phase (Quality Assurance)
**Duration:** 4 Days (Days 11-14)
**Focus:** Stress testing, edge cases, and user acceptance.

**Activities:**
- **Day 11:** Internal End-to-End testing (Developer). Fix immediate bugs.
- **Day 12:** User Acceptance Testing (UAT). User runs a full batch of 10 ideas.
- **Day 13:** Stress Test. Regenerate images 20 times, try to break the approval gates.
- **Day 14:** Final Polish & Sign-off.

**Exit Criteria:** 
- No critical errors in logs.
- Alerts firing correctly.
- 10 successful test posts published (or simulated published).

---

## Deliverables Checklist (Definition of Done)

- [ ] **Airtable Base:** Fully functional with 3 tables, relations, and Interface buttons.
- [ ] **n8n Workflows:** WF-01 through WF-08 implemented.
- [ ] **AI Prompts:** Saved in a scalable format.
- [ ] **Error Handling:** Alerts receiving on Telegram/Email.
- [ ] **End-to-End Test:** Success verified during Testing Phase.
- [ ] **Documentation:** System Operation Guide provided.
