# Tools & Requirements

## Core Infrastructure

### 1. n8n (Orchestrator)
- **Requirement:** Self-hosted or n8n Cloud (Pro plan recommended for reliability).
- **Purpose:** Runs all automation workflows, connects database to AI and publishing tools.
- **Key Features Needed:** Webhooks, Cron (Schedule) nodes, Error triggers.

### 2. Airtable (Database & UI)
- **Requirement:** Team or Business Plan recommended (for Scripts/Extensions if needed, and higher record limits).
- **Purpose:** Single Source of Truth, Operator Interface.
- **Components:**
  - **Data:** Tables for Products, Ideas, Posts.
  - **Interfaces:** Frontend for users to click "Approve", "Generate", "Regenerate".

---

## AI Services

### 3. Text & Logic (LLM)
- **Provider:** OpenAI (GPT-4o) or Anthropic (Claude 3.5 Sonnet).
- **Purpose:** Idea generation, copywriting, JSON formatting, complex logic handling.
- **Credentials:** API Key.

### 4. Image Generation
- **Provider:** DALL-E 3 (via OpenAI) or Midjourney (via generic API wrapper like MyMidjourney/GoAPI) or Stable Diffusion or Seedream (Already using).
- **Purpose:** Generating product-centric social media images.
- **Requirement:** Access to an API endpoint (DALL-E is easiest native integration; MJ requires third-party).

---

## Publishing & Notifications

### 5. Publishing Platform (Recommended: Metricool or Buffer)
- **Requirement:** Paid plan usually required for API access and "Auto-publish" features to specific channels (e.g., IG Stories/Carousels can be tricky).
- **Purpose:** Handling the final mile delivery to social networks.
- **Why:** specialized tools handle API changes from Meta/LinkedIn better than custom direct integrations.

### 6. Social Media Accounts (Business)
- **Instagram:** Must be a **Business Account** connected to a Facebook Page.
- **Facebook:** Page access.
- **LinkedIn:** Company Page (Personal profiles have stricter API limits).
- **WhatsApp:** WhatsApp Business API (specifically for broadcasting, if using Cloud API).

### 7. Alerting
- **Telegram:** Bot Token + Chat ID (Free).
- **Email:** Gmail node or SendGrid/SMTP (Free tiers usually sufficient).

---

## Environment Variables Needed
- `AIRTABLE_API_KEY`
- `OPENAI_API_KEY`
- `METRICOOL_TOKEN` (or equivalent)
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`
