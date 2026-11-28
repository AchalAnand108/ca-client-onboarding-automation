# Workflow Documentation

## 01 — CA Client Onboarding
Main onboarding workflow. Inspect its nodes to confirm the form/trigger, data mapping, status fields, and connected services in your n8n instance.

## 02 — Document Submission
Workflow for handling submitted documents and updating the associated onboarding/document status. Reconfigure storage, permissions, and integrations before testing.

## 03 — Reminder Workflow
Workflow for sending follow-up reminders. Verify trigger schedule, reminder conditions, message content, and recipient mapping before enabling.

## 04 — Telegram Document Collection
Telegram-related document collection workflow. Reconfigure Telegram credentials, bot settings, and any connected storage or tracking services.

## 05 — Telegram Trigger for Onboarding Form
Telegram trigger workflow connected to the onboarding form flow. Verify the trigger, destination, and form URL/endpoint configuration.

> These notes are a high-level guide. Use the workflow JSON and node configuration as the source of truth for exact behavior.
