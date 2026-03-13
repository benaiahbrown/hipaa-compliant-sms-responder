# HIPAA-Compliant SMS Auto-Responder for Dental Offices

[![Python](https://img.shields.io/badge/Python-3.12-blue)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()
[![AWS](https://img.shields.io/badge/AWS-Lambda-orange)]()
[![HIPAA](https://img.shields.io/badge/HIPAA-Compliant-red)]()
[![Notifyre](https://img.shields.io/badge/SMS-Notifyre-purple)]()

> :warning: This repository contains project documentation only.
> Source code is maintained in a private repository.

A serverless SMS auto-responder that sends HIPAA-compliant text replies to dental patients who submit a website contact form, with TCPA opt-in verification and zero PHI storage.

## Architecture

```mermaid
flowchart TD
    A[Patient Submits Contact Form] --> B[WordPress / WPForms]
    B --> C[Bit Integrations Plugin]
    C -->|HTTP POST with webhook secret| D[AWS API Gateway]
    D --> E[AWS Lambda]
    E --> F{SMS Opt-in?}
    F -->|Yes| G[Format Phone to E.164]
    G --> H[Notifyre SMS API]
    H --> I[Patient Receives SMS]
    F -->|No| J[Return 200 — No SMS Sent]
    E --> K{Webhook Secret Valid?}
    K -->|No| L[Return 401 Unauthorized]
    K -->|Yes| F
```

## What It Does

This automation eliminates manual follow-up for new patient inquiries at a dental practice. When a patient submits the website contact form, the system instantly sends a personalized SMS confirmation — letting them know the office will call to schedule their free consultation. The function enforces TCPA compliance by checking an opt-in checkbox before sending, validates requests via webhook secret authentication, and logs zero patient health information (PHI) to maintain HIPAA compliance.

## Tech Stack

- **Python 3.12** — Lambda function runtime
- **AWS Lambda** — Serverless compute (no always-on infrastructure)
- **AWS API Gateway** — HTTPS endpoint for incoming webhooks
- **Notifyre SMS API** — Outbound SMS delivery
- **WordPress + WPForms** — Patient-facing contact form
- **Bit Integrations** — WordPress plugin that fires webhooks on form submission

## HIPAA & TCPA Compliance

- **Zero PHI storage** — No patient data is persisted in logs, databases, or files
- **Log redaction** — Only metadata (field presence, phone last 4 digits) is logged
- **TCPA opt-in verification** — SMS is sent only when the patient explicitly checks the opt-in box
- **Webhook authentication** — Shared secret header validation prevents unauthorized triggers

## How It Works

1. A patient fills out the contact form on the WordPress site (powered by WPForms)
2. **Bit Integrations** fires a webhook POST to AWS API Gateway
3. The **Lambda function** receives the payload and:
   - Validates the webhook secret (`x-webhook-secret` header)
   - Extracts form fields by WPForms field ID
   - Checks if the patient opted in to SMS (TCPA compliance)
   - Formats the phone number to E.164 (`+1XXXXXXXXXX`)
   - Sends the auto-reply via the **Notifyre** SMS API
4. The patient receives a confirmation SMS letting them know the office will be in touch

## Usage Examples

**Incoming webhook payload (from Bit Integrations):**

```json
{
  "headers": {
    "x-webhook-secret": "shared-secret-value"
  },
  "body": {
    "1": "Jane Doe",
    "2": "jane@example.com",
    "3": "I'd like to schedule a consultation",
    "4": "(555) 123-4567",
    "5": "Yes, I want to receive text messages."
  }
}
```

**SMS delivered to patient:**

```
Thanks for contacting the Dental Implant Place! A member of our team
will call you shortly to help you schedule a free consultation.

If you have any questions, you can also text us here and we will
respond during our regular operating hours (Mon-Thu, 8am-4pm).
```

**Lambda response (success):**

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"SMS sent successfully\"}"
}
```

**Lambda response (opt-in not selected):**

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"SMS opt-in not selected, no SMS sent\"}"
}
```

## Roadmap / Future Improvements

- Migrate from AWS Lambda to Google Cloud Functions for simplified HTTP triggering
- Add multi-location support with dynamic SMS templates per office
- Integrate appointment scheduling link in SMS body
- Add delivery receipt tracking via Notifyre webhooks
- Support bilingual (English/Spanish) SMS based on patient preference
