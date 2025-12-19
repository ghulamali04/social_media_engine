# Social Media Content Engine (n8n + Airtable)

## Project Overview
This project builds a practical **content operations engine** designed to streamline social media workflows. It automates the process from idea generation to final publishing, orchestrating AI services and human approval steps.

**Key Features:**
*   **Idea Batching:** Generate ideas in bulk using AI.
*   **Weighted Product Selection:** Smartly pairs ideas with products based on color/inventory priorities.
*   **Asset Creation:** Automates image and copy generation for multiple channels (Instagram, LinkedIn, Facebook).
*   **State Machine Logic:** Enforces strict states (Draft -> Approved -> Scheduled -> Published) to prevent errors.
*   **Publishing:** Auto-publishes approved content to social platforms.

---

## 📂 Project Documentation

### 1. [Project Plan & Timeline](./project_plan.md)
*   Breakdown of the **2-week timeline** (10 days Development + 4 days Testing).
*   Milestones for payments and deliverables.
*   Definition of Done checklist.

### 2. [Tools & Requirements](./tools_requirements.md)
*   **Tech Stack:** n8n, Airtable, OpenAI, etc.
*   **Hardware/Accounts:** Required social media accounts (Instagram Business, etc.) and API keys.
*   **Infrastructure:** Hosting details for n8n.

### 3. [Potential Roadblocks](./potential_roadblocks.md)
*   **Crucial reading** regarding API limitations.
*   Details on "Last Mile" publishing challenges (Instragram aspect ratios, WhatsApp templates, etc.).
*   Strategies for handling AI hallucinations.

---

## 🚀 Getting Started
1.  **Review the [Project Plan](./project_plan.md)** to understand the phases.
2.  **Set up the [Prerequisites](./tools_requirements.md)** (API keys, Airtable base).
3.  **Import the Data Model** into Airtable (Structure defined in Project Brief).
4.  **Import n8n Workflows** (WF-01 to WF-08) once developed.

---

## 🏗 Architecture Simplified
`Airtable (Trigger/UI)` <--> `n8n (Orchestrator)` <--> `AI Services (OpenAI/DALL-E)` --> `Social Platforms`
