# Setup Guide

1. Install or access an n8n instance.
2. Import the JSON files in `workflows/` one at a time.
3. Add credentials for each required integration in n8n.
4. Replace sanitized placeholders with your own IDs, URLs, and email values.
5. Confirm Google Sheets/Drive permissions and Telegram bot configuration if those services are used by the workflow.
6. Review trigger settings and avoid activating workflows until test runs pass.
7. Run end-to-end tests using dummy client information and sample files.
8. Document any environment-specific setup and add sanitized screenshots to `screenshots/`.

Never commit credentials, access tokens, private client documents, or production data.
