# n8n Website Lead Auto-Reply Workflow

A lightweight, import-ready **n8n** workflow that captures website contact form inquiries via Webhook, normalizes lead details, and sends an instant personalized reply.

Built by **[Sajjad Pavel](https://sajjadpavel.com)** — Google & Meta Ads Specialist and n8n Automation Builder.

## Workflow Flow
1. **Website Lead Webhook (`POST /webhook/sajjadpavel-lead`)** — Receives JSON payloads (`name`, `email`, `topic`, `message`, `submitted_at`) from a live website contact form.
2. **Format Lead Summary (`Set` node)** — Cleans and maps incoming fields so downstream CRM, Slack, Telegram, or email nodes receive consistent structured data.
3. **Send Instant Auto-Reply (`Email Send` node)** — Sends a personalized confirmation message with direct next steps (calendar booking + WhatsApp link).

## How to Use
1. Download `sajjadpavel-lead-webhook-workflow.json` from this repository.
2. In your n8n instance, open a workflow → click **`...`** → **`Import from File...`**.
3. Configure your SMTP / Email (or Resend / Gmail) credentials and optionally connect Google Sheets, HubSpot, Slack, or Telegram after **Format Lead Summary**.
4. Activate the workflow and point your website form webhook URL to your n8n Production Webhook URL.

## Author
- **Portfolio:** [https://sajjadpavel.com](https://sajjadpavel.com)
- **LinkedIn:** [https://www.linkedin.com/in/sajjad-pavel/](https://www.linkedin.com/in/sajjad-pavel/)
- **Medium:** [https://medium.com/@sajjadpavel](https://medium.com/@sajjadpavel)
