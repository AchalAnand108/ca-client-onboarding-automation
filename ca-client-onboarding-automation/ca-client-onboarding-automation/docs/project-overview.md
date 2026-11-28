# Project Overview

CA Client Onboarding Automation is an n8n workflow project that brings together onboarding, document submission, follow-up reminders, and Telegram-based collection flows. The five workflow exports in `workflows/` are intended to be managed as one project.

## Intended process

- Collect onboarding details from a client.
- Identify and track documents requested for the selected service.
- Accept/process document submissions through configured channels.
- Track completion status.
- Follow up on pending items using reminders.

Review the actual workflow nodes and configure all integrations in your own n8n instance before deployment.
