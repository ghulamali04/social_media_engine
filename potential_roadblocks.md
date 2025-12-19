# Potential Roadblocks & Limitations

## 1. Content Publishing Limitations (The "Last Mile" Problem)
Publishing directly to social platforms via API is the most fragile part of the stack.

### A. Third-Party Tools (Metricool/Buffer) vs. Direct API
*   **Recommendation:** Use **Metricool** or **Buffer**.
*   **Why:** Building direct integrations with Instagram/LinkedIn APIs is maintenance-heavy. Token expiry, changing permissions, and strict compliance reviews (especially for Facebook/Instagram apps) can break workflows unexpectedly.
*   **Cost:** Examples typically require a paid subscription for API access or higher volume.
*   **Constraint:** You are limited to the post types they support via API (e.g., standard image posts are fine; Reels/Stories/Carousels might have API limitations or require manual mobile notification finish).

### B. Instagram Specifics
*   **Account Type:** Must be an **Instagram Business** account. Creator accounts often have restricted API access for auto-publishing.
*   **Image Aspect Ratios:** Instagram API is strict about aspect ratios (4:5 or 1:1). If DALL-E generates a 16:9 image, the publish **will fail** unless n8n crops/resizes it first.
*   **"Manual" Publish:** Some features (like trending audio or specific stickers) cannot be automated.

### C. LinkedIn
*   **Personal vs. Page:** Automating posts to a personal profile carries a higher risk of being flagged or having tokens expire frequently. Company Page API is more stable.
*   **Token Refresh:** OAuth tokens expire (often 60 days). The system needs a way to alert the operator to re-authenticate, or it will silently fail.

### D. WhatsApp Business
*   **Not a "Feed":** WhatsApp is a messaging channel, not a social feed. "Publishing" here usually means sending a broadcast message or updating a Status.
*   **Templates:** Initiating conversations (outbound) often requires pre-approved Templates by Meta. You cannot just "post" arbitrary text to a customer list without them interacting first, unless using Templates.
*   **Cost:** WhatsApp Cloud API charges per conversation.

---

## 2. AI & Asset challenges

### A. Image Consistency & Branding
*   **Products:** AI struggles to render specific real-world products perfectly (e.g., "Our specific bottle of shampoo").
*   **Solution:** We are using `base_image_url` as a reference, but AI might still hallucinate the logo or shape.
*   **Workaround:** Use AI for *backgrounds* and overlay the product product dynamically (using a tool like Bannerbear or n8n image manipulation), OR accept "styled" loose representations.

### B. Text Quality (Hallucinations)
*   AI might invent product features or pricing not in the `product_id`.
*   **Mitigation:** The "Approval" phase is critical. The human operator must verify copy before scheduling.

---

## 3. n8n & Database

### A. Timezones
*   **Issue:** `Asia/Nicosia` timezone management.
*   **Risk:** Servers often run on UTC. If n8n or the Scheduler doesn't handle the conversion correctly, posts will go out at the wrong time.
*   **Fix:** Explicitly define timezone in Cron nodes and Date/Time formatting nodes in n8n.

### B. Error Loops
*   **Issue:** If a workflow errors and the "Error Handler" also errors (e.g., Telegram is down), the failure is silent.
*   **Fix:** Simple fallback logging to a local file or secondary notification channel.
