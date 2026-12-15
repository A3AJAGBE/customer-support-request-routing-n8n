# Customer Support Request Routing (n8n)

An n8n workflow that takes a customer support form submission, logs it as a ticket, works out which department owns it, and alerts that team in Slack. When the form doesn't say enough to route a ticket, AI reads the message and suggests a team. Urgent tickets are also escalated to a supervisor channel, and every customer gets a confirmation email with their ticket ID.

**Stack:** n8n · Jotform · Google Sheets · Slack · Gmail · Google Gemini · ngrok

![n8n workflow](docs/workflow.png)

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
    D -->|no match| P[Gemini suggests<br/>a team]
    P --> Q{Confidence<br/>80% or more?}
    Q -->|yes| R[Suggested team]
    Q -->|no, or AI failed| I[Customer Care]
    E & F & G & H & I & R --> J[Slack message<br/>to the team]
    J --> K[(Google Sheets<br/>Status: Notified)]
    C --> L{Priority<br/>Urgent?}
    L -->|yes| M[Slack alert<br/>to supervisors]
    C --> N[Confirmation email<br/>to the customer]
```

1. **Receive:** Jotform sends the submission to n8n by webhook.
2. **Clean:** an Edit Fields node joins the customer's names and adds a unique ticket ID and timestamp.
3. **Save:** the ticket is written to Google Sheets with the status `New` before anything else happens.
4. **Confirm:** the customer receives an email with their ticket ID and a copy of their message.
5. **Escalate:** if the priority is Urgent, a supervisor channel is alerted with a response deadline.
6. **Route:** a Switch node reads the issue type and picks a department.
7. **Triage:** if no department matches, Gemini reads the message and suggests one.
8. **Notify:** the team's Slack channel receives the ticket details, including the AI's reasoning if it was used.
9. **Record:** the same row is updated with the department and the status `Notified`.

### Routing rules

| Department | Issue types |
| --- | --- |
| Delivery | Delayed delivery, missing delivery, tracking issue |
| Returns & Refunds | Refund request, exchange request, wrong item received |
| Product Support | Damaged product, product issue |
| Billing | Payment problem, duplicate charge, billing question |
| AI triage, then Customer Care if unsure | General enquiry, other, anything unrecognised |

### Urgent escalation

| Target | Time |
| --- | --- |
| Someone confirms they own the ticket | Within 30 minutes |
| First response to the customer | Within 1 hour |

The one-hour target gives a support agent or engineer time to review the request, research it and contact the customer with an answer or an update. It is an internal target, so the customer's email does not promise it.

### AI triage

Customers often choose "Other" for a problem that belongs to a specific team. For those tickets only, Gemini returns a team, a confidence score and a short reason. A code step then decides what to do with the answer:

| AI result | What happens |
| --- | --- |
| Valid team, 80% confidence or more | Goes to that team, with the reason shown in Slack |
| Below 80% | Goes to Customer Care with the AI's best guess |
| Error, invalid reply or unknown team | Goes to Customer Care for a manual check |

Examples from live tests (the first two used an earlier Gemini model):

| Message | AI suggestion | Routed to |
| --- | --- | --- |
| When will I receive my order? | Delivery, 90% | Delivery |
| I was charged twice for one order | Billing, 95% | Billing |
| The blender I bought stopped working after two days | Product Support, 100% | Product Support |
| I'm not happy, please help | Customer Care, 30% | Customer Care |

## Design decisions

- **Rules first, AI second.** When the form gives a clear issue type, fixed rules route the ticket. AI is only used where the rules can't decide.
- **The AI suggests, the code decides.** Its answer must name a known team and pass the confidence threshold, and the prompt tells it to ignore instructions inside customer messages.
- **Only what the AI needs.** Gemini receives the message and order status, not the customer's name or email address.
- **Customer email before AI.** The confirmation goes out before triage, so a slow AI reply never delays the customer.
- **Save first, route second.** A ticket is on record even if the Slack step fails.
- **No dropped tickets.** If neither the rules nor the AI can choose a team, the ticket goes to Customer Care.
- **Normalised matching.** Issue types are trimmed and lowercased before the Switch compares them. Without this, valid requests such as "Missing delivery" were falling through to the fallback.
- **Extras never block routing.** If the escalation alert or confirmation email fails, the ticket still goes to its team.

## Testing

All five routes were tested with live form submissions. Each one produced the correct Slack message, the right department in the sheet, and the status `Notified`. The escalation was tested with urgent and non-urgent tickets, and the confirmation email was received in a real inbox.

AI triage was tested with live submissions that reached Delivery, Billing, Product Support and Customer Care. During testing the first Gemini model was unavailable several times, and every affected ticket still reached Customer Care.

## Problems solved during the build

| Problem | Fix |
| --- | --- |
| Jotform could not reach n8n on localhost | Exposed n8n through an ngrok tunnel with a fixed domain |
| Google sign-in returned `403 access_denied` | Added a test user and registered the ngrok redirect URI in Google Cloud |
| Valid requests went to the fallback route | Trimmed and lowercased the issue type before matching |
| Tickets stopped saving after the sheet's column names changed | Refreshed and remapped the columns in all six Google Sheets nodes |
| Gemini was slow or unavailable, in one case holding a ticket for almost seven minutes | Added retries and moved to the lighter `gemini-3.5-flash-lite`, which answered the next two tests in under four seconds |
| The confirmation email waited for the AI reply | Moved the email ahead of routing |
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
6. Add your Jotform, Google Sheets, Slack, Gmail and Google Gemini credentials to the nodes.
7. If n8n runs locally, expose it with a tunnel such as ngrok so Jotform can reach the webhook.

## Known limitations

- Retries help with short outages, but a long Gemini delay can still hold up an unclear ticket. Tickets with a clear issue type are not affected.
- The AI's confidence score is its own estimate. The 80% threshold should be reviewed against real tickets.
- With real customer data, use Gemini's paid tier, because Google can use free-tier content to improve its products.

## Next improvements

- Remind teams about tickets that stay open too long
- Record which tickets were routed by AI, to measure how often it is right
- Alert on failed runs with an n8n error workflow

## About

Built by [Aminat Ajagbe](https://github.com/A3AJAGBE) for the TechCrush AI Automation program.
