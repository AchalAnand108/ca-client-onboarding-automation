# CA Client Onboarding Automation

An n8n automation project designed to streamline client onboarding and document collection for CA/accounting services. The repository contains five related workflows that work together as parts of a single project.

## Project workflows

| # | Workflow | File | Purpose |
|---|---|---|---|
| 1 | CA Client Onboarding | `01_CA_Client_Onboarding.json` | Main client onboarding workflow and onboarding data handling. |
| 2 | Document Submission | `02_Document_Submission.json` | Handles submitted client documents and document-status processing. |
| 3 | Reminder Workflow | `03_Reminder_Workflow.json` | Automates reminders for pending document collection/onboarding tasks. |
| 4 | Telegram Document Collection | `04_Telegram_Document_Collection.json` | Telegram-based document collection flow. |
| 5 | Telegram Trigger for Onboarding Form | `05_Telegram_Trigger_Onboarding_Form.json` | Telegram-triggered entry point related to the onboarding form flow. |

> These are components of one automation system, not independent projects. Configure the integrations and connections required by your n8n instance before running them.

## High-level flow

1. Client onboarding information is captured.
2. The onboarding process tracks the requested documents and their submission status.
3. Documents can be submitted through the configured submission flow, including Telegram-related workflows.
4. The system checks the document/onboarding status.
5. Reminder automation supports follow-up when documents or onboarding tasks remain pending.

The exact sequence and triggers depend on how the workflows are configured and connected in your n8n environment.

## Repository layout

```text
ca-client-onboarding-automation/
├── README.md
├── .gitignore
├── workflows/                 # Sanitized n8n workflow exports
│   ├── 01_CA_Client_Onboarding.json
│   ├── 02_Document_Submission.json
│   ├── 03_Reminder_Workflow.json
│   ├── 04_Telegram_Document_Collection.json
│   └── 05_Telegram_Trigger_Onboarding_Form.json
├── docs/                      # Project notes and setup documentation
├── screenshots/                # Workflow screenshots (add your own)
└── assets/                     # Diagrams and other project assets
```

## Technology

- **n8n** — workflow automation and orchestration
- **Google Sheets** — onboarding records/status tracking, where configured
- **Google Drive** — document storage, where configured
- **Email** — client communication/reminders, where configured
- **Telegram** — document collection/trigger flows, where configured

Integrations listed above reflect the project setup; credentials and account-specific configuration are not included in this repository.

## Importing workflows into n8n
1. Download or clone this repository.
2. Open your n8n instance.
3. Import each JSON file from the `workflows/` folder (workflow menu → Import from File; menu labels may vary by n8n version).
4. Reconnect or configure the credentials for each integration/node.
5. Replace placeholder values such as `YOUR_GOOGLE_SHEET_ID`, `YOUR_GOOGLE_DRIVE_FOLDER_ID`, `YOUR_EMAIL_ADDRESS`, and `YOUR_ONBOARDING_FORM_URL` with your own values where applicable.
6. Review node settings, trigger URLs, permissions, and connected services.
7. Test each workflow with dummy data before enabling it for real clients.

**Important:** The exported files have been sanitized for public sharing. They are not plug-and-play; credentials, IDs, endpoints, and environment-specific values need to be configured again.

## Security and privacy

- Do not commit API keys, OAuth credentials, passwords, tokens, `.env` files, client records, or confidential documents.
- Use test/sample data in screenshots and demonstrations. Blur or remove personal information.
- Check exported workflow JSON for secrets before publishing updates.
- If a secret was ever committed, revoke/rotate it; deleting it from the latest file does not remove it from Git history.

## Status

This repository contains sanitized workflow exports for documentation, version control, and demonstration. Add screenshots, setup instructions, and test results as the project documentation is completed.

