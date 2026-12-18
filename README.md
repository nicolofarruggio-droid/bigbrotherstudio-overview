# BigBrotherStudio

**An AI-powered practice-management platform for tax and accounting firms.** Website: [bigbrotherstudio.com](https://bigbrotherstudio.com)

> This repository is a product overview. The source code is private: BigBrotherStudio is a commercial product.

## The problem

Working inside a 19-person accounting firm, I saw the same issues every day:

- the owner could not see at a glance where each client stood on VAT and bookkeeping;
- tasks were handed out verbally and got lost;
- client emails and documents were scattered across 19 personal inboxes, so preparing a client meeting meant 10–20 minutes of searching.

## The solution

One shared record per client, kept up to date automatically, and a clear view of who is doing what.

**Running the firm**
- Owner dashboard: late VAT and bookkeeping, by client and by staff member.
- Tasks with deadlines, priorities, documents, comments and a review step ("ready for review", "sent back" with a comment).
- Roles and three visibility levels between colleagues; client document folders and full history.
- Multi-firm platform: each firm's data is isolated at database level.

**AI features**
- Summaries of client emails, read from Gmail with read-only access (client emails only), filed in the client record.
- Paste a conversation (email, WhatsApp, SMS) and get it summarised into the record.
- Live transcription of client meetings with speaker recognition, a summary at the end, and on-demand answers drawn from the client's documents with sources.
- AI import of a firm's full client list from Excel, with all client details, in a couple of minutes.

## Screenshots

Real screens of the product, filled with invented demo data: the firm, people, clients, documents and email addresses are fictional.

**Client list.** For each client, VAT and bookkeeping status over the last twelve months (missing months flagged in red, with how far behind), the staff member in charge, accounting type, handling difficulty and open tasks. Filters by team member, status and accounting type; clients can be imported from Excel.

![Client list with VAT and bookkeeping status](screenshots/client-list.png)

**Client communications, summarised automatically.** Emails read from a staff member's mailbox (read-only access, client emails only) and WhatsApp chats are filed in the client record with the documents attached, mentioned or requested, the topics, who said what and a short summary. Filter by channel or search across them.

![Automatic summaries of a client email and a WhatsApp chat](screenshots/communications.png)

**Client meeting with "Find the answer".** The meeting is transcribed live with speaker labels. When the client asks a question, "Find the answer" replies from the client's own documents and shows the sources with page numbers and the quoted text.

![Live meeting transcript with an answer drawn from the client's documents](screenshots/meeting-find-the-answer.png)

## Results

- **Used by 8 professional firms** (December 2026), the largest with 500+ clients and €600k+ revenue.
- **Client-meeting preparation cut by ~80%**: from 10–20 minutes to under a minute per meeting, saving each consultant about 4–8 hours a week.

How these figures were obtained: the preparation time was observed in the first firm (19 people, 500+ clients), comparing how long staff spent gathering emails and documents before a client meeting with the time needed to read the client record in the platform. The weekly saving is that difference multiplied by a consultant's typical load of about 24 one-hour client meetings a week. It is a pilot observation in one firm, not a controlled study.

## How it is built

- Web app with Next.js, PostgreSQL on Supabase (EU data hosting) and Vercel; Claude API for the AI features; Gmail API with read-only access.
- Firm isolation enforced in the database with row-level security, and covered by automated tests (2,200+ tests in total, including database tests that run the real migrations).
- Built by directing AI coding agents (Claude Code): I defined the product, the rules, the data model and the acceptance checks, and reviewed every change.

## My role

Founder and product owner (October 2026 – present): problem discovery inside the firm, product design, development with AI coding agents, onboarding of the first firms.

## Contact

A demo is available on request: see my GitHub profile for contact links.
