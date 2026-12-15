# Customer Support Request Routing (n8n)

An n8n workflow that takes a customer support form submission, logs it as a ticket, works out which department owns it, and alerts that team in Slack. Urgent tickets are also escalated to a supervisor channel, and every customer gets a confirmation email with their ticket ID.

**Stack:** n8n · Jotform · Google Sheets · Slack · Gmail · ngrok

![n8n workflow](docs/workflow.png)

*The core routing workflow. The urgent escalation and confirmation email were added later and appear in the diagram below.*

## The problem

An e-commerce support team receives every request in one place. Someone has to read each one, decide which of five departments should handle it, and forward it by hand. That is slow, easy to get wrong, and leaves no record of where a request went.

## How it works

```mermaid
flowchart LR
    A[Jotform submission] --> B[Edit Fields<br/>ticket ID, timestamp]
    B --> C[(Google Sheets<br/>Status: New)]
    C --> D{Switch<br/>Issue Type}
    D --> E[Delivery]
    D --> F[Returns & Refunds]
    D --> G[Product Support]
    D --> H[Billing]
    D -->|fallback| I[Customer Care]
    E & F & G & H & I --> J[Slack message<br/>to the team]
    J --> K[(Google Sheets<br/>Status: Notified)]
    C --> L{Priority<br/>Urgent?}
    L -->|yes| M[Slack alert<br/>to supervisors]
    C --> N[Confirmation email<br/>to the customer]
```

1. **Receive:** Jotform sends the submission to n8n by webhook.
2. **Clean:** an Edit Fields node joins the customer's names and adds a ticket ID and timestamp.
3. **Save:** the ticket is written to Google Sheets with the status `New` before any routing happens.
4. **Route:** a Switch node reads the issue type and picks a department.
5. **Notify:** the team's Slack channel receives the ticket details.
6. **Record:** the same row is updated with the department and the status `Notified`.
7. **Escalate:** if the priority is Urgent, a supervisor channel is alerted with a response deadline.
8. **Confirm:** the customer receives an email with their ticket ID and a copy of their message.

### Routing rules

| Department | Issue types |
| --- | --- |
| Delivery | Delayed delivery, missing delivery, tracking issue |
| Returns & Refunds | Refund request, exchange request, wrong item received |
| Product Support | Damaged product, product issue |
| Billing | Payment problem, duplicate charge, billing question |
| Customer Care (fallback) | General enquiry, other, anything unrecognised |

### Urgent escalation

| Target | Time |
| --- | --- |
| Someone confirms they own the ticket | Within 30 minutes |
| First response to the customer | Within 1 hour |

The one-hour target gives a support agent or engineer time to review the request, research it and contact the customer with an answer or an update. It is an internal target, so the customer's email does not promise it.

## Design decisions

- **Save first, route second.** A ticket is on record even if the Slack step fails.
- **A fallback route.** An unrecognised issue type goes to Customer Care instead of being dropped.
- **Normalised matching.** Issue types are trimmed and lowercased before the Switch compares them. Without this, valid requests such as "Missing delivery" were falling through to the fallback.
- **Extras never block routing.** If the escalation alert or confirmation email fails, the ticket still goes to its team.

## Testing

All five routes were tested with live form submissions. Each one produced the correct Slack message, the right department in the sheet, and the status `Notified`. The escalation was tested with urgent and non-urgent tickets, and the confirmation email was received in a real inbox.

## Problems solved during the build

| Problem | Fix |
| --- | --- |
| Jotform could not reach n8n on localhost | Exposed n8n through an ngrok tunnel with a fixed domain |
| Google sign-in returned `403 access_denied` | Added a test user and registered the ngrok redirect URI in Google Cloud |
| Valid requests went to the fallback route | Trimmed and lowercased the issue type before matching |
| Tickets stopped saving after the sheet's column names changed | Refreshed and remapped the columns in all six Google Sheets nodes |
| Slack channel list would not load | Added the `channels:read` scope and reinstalled the app |

## Run it yourself

1. In n8n, import [`workflow.json`](workflow.json). Account details have been removed, so every ID below needs your own value.
2. Create a Jotform form with these fields: Customer Name (first and last), Customer Email, Order Number, Issue Type, Order Status, Priority, Customer Message. Replace `YOUR_JOTFORM_ID` in the trigger.
3. Create a Google Sheet with a tab named `Tickets`, and paste this as the header row (split on commas). The workflow expects these exact names:

   ```csv
   Ticket ID,Submitted At,Customer Name,Customer Email,Order Number,Issue Type,Order Status,Priority,Customer Message,Department,Status
   ```

4. Replace `YOUR_GOOGLE_SHEET_ID` in all six Google Sheets nodes.
5. Create these Slack channels and invite your Slack app to each: `delivery-team`, `returns-refunds-team`, `product-support-team`, `billing-team`, `customer-care-team`, `urgent-escalations`.
6. Add your Jotform, Google Sheets, Slack and Gmail credentials to the nodes.
7. If n8n runs locally, expose it with a tunnel such as ngrok so Jotform can reach the webhook.

## Known limitation

Ticket IDs are built from the date and time to the second, so two requests arriving in the same second would share an ID.

## Next improvements

- Remind teams about tickets that stay open too long
- Classify free-text messages with AI before routing
- Alert on failed runs with an n8n error workflow

## About

Built by [Aminat Ajagbe](https://github.com/A3AJAGBE) for the TechCrush AI Automation program.
