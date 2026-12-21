# BigBrotherStudio

**An AI-powered practice-management platform for tax and accounting firms: one shared, always-up-to-date record for every client, a clear view of who is doing what, and AI that turns emails, chats and meetings into a searchable client history.**

![Status: in production](https://img.shields.io/badge/status-in%20production-2e7d32)
![Source: private](https://img.shields.io/badge/source-private-555555)
![Interface: English and Italian](https://img.shields.io/badge/interface-English%20%7C%20Italian-1f3a5f)
![Functions documented: 115](https://img.shields.io/badge/functions%20documented-115-1f3a5f)

> **This repository is a product overview.** BigBrotherStudio is a commercial product and its source code is
> private and not available. What is public: a detailed description of every function and the problem it
> solves, and screenshots filled with invented demo data.

![Client list with VAT and bookkeeping status for every client](screenshots/client-list.png)

---

## At a glance

| | |
|---|---|
| **Used by** | 8 professional firms (December 2026), the largest with 500+ clients |
| **Client-meeting preparation** | from 10–20 minutes to under a minute (about 80% less), roughly 4–8 hours saved per consultant per week (pilot observation, [details below](#results)) |
| **Speaker recognition in meeting transcripts** | 96% of sentences assigned to the right voice on 12 test conversations with 2–4 people |
| **Isolation between firms** | 24,156 cross-firm access attempts in a security review, all blocked |
| **Scope** | 115 functions in 12 modules, all described in [docs/FEATURES.md](docs/FEATURES.md) |

---

## The problem

Tax and accounting firms often run hundreds of clients with a small team. Working inside a 19-person firm,
I saw the same issues every day:

- **No overview.** The owner could not see at a glance where each client stood on VAT and bookkeeping, or who was falling behind.
- **Work handed out by voice.** One-off tasks ("prepare the lease contract by Friday") were assigned verbally or in scattered messages, and got lost.
- **Client knowledge locked in personal inboxes.** Emails, WhatsApp chats and documents were spread across 19 mailboxes and phones, so preparing a client meeting meant 10–20 minutes of searching.

## The solution

One shared record per client, kept up to date automatically, with clear ownership of every client and every task.

```mermaid
flowchart LR
    E["Client emails<br/>(Gmail, read-only)"] --> R
    W["WhatsApp Business chats<br/>(daily summary, pending approval)"] --> R
    M["Client meetings<br/>(live transcript + summary)"] --> R
    P["Pasted conversations<br/>(chats, SMS, call notes)"] --> R
    X["Excel client list<br/>(AI import)"] --> R
    D["Documents<br/>(folders and task files)"] --> R
    R(("One shared<br/>client record")) --> O["Owner dashboard<br/>late VAT and bookkeeping"]
    R --> T["Tasks with<br/>a review step"]
    R --> A["AI answers from the<br/>client's own documents,<br/>with sources"]
    R --> Y["AI-drafted replies and tasks<br/>(a person always confirms)"]
```

## What it does

Every function is described in detail, with the problem it solves and who benefits, in
**[docs/FEATURES.md](docs/FEATURES.md)**.

| Module | What it covers | Functions |
|---|---|---|
| [Firm workspace, people and access](docs/FEATURES.md#1-firm-workspace-people-and-access) | Sign-up, invitations prepared before people join, roles, three visibility levels, colleague access, optional features per firm, usage allowances, Italian/English interface, activity log | 18 |
| [Clients and accounting status](docs/FEATURES.md#2-clients-and-accounting-status) | Client records, VAT and bookkeeping indicators with real filing-calendar rules, month ruler, "the eye" to hide data, assignments, recycle bin | 11 |
| [Dashboards](docs/FEATURES.md#3-dashboards) | Late clients per person, workload by accounting type, review queue, "today's tasks", two-click status updates | 8 |
| [Tasks](docs/FEATURES.md#4-tasks) | Tasks with deadlines and priorities, review and send-back loop, private tasks, documents, comments, personal folders, notification bell | 10 |
| [Client documents](docs/FEATURES.md#5-client-documents) | Folder trees per client, whole-folder upload, task documents filed automatically, safe preview and download | 5 |
| [Communications history](docs/FEATURES.md#6-communications-history) | One timeline per client across email, phone, meetings and WhatsApp, fixed summary structure, per-person tabs, search and "go to day" | 10 |
| [AI features](docs/FEATURES.md#7-ai-features) | AI import from any spreadsheet, automatic email summaries, pasted conversations, live meeting transcription with speaker recognition, "Find the answer", AI assistant per client, WhatsApp summaries | 18 |
| [Email workspace](docs/FEATURES.md#8-email-workspace) | Read-only mailbox connection, inbox of registered client emails, tasks and replies drafted by AI, attachments, send only on confirmation | 11 |
| [Platform owner console](docs/FEATURES.md#9-platform-owner-console) | Per-firm configuration, interface preview per person, pause, block, deletion, support without seeing any client data | 10 |
| [Background automations](docs/FEATURES.md#10-background-automations) | Mailbox checks every 10 minutes in office hours, nightly clean-up that enforces retention promises | 4 |
| [Public website and legal pages](docs/FEATURES.md#11-public-website-and-legal-pages) | Home page with presentation video, privacy policy and terms in two languages, status pages | 3 |
| [Trust, privacy and security](docs/FEATURES.md#12-trust-privacy-and-security) | Firm isolation, read-only by design, AI that only proposes, no training on client data, EU storage, fair-use limits, accessibility | 7 |

### Highlights

- **Accounting status at a glance.** Each client carries two dates (VAT and bookkeeping up to date). "Late" follows the real filing calendar (monthly VAT checked on the 10th, quarterly VAT on the first day of the second month after the quarter) and shows how many months behind. Updating a status takes two clicks.
- **The owner's dashboard.** Late clients per collaborator, the ten clients furthest behind, tasks waiting for review, workload by accounting type, and which colleague mailboxes are connected (never their content).
- **Tasks with a review step.** Assigned → In progress → Ready for review → Completed, with "send back" and an explanation that stays at the top of the task; documents, comments, private tasks, personal folders and a live notification bell.
- **Client emails summarised automatically.** Each person can connect their Gmail read-only. Only emails exchanged with a client's exact address are opened; everything else is ignored and nothing about it is stored. Every summary has the same sections: From, To, Subject, Documents, Topics, Summary.
- **Meetings that write themselves up.** Live transcription in the browser, voices recognised on the computer, a structured summary at the end that the consultant reviews and publishes to the client's history. The audio is never stored.
- **"Find the answer" during the meeting.** The AI proposes the question being discussed and answers it from the client's own documents, quoting the file, page and passage; only if the documents do not contain it does it search the web, with a cleaned general topic and never the client's data.
- **An AI assistant per client.** Ask anything about one client's documents and get answers with sources.
- **AI drafts, people decide.** The AI drafts tasks from emails, replies and new emails to clients; nothing is created or sent until a person edits and confirms.
- **Imports that respect existing data.** Any spreadsheet layout, explained to the AI in plain words; duplicates detected, existing clients completed without overwriting anything, staff found in the file created as invited colleagues.

## Screenshots

Real screens of the product, filled with invented demo data: the firm, people, clients, documents and email
addresses are fictional.

**Client list** (the screenshot at the top of this page). For each client, VAT and bookkeeping status over
the last twelve months (missing months flagged in red, with how far behind), the lead collaborator, accounting
type, handling difficulty and open tasks. Filters by team member, status and accounting type; clients can be
imported from Excel.

**Client communications, summarised automatically.** Emails read from a staff member's mailbox (read-only,
client emails only) and WhatsApp chats are filed in the client record with the documents attached, mentioned
or requested, the topics, who said what and a short summary. Filter by person or channel, search, or jump to
a day.

![Automatic summaries of a client email and a WhatsApp chat](screenshots/communications.png)

**Client meeting with "Find the answer".** The meeting is transcribed live with speaker labels. When the
client asks a question, "Find the answer" replies from the client's own documents and shows the sources with
page numbers and the quoted text.

![Live meeting transcript with an answer drawn from the client's documents](screenshots/meeting-find-the-answer.png)

## Why it matters

- **For the owner:** for the first time, a firm-wide view of which clients are behind and who is overloaded, without asking anyone.
- **For the consultants:** a client's whole story (emails, chats, meetings, documents, open tasks) on one page, so meeting preparation drops from minutes of searching to a quick read.
- **For the clients:** questions answered during the meeting, with evidence from their own documents, and requests that become tracked tasks instead of forgotten emails.
- **For the firm's reputation:** confidential data stays private by design: read-only mailbox access, AI that never acts on its own, no training on client data, storage in the EU.

## Trust and privacy by design

- **Each firm's data is completely separate**, enforced by the system itself rather than just hidden in the screens, and covered by automated tests.
- **Mailboxes are read-only by default.** Sending is a separate permission each person may grant, and every email still needs the person to press "Send" and confirm.
- **The AI only proposes.** Imports pass through a human preview, summaries of pasted and recorded conversations are checked before saving, and content of emails and documents is treated as data, never as instructions.
- **Staff privacy:** before connecting a mailbox, each person reads and confirms a privacy notice stating that the data is never used to monitor their work; the owner sees only whether a mailbox is connected.
- **Minimal retention:** audio is never stored, the full text of emails is read on demand and never saved, technical mailbox identifiers are deleted within 30 days, and unpublished recordings after 30 days.

## Results

- **Used by 8 professional firms** (December 2026), the largest with 500+ clients.
- **Client-meeting preparation cut by about 80%:** from 10–20 minutes to under a minute per meeting, saving each consultant about 4–8 hours a week.

How these figures were obtained: the preparation time was observed in the first firm (19 people), comparing
how long staff spent gathering emails and documents before a client meeting with the time needed to read
the client record in the platform. The weekly saving is that difference multiplied by a consultant's typical
load of about 24 one-hour client meetings a week. It is a pilot observation in one firm, not a controlled
study. The speaker-recognition figure in the table above comes from test conversations, not from day-to-day
use.

## My role

**Founder and product owner (October 2026 – present).** I designed and built BigBrotherStudio:

- **Problem discovery** inside the firm where it started, by watching how owner and staff actually worked.
- **Product design:** a living specification with every rule, permission and acceptance criterion, written in plain language and kept up to date with each change.
- **Development by directing AI coding agents:** I defined the product, the rules, the data model and the acceptance checks, and reviewed every change.
- **Trust and compliance:** privacy notices for firms and staff, read-only mailbox design, and a full security review across five areas, which I led.
- **Go-to-market:** onboarding of the first firms and the cost model for offering it to other firms.

## How it was built

A web application with AI features, usable from any browser on computers, tablets and phones, with data hosted
in the EU. Quality is guarded by more than 2,600 automated tests, including tests of firm isolation and
permissions.

## Roadmap

Built and waiting for external approval:
- **WhatsApp Business daily summaries:** built and tested, switched on once the WhatsApp platform approves the integration.
- **Sending replies and new emails from the product:** built; switched on firm by firm while the mailbox provider's approval of the sending permission is completed. Until then, AI drafts are copied and sent from Gmail.

Planned:
- Transcription and summary of WhatsApp voice messages.
- Automatic bookkeeping proposals from invoices and bank statements, for a person to review.
- Self-service subscriptions for new firms.

## License and notice

© 2026 Nicolò Farruggio. All rights reserved. BigBrotherStudio is a commercial product: **its source code is
private and is not available**, and no licence to use, copy or modify it is granted. This repository contains
only a product description and screenshots with invented demo data. See [LICENSE](LICENSE).

## Author

**Nicolò Farruggio**, founder and product owner, on
[LinkedIn](https://www.linkedin.com/in/nicol%C3%B2-giuseppe-farruggio). A live demo is available on request.
