# BigBrotherStudio: complete feature catalogue

Every function of the product, grouped by module. For each one: **what it does**, **the problem it solves**,
**who benefits** and, where a figure exists, the **measured effect**. Figures marked *test* come from
test runs, not from day-to-day use.

> The source code is private. This page describes behaviour only; screenshots in the
> [README](../README.md) use invented demo data.

**Who is who in this document**

| Role | Who they are |
|---|---|
| **Owner / admin** | The head of the tax or accounting firm and anyone they make an admin. Sees the whole firm. |
| **Collaborator** | An accountant or assistant of the firm. Sees their own clients (or more, if the admin allows it). |
| **Platform owner** | The operator of the platform (the author). Configures and supports firms without ever seeing their client data. |

## Contents

| # | Module | Functions |
|---|---|---|
| 1 | [Firm workspace, people and access](#1-firm-workspace-people-and-access) | 18 |
| 2 | [Clients and accounting status](#2-clients-and-accounting-status) | 11 |
| 3 | [Dashboards](#3-dashboards) | 8 |
| 4 | [Tasks](#4-tasks) | 10 |
| 5 | [Client documents](#5-client-documents) | 5 |
| 6 | [Communications history](#6-communications-history) | 10 |
| 7 | [AI features](#7-ai-features) | 18 |
| 8 | [Email workspace](#8-email-workspace) | 11 |
| 9 | [Platform owner console](#9-platform-owner-console) | 10 |
| 10 | [Background automations](#10-background-automations) | 4 |
| 11 | [Public website and legal pages](#11-public-website-and-legal-pages) | 3 |
| 12 | [Trust, privacy and security](#12-trust-privacy-and-security) | 7 |
| | **Total** | **115** |

---

## 1. Firm workspace, people and access

A firm signs up once and gets a completely private workspace. The admin prepares it with the people
who will use it, decides what each person can see and switches optional features on or off.

### 1.1 Firm sign-up
- **What it does:** a short form (firm name, first name, surname, email, personal password) or "Sign in with Google". After the email address is confirmed, the firm is created and the person who registered it becomes its first admin. Firm names are unique across the platform (ignoring capitals, accents and punctuation) and stay reserved for that firm.
- **Problem it solves:** a firm can start alone, in minutes, without installing anything or talking to a salesperson; nobody can impersonate a firm by registering the same name.
- **Who benefits:** firm owners.

### 1.2 Sign-in and account safety
- **What it does:** everyone signs in with their own email and personal password (at least 10 characters) or with Google; the same email is always one account. "Forgot password?" sends a reset link. Links in emails only act after the person presses "Confirm" on the page, so email scanners cannot use them up and a forwarded link cannot silently sign someone into another account.
- **Problem it solves:** no shared office passwords; secure access from any browser.
- **Who benefits:** everyone in the firm.

### 1.3 "Set up the firm" checklist
- **What it does:** until the firm is ready, the dashboard shows the steps to start (add people, import clients, assign clients, send invitations), each with a written status ("Done", "To do", "3 clients to assign") and a button that does it. It disappears when everything is done or can be hidden.
- **Problem it solves:** new firms know exactly what to do next and reach a working setup on day one.
- **Who benefits:** owners and admins.

### 1.4 Add people before they join
- **What it does:** the admin adds people (first name, surname, email, role), up to 30 rows at a time, and chooses whether to send the invitation now or later. The result is reported row by row; rows to fix stay in the form with the reason.
- **Problem it solves:** the admin can build the whole firm (clients, assignments, tasks) before colleagues ever sign in, instead of waiting for each person to register.
- **Who benefits:** admins; collaborators find their area ready on first sign-in.

### 1.5 People waiting for their first sign-in
- **What it does:** a person added by the admin already exists: they can be lead of clients, receive tasks, give or receive colleague access and appear in client communications, but they cannot see or do anything until they accept. The list shows each invitation's status ("not sent yet", "sent on …, expires on …", "expired: send it again") with "Send invitation", "Edit" and "Remove" (their clients go back to "To assign"), plus "Send the invitation to everyone waiting". People who never sign in are removed automatically after 30 days.
- **Problem it solves:** clear control over who is still missing, without losing the work prepared for them.
- **Who benefits:** admins.

### 1.6 Invitations, acceptance and refusal
- **What it does:** the invitation email states the firm, the role, the address to sign in with and how many clients are already waiting; the link is valid for 7 days. From it the person chooses a password (or uses Google with the invited address) and lands in their ready-made area. Anyone signing in without the link is taken to an "Accept the invitation" page. A person can also refuse an invitation: they leave the firm and keep their own account.
- **Problem it solves:** smooth onboarding, and no admin can lock somebody else's account inside their firm.
- **Who benefits:** invited collaborators and admins.

### 1.7 People found in the import file
- **What it does:** when the client import finds collaborators who are not yet in the firm, it creates them as people waiting for their first sign-in, already lead of their clients but without an email. A "To complete" section lets the admin type all missing emails and surnames in one form, with "Save and send invitation". "Merge with…" folds a duplicate person into another one, moving all their clients, history, access rights and communications.
- **Problem it solves:** the staff list is rebuilt from the same spreadsheet as the clients, with no retyping and no duplicate people.
- **Who benefits:** admins.

### 1.8 Roles and user management
- **What it does:** two roles, admin (any number) and collaborator (any number). The admin changes roles and deactivates or reactivates people; people with history are deactivated, never deleted. The firm always keeps at least one active admin. A deactivated person who still follows clients remains visible in the dashboard so their clients can be reassigned.
- **Problem it solves:** staff turnover is handled without losing history or leaving clients without an owner.
- **Who benefits:** owners and admins.

### 1.9 Visibility between collaborators
- **What it does:** a firm-wide setting with three levels: *own clients only* (default), *whole firm, read-only*, or *whole firm, full access*. Inviting, roles, settings and assigning clients always stay with admins. Every change is logged with the old and new value.
- **Problem it solves:** each firm can match its own culture, from strict separation to full teamwork, and change it at any time.
- **Who benefits:** owners, collaborators.

### 1.10 Colleague access ("A can access B's space")
- **What it does:** on top of the general setting, the admin can let one collaborator into another collaborator's clients and tasks, *view only* or *can work*. The person whose space is shared sees who has access; access is removed when someone is deactivated.
- **Problem it solves:** cover for holidays, sick leave or peak periods without opening the whole firm.
- **Who benefits:** collaborators and admins.

### 1.11 Who can create tasks
- **What it does:** the admin chooses whether tasks can be created by admins only, by collaborators for themselves only, or by everyone for everyone (the default).
- **Problem it solves:** firms with a strict hierarchy and firms with a flat team both fit.
- **Who benefits:** owners.

### 1.12 Firm settings
- **What it does:** delay thresholds for VAT and bookkeeping (1 to 12 months), the firm's details used in the staff privacy notice, and the "danger zone" for deleting the firm.
- **Problem it solves:** "late" means what the firm decides it means.
- **Who benefits:** owners and admins.

### 1.13 Accounting types
- **What it does:** each firm keeps its own list of accounting types (for example ordinary, simplified, flat-rate). Types are created by hand, from the import or with "New type…" in a client form; "Rename or merge" renames a type for all its clients or merges two types, showing how many clients move. A type in use cannot be deleted. New firms start from a default list chosen by the platform owner.
- **Problem it solves:** clean, consistent categories even after importing messy spreadsheets.
- **Who benefits:** admins.

### 1.14 Optional features per firm
- **What it does:** features that change how people work (tasks, several collaborators per client, completing existing clients on import, recordings, WhatsApp, document folders, AI assistant) can be switched on or off per firm. A new way of working arrives switched off for firms already using the product; switching off never deletes data, which comes back when the feature is switched on again.
- **Problem it solves:** updates without surprises: no firm wakes up to a changed workflow.
- **Who benefits:** owners and admins.

### 1.15 Usage allowances and add-on packs
- **What it does:** each account sees its monthly AI usage ("Requests this month: X of Y"), with a warning from 80%; non-admins are told to ask an admin, admins get a link to add capacity. Admins add monthly packs for all accounts or selected ones; packs renew automatically until removed, and a new account gets the pack most colleagues have. The firm's document storage use is shown with the same early warning.
- **Problem it solves:** predictable usage, no sudden blocks in the middle of a busy week.
- **Who benefits:** admins and every account holder.

### 1.16 Firm deletion with a 30-day safety window
- **What it does:** the admin types the firm name to confirm. The firm is then "being deleted" for 30 days: nobody works in it, admins see the final date and "Cancel deletion", and admins receive an email at each step. After 30 days everything is erased (clients, history, communications, documents, mailbox permissions, accounts of the firm's people).
- **Problem it solves:** a firm can leave cleanly, and an accidental request can be undone.
- **Who benefits:** owners.

### 1.17 Italian and English interface
- **What it does:** a language switch on every page, including public and legal pages. First-time visitors see Italian from Italy and English from anywhere else; the choice is remembered. Everything the product writes is translated, with localised dates and numbers. AI summaries are written in each person's language.
- **Problem it solves:** international staff and reviewers can use the product; English-speaking colleagues get English summaries.
- **Who benefits:** everyone.

### 1.18 Activity log
- **What it does:** sensitive actions (people, roles, access rights, settings, assignments, imports, deletions, emails sent) are recorded with who, when and the value before and after. For documents only identifiers and sizes are logged, never file names or content.
- **Problem it solves:** accountability and traceability in a firm that handles third-party data.
- **Who benefits:** owners, admins and the platform owner (for support).

---

## 2. Clients and accounting status

The heart of the product: one shared record per client and two indicators that say how far the work is
up to date.

### 2.1 Client record
- **What it does:** company name, one or more owners (the first is the main one), linked email addresses (including certified email addresses), phone numbers (up to 20, landline and mobile, stored in international format and tappable to call), tax code and VAT number, number of employees, revenue, handling difficulty (easy, medium, hard), accounting type, VAT settlement frequency (monthly or quarterly), internal notes, aliases and status. Empty fields show "-". A stable display name ("Company — Main owner") identifies the client everywhere.
- **Problem it solves:** all the information about a client lives in one place instead of in personal spreadsheets.
- **Who benefits:** everyone in the firm.

### 2.2 Shared-owner and shared-contact warnings
- **What it does:** when two clients have the same owner, or an email address or phone number is linked to several clients, the record says so ("Also linked to …") without blocking.
- **Problem it solves:** owners with several companies are recognised, and messages are not attached to the wrong company by mistake.
- **Who benefits:** collaborators.

### 2.3 Client list
- **What it does:** a table with client, owners, lead, VAT status, bookkeeping status, employees, accounting type, handling difficulty and open tasks. Search by name, owner, email or VAT number; filters by team member, status ("late", "not set") and accounting type (only types that have clients); sort by any column, with empty values always last. Select several clients to "Assign to…" or delete them.
- **Problem it solves:** the owner sees the whole portfolio, and who is behind, on one screen.
- **Who benefits:** owners and collaborators.

### 2.4 "The eye": choose which data to show
- **What it does:** an eye button lists every piece of client data with a checkbox. The admin hides data for the whole firm, a collaborator only for themselves. Hidden data disappears everywhere: columns, record, search, filters, forms, dashboard, import and what is sent to the AI. Values are kept and come back when the data is shown again.
- **Problem it solves:** each firm shows only what it actually uses, and sensitive fields (revenue, tax codes) can be kept out of sight and out of the AI.
- **Who benefits:** owners and collaborators.

### 2.5 VAT and bookkeeping status indicators
- **What it does:** each client has two dates: how far VAT is up to date and how far bookkeeping is up to date, set with a month picker (or an exact date). An indicator can be "not applicable" (for example no periodic VAT) and a client with no date shows "not set". Every change keeps who, when, the old and the new value, visible in the client's date history.
- **Problem it solves:** the owner no longer has to ask each colleague where each client stands.
- **Who benefits:** owners, collaborators.

### 2.6 Late-detection rules
- **What it does:** a client is "late" when a date is older than the firm's threshold. For VAT with a known settlement frequency the real calendar applies instead: monthly clients are checked on the 10th of each month, quarterly clients on the first day of the second month after the quarter. Next to a late date the product writes how many months behind it is ("July 2026 · 2 months late"). The same rule is used in the list, the record and the dashboard.
- **Problem it solves:** "late" reflects real filing deadlines, not a vague feeling.
- **Who benefits:** owners and collaborators.

### 2.7 Month ruler
- **What it does:** next to each date, twelve small marks show the last twelve months: filled up to the month that is done, red stripes for missing months, empty for months not yet due, a long mark for the month the date must reach today. A legend explains it; the month and the delay are always also written in words.
- **Problem it solves:** the state of a client is readable at a glance, without doing date arithmetic.
- **Who benefits:** everyone.

### 2.8 Assigning clients
- **What it does:** each client has a lead collaborator. The admin assigns and reassigns from the record or in bulk; unassigned clients appear as "To assign". The full assignment history is kept. Clients can also be assigned to people who have not signed in yet.
- **Problem it solves:** every client has a named owner inside the firm.
- **Who benefits:** owners and admins.

### 2.9 Several collaborators per client
- **What it does:** optional feature. In the client record the admin adds collaborators, chooses the lead ("Make lead") or removes someone; if the lead is removed, whoever has followed the client longest takes over. People who follow the same client can see who else follows it.
- **Problem it solves:** clients handled by a team (for example payroll plus bookkeeping) are modelled correctly.
- **Who benefits:** admins and collaborators.

### 2.10 New client and editing details
- **What it does:** a form for new clients (with lead, phones separated by commas, accounting type chosen from the firm's list or "New type…") and "Edit details" on each record, also to fill in fields left empty after an import.
- **Problem it solves:** quick data entry and easy completion of imported data.
- **Who benefits:** admins.

### 2.11 Safe deletion and recycle bin
- **What it does:** deleting one or many clients shows exactly what will go with them (tasks and documents, communications, date history), with "Cancel" focused by default. Deleted clients go to a 30-day bin, where the admin sees who deleted them and when, and can restore them, delete them now or empty the bin. After 30 days they are erased automatically.
- **Problem it solves:** no irreversible mistakes with client data.
- **Who benefits:** admins.

---

## 3. Dashboards

### 3.1 Overview tiles
- **What it does:** tiles for "Clients late on VAT", "Clients late on bookkeeping" and "Dates not set", each with "See which", which opens the client list already filtered and sorted.
- **Problem it solves:** the owner sees the firm's backlog in seconds.
- **Who benefits:** owners and collaborators (for their own clients).

### 3.2 Collaborators table
- **What it does:** one row per person who follows clients, with the number of clients, how many are late on VAT and on bookkeeping (with a thin bar), whether their mailbox is connected (status only, never the address) and "See clients". A last row counts unassigned clients.
- **Problem it solves:** workload and delays per person are visible without asking anyone.
- **Who benefits:** owners and admins.

### 3.3 Most-late clients
- **What it does:** the ten clients furthest behind, each with its lead and how many months late, plus "See all in the list".
- **Problem it solves:** the owner knows where to intervene first.
- **Who benefits:** owners.

### 3.4 Collaborator profile and clients by accounting type
- **What it does:** clicking a collaborator opens their profile: role, status, number of clients and a table of their clients per accounting type, each number linking to the filtered list. The admin dashboard also has a firm-wide matrix: one row per person, one column per accounting type, with firm totals.
- **Problem it solves:** the owner can balance the mix of simple and complex clients across the team.
- **Who benefits:** owners and admins.

### 3.5 Task overview
- **What it does:** "Ready for review" tasks, "Tasks per person" (open, due within three days, overdue), "My open tasks" (with how many are late or due today) and "Tasks you assigned".
- **Problem it solves:** the review queue and the team's workload are always in view.
- **Who benefits:** owners, admins and anyone who assigns work.

### 3.6 "Today's tasks"
- **What it does:** a personal table, for everyone, of open tasks received or assigned to others that are overdue or due today: overdue first (oldest first), then today's by time, most urgent first. When nothing is due it says so.
- **Problem it solves:** each person starts the day knowing exactly what must be done today.
- **Who benefits:** everyone.

### 3.7 My clients, most urgent first, with a two-click update
- **What it does:** each person's clients sorted by urgency (late first, then dates to set, then up to date). "Update" offers the last three month-ends: one click saves, two clicks in total, with the same history as the client record. Rows stay in place while updating.
- **Problem it solves:** updating a status, the most frequent action in the firm, takes two clicks.
- **Who benefits:** collaborators.

### 3.8 Header status bar
- **What it does:** at the top of every page: "Conversations updated at 10:40 · Next update at 10:50", an "Update now" button, the envelope of registered emails and the notification bell; it also flags any mailbox that needs reconnecting.
- **Problem it solves:** everyone knows how fresh the communications history is.
- **Who benefits:** everyone.

---

## 4. Tasks

For one-off work ("prepare the lease contract for client X by Friday"); recurring work is covered by the
status indicators of module 2.

### 4.1 Create a task
- **What it does:** title, description, client (optional, searchable among all the firm's clients; clients the person does not follow show only their name), assignee (filled in automatically with the client's lead, still editable), due date with optional time or "No deadline", priority (normal, high, urgent). Also available from a client record ("New task for this client").
- **Problem it solves:** tasks no longer travel by voice or chat messages and get lost.
- **Who benefits:** owners and anyone who delegates work.

### 4.2 Attach documents when creating a task
- **What it does:** "Documents to attach" in the new-task form: up to 20 files, checked immediately, uploaded right after the task is created with a status for each file.
- **Problem it solves:** the person receiving the task gets everything needed in one place.
- **Who benefits:** whoever assigns and receives tasks.

### 4.3 Review workflow
- **What it does:** Assigned → In progress → **Ready for review** → Completed. The reviewer (an admin or the task's creator) can close the task or **send it back** with an explanation, which stays at the top of the task until it is ready again. Tasks can be cancelled (with a mandatory reason), reopened and edited. When the reviewer is also the assignee, "Mark as completed" closes it directly.
- **Problem it solves:** nothing is considered done until someone has checked it, and feedback is never lost.
- **Who benefits:** owners and collaborators.

### 4.4 Private tasks
- **What it does:** a task assigned to yourself can be marked "Private": nobody else sees it, not even admins, and it produces no notifications or log entries. Removing "Private" makes it a normal task again.
- **Problem it solves:** personal to-dos live next to work tasks without being exposed.
- **Who benefits:** everyone.

### 4.5 Task documents
- **What it does:** a "Documents" section on every task, always visible even after closing. Several files at once (up to 20 per batch, 25 MB each), each with its own progress, "Cancel" and "Retry". Images, PDFs, text and CSV open in a preview; everything can be downloaded. Documents stay with the task forever; to add more after closing, the task is reopened.
- **Problem it solves:** the files of a job are attached to the job, not scattered in inboxes.
- **Who benefits:** everyone working on the task.

### 4.6 Comments and timeline
- **What it does:** comments between whoever works on and reviews the task, in one chronological list with creation, status changes, send-back explanations, cancellation reasons, changes of deadline or assignee, and uploads.
- **Problem it solves:** the whole story of a task is in one place.
- **Who benefits:** everyone working on the task.

### 4.7 Firm task list
- **What it does:** filters by person, client (including "No client"), status, deadline (overdue, today, this week, no deadline) and priority; search by title, client, owner or person, "Assigned by" and an assignment date range. Two views: a list and a "by deadline" board (Overdue, Today, This week, Later, No deadline, Closed). Filters stay in the page address, so a view can be bookmarked.
- **Problem it solves:** the owner finds any task in seconds.
- **Who benefits:** owners, admins and collaborators with wider visibility.

### 4.8 My tasks, with personal folders
- **What it does:** the tasks received, with "open and closed / open only / closed only", the same search, a folder view (personal folders such as "Contracts" or "Tax returns 2026", created, renamed and deleted by each person) and a chronological view ("Assigned today", "Assigned yesterday", "Assigned on 22 September 2026").
- **Problem it solves:** each person organises their own work their way.
- **Who benefits:** everyone.

### 4.9 Notification bell
- **What it does:** a bell with a red badge for unread notifications: new task, task completed (ready for review), task checked and closed, task sent back with the explanation. Nobody is notified of their own actions. It refreshes on its own every 30 seconds while the page is in view, and announces new notifications to screen readers.
- **Problem it solves:** nobody has to chase colleagues to know that work is waiting.
- **Who benefits:** everyone.

### 4.10 Tasks in the client record
- **What it does:** each client record lists its open tasks and, separately, its closed tasks; the client list has an "Open tasks" column.
- **Problem it solves:** before calling a client, you see everything pending for them.
- **Who benefits:** collaborators.

---

## 5. Client documents

### 5.1 Folders per client
- **What it does:** each client has its own folder tree (folders inside folders, up to 20 levels), with "New folder", "Rename" and "Move to…". Only admins delete folders or documents; the confirmation states how many folders and documents will go, and nothing is deleted if the content changed in the meantime.
- **Problem it solves:** every client's paperwork is organised the way the firm already works.
- **Who benefits:** everyone in the firm.

### 5.2 Upload files and whole folders
- **What it does:** "Upload files", "Upload a folder" or drag and drop: the folder structure is recreated exactly, existing folders are reused, files with the same name get "(2)", "(3)", and hidden or system files are skipped. An upload queue shows each file's status and the total ("Uploaded 23 of 140"), with cancel and retry.
- **Problem it solves:** moving a client's archive into the product takes one drag and drop.
- **Who benefits:** collaborators.

### 5.3 Task documents appear automatically
- **What it does:** documents uploaded in a client's tasks also appear in the client's documents and can be filed into folders without leaving their task. People who cannot see a task cannot see its documents either.
- **Problem it solves:** one place for all of a client's documents, with no copies.
- **Who benefits:** everyone.

### 5.4 History view
- **What it does:** a second view lists every document of the client by date, with who uploaded it and in which task; clicking it opens the task on that document.
- **Problem it solves:** "What did we receive last month?" has an instant answer.
- **Who benefits:** collaborators.

### 5.5 Safe preview and download
- **What it does:** the common professional formats are accepted: PDF, Word, Excel, PowerPoint and their open equivalents, text, CSV, Markdown, images, archives, digitally signed files, Outlook messages, audio and video. Formats that a browser could execute (e-invoice XML, SVG, macro-enabled Office files, CAD drawings and similar) are download-only; programs and web pages are refused. Files open only through short-lived links created after a permission check.
- **Problem it solves:** the firm can store anything it receives, without exposing itself to malicious files.
- **Who benefits:** everyone.

---

## 6. Communications history

### 6.1 One timeline per client
- **What it does:** every contact with the client, newest first: email, phone, meeting, WhatsApp or other. Each entry always says where it comes from ("Written by …", "Automatic summary from …'s mailbox", "AI summary of a pasted conversation, checked by …", "AI summary of a recorded conversation, checked by …").
- **Problem it solves:** preparing a client meeting no longer means searching through many personal inboxes.
- **Who benefits:** everyone who talks to clients.
- **Measured effect:** client-meeting preparation from 10–20 minutes to under a minute in the first firm (pilot observation, see the README).

### 6.2 Manual entries
- **What it does:** date (today by default), channel, description and who talked with the client, then "Add to history".
- **Problem it solves:** phone calls and meetings are recorded too, not only emails.
- **Who benefits:** collaborators.

### 6.3 Fixed summary structure
- **What it does:** every summary in the platform has the same sections in the same order. Emails: From, To, Cc, Subject, Documents (attached, requested or mentioned, and by whom), Topics, Summary. Other conversations: Conversation, Participants (client, firm, external, unclear), Documents, Topics, What was said (one line per participant), Summary.
- **Problem it solves:** summaries are scannable and comparable; nobody has to learn a new format.
- **Who benefits:** everyone.

### 6.4 Per-person tabs and channel filter
- **What it does:** "All" plus one tab per firm member who talked with the client, with counts, and a channel filter. An email that sat in two mailboxes is one entry shown under both people.
- **Problem it solves:** the owner sees separately what each colleague discussed with the client.
- **Who benefits:** owners and collaborators.

### 6.5 Admin-only privacy switches
- **What it does:** in a section only admins see, per client: "Admin communications visible to collaborators" (yes/no) and, for clients followed by several people, "Communications shared between the client's collaborators" (by default each collaborator sees only the conversations they took part in).
- **Problem it solves:** sensitive owner–client conversations stay private when needed.
- **Who benefits:** owners.

### 6.6 Search and "Go to day"
- **What it does:** "Search the communications" finds entries containing all the words typed (text, subject, addresses, attachment names) and highlights them; "Go to day" opens the history on a given date, with the following days just above. Search, day, person and channel combine and stay in the page address.
- **Problem it solves:** finding "that email about the lease in May" takes seconds.
- **Who benefits:** everyone.

### 6.7 Collapsible section and scrolling history box
- **What it does:** the Communications section opens and closes; the choice is remembered per person on every device. The history sits in a box about two thirds of the screen high that scrolls on its own, keyboard-accessible; printing expands it.
- **Problem it solves:** long histories do not swallow the rest of the client record.
- **Who benefits:** everyone.

### 6.8 Linked email addresses
- **What it does:** a section listing the client's addresses, marking certified addresses, showing how many emails were summarised from each and whether an address is linked to other clients. Adding or removing an address takes effect from the next mailbox check and is logged.
- **Problem it solves:** the email reader knows exactly which senders are clients; a warning appears when a client has no address.
- **Who benefits:** collaborators.

### 6.9 Phone numbers with address-book names
- **What it does:** each client phone number shows how colleagues saved it in their phone, for example "In Emma's address book: Daniel (Harbor Coffee)" (from connected WhatsApp Business numbers).
- **Problem it solves:** the team recognises who is behind a number.
- **Who benefits:** collaborators.

### 6.10 Removing entries
- **What it does:** admins can delete entries from the history, after a confirmation; an automatic email summary that has been deleted is never re-imported.
- **Problem it solves:** the history stays clean and under the firm's control.
- **Who benefits:** admins.

---

## 7. AI features

AI is at the centre of the product, but it never acts on its own: it proposes, a person checks and
confirms.

### 7.1 AI import of the client list
- **What it does:** the admin uploads the firm's client file (.xlsx, .xls, .csv, .ods) in whatever layout it has. The AI recognises, for each client, company name, owners ("Tom and Ben Carter" becomes two people), all email addresses, VAT and bookkeeping dates, VAT settlement frequency, employees, revenue, handling difficulty, accounting type, the collaborator in charge, VAT number, tax code and every phone number. Unrecognised data stays empty: the AI never invents data.
- **Problem it solves:** a firm migrates years of spreadsheets in one sitting instead of typing hundreds of records.
- **Who benefits:** owners and admins.
- **Measured effect:** designed to import a list of about 400 clients in one pass (up to 1,200 rows per analysis).

### 7.2 Explain the file to the AI, and read only some rows
- **What it does:** an optional "Explain the file to the AI" box (what columns mean, abbreviations, date formats, rows to skip) with a guide that lists the columns already recognised and one-click examples built from the real sheet and column names. Files with several sheets can be read sheet by sheet or all together (the same client in two sheets becomes one row). "Read only rows … to …" limits the analysis, and is filled in automatically when the explanation mentions a row range.
- **Problem it solves:** unusual spreadsheets are understood correctly, and re-importing only the new rows is cheap.
- **Who benefits:** admins.

### 7.3 Collaborators found in the file
- **What it does:** above the preview, the import lists how many different collaborators the file mentions, merging spelling variants ("SMITH JOHN" = "John Smith"), and labels each one "Already in the firm", "Same person as…" (to confirm), "To choose" (ambiguous: never decided automatically) or "New person". New people are created at import time, already lead of their clients.
- **Problem it solves:** clients land directly with the right colleague.
- **Who benefits:** admins.

### 7.4 Duplicate detection
- **What it does:** each row is compared with the firm's clients (including the bin) and with earlier rows. Exact matches are not imported unless the admin ticks them on purpose; similar names (legal-form variants, word order, typos, same VAT number, a client in the bin) become questions ("Possible duplicate of …: import this client?") that must be answered before importing. A summary counts new clients, existing ones, duplicates and open questions; the system also refuses double imports if two imports run at once.
- **Problem it solves:** importing twice, or importing a slightly different spelling, does not pollute the client base.
- **Who benefits:** admins.

### 7.5 Complete existing clients from the file
- **What it does:** optional feature. For rows that match an existing client, only data that is empty in the client and present in the file is added (for example revenue, employees, emails, phone numbers); a value already written is never changed, and differences are only shown. The button says exactly what will happen ("Import 3 clients, complete 2 existing ones").
- **Problem it solves:** a richer spreadsheet improves the client base without risking overwriting good data.
- **Who benefits:** admins.

### 7.6 Resilient analysis and editable preview
- **What it does:** a progress bar with percentage and "N of M rows analysed", a stop button, and "Retry the rows not analysed" if some fail, explaining why in plain words. The preview is editable row by row (date pickers, numeric fields), flags missing names, invalid emails and fields to complete, allows bulk assignment, and keeps the main buttons visible while scrolling. A no-AI mode recognises columns from their headers.
- **Problem it solves:** a hiccup never wastes the work already done, and a human approves every imported row.
- **Who benefits:** admins.

### 7.7 Automatic email summaries (Gmail, read-only)
- **What it does:** each person may connect their own Gmail mailbox with read-only permission. The product looks only at who wrote to whom; an email is opened only if a client's exact address appears as sender or recipient, in the inbox or in sent mail. The AI then writes a detailed summary (requests, documents sent or missing, amounts, deadlines, appointments, decisions) in the client's history. Attachments are listed by name but never opened. Every other email is ignored: its text is never opened and nothing about it is stored, only counted.
- **Problem it solves:** client emails scattered across many personal inboxes become one shared, readable history, automatically.
- **Who benefits:** the whole firm.

### 7.8 Conversation-aware summaries, without duplicates
- **What it does:** when an email continues a conversation, the AI receives the previous summaries of that conversation, so each summary says where things stand. An email present in several mailboxes (for example sent to a collaborator with the owner in copy) produces one entry.
- **Problem it solves:** the history reads like a story, not a pile of fragments.
- **Who benefits:** everyone.

### 7.9 Protection against spoofed senders
- **What it does:** a received email whose sender fails the email provider's authenticity checks is not treated as a client email and is ignored.
- **Problem it solves:** forged emails (for example fake requests to change bank details) never enter a client's history as if they were genuine.
- **Who benefits:** owners and their clients.

### 7.10 Freshness status and "Update now"
- **What it does:** mailboxes are checked every 10 minutes during office hours, Monday to Saturday; emails arriving at night or on Sunday are read at the first check. "Update now" runs the check immediately for all the firm's connected mailboxes (at most once every two minutes).
- **Problem it solves:** before a meeting, anyone can make sure the history includes the last email.
- **Who benefits:** everyone.

### 7.11 Paste a conversation
- **What it does:** paste any conversation (an email thread, a WhatsApp or Telegram chat, SMS, a call transcript, meeting notes), up to 150,000 characters. The AI proposes the date (of the latest message), the channel, the firm members it recognises among the participants and a summary with the fixed sections. The person reviews, edits and saves; nothing is saved without confirmation and the pasted text is not kept.
- **Problem it solves:** conversations from any channel end up in the client's history in a minute.
- **Who benefits:** collaborators.

### 7.12 Record a conversation (live transcription)
- **What it does:** from a client record (or the "Transcribe conversations" menu button) a person starts a recording: in person, a call on speakers or a call with headphones (microphone plus the call's browser tab). A mandatory checkbox confirms that the participants were told. The browser transcribes live, on the computer when the browser supports it; the audio is never saved, only text. A new turn starts after a two-second pause or when the speaker changes. Pause, resume and stop; automatic saving; recordings up to 6 hours.
- **Problem it solves:** nobody has to take notes during a client meeting, and nothing said is lost.
- **Who benefits:** consultants who meet clients.

### 7.13 Automatic speaker recognition
- **What it does:** the page recognises different voices by itself, on the computer, with no paid service: each new voice becomes "Voice 1", "Voice 2"… and the current speaker lights up. Pressing a name (or its number key) while a voice speaks names it for all its sentences; voices can be renamed, marked "It's me" or merged. Voice characteristics stay in the page's memory and are never stored or sent anywhere.
- **Problem it solves:** a readable transcript with who said what, without manual tagging.
- **Who benefits:** consultants.
- **Measured effect (test):** on 12 test conversations with 2 to 4 people, 96% of sentences were assigned to the right voice and the number of voices was right in every conversation.

### 7.14 Find the answer
- **What it does:** during the meeting, "Find the answer" on a turn (or Ctrl/⌘+Enter) lets the AI propose the question being discussed; the person edits it and sends. The answer arrives while the transcript continues: first from the client's own documents (with the file, the page and the quoted passage), otherwise from the web. A label states the source ("From the client's documents", "From the web: not in the client's documents", "Neither: to be checked"). For the web, only a general topic cleaned of names, amounts and identifiers leaves the firm. A documents panel lets the person upload files during the meeting or exclude some.
- **Problem it solves:** the consultant answers a client's question on the spot, with evidence, instead of "I'll get back to you".
- **Who benefits:** consultants and their clients.

### 7.15 Meeting summary, review and publish
- **What it does:** at "Stop" the AI writes the summary with the fixed conversation sections. The person can edit it, add personal notes, regenerate it, resume recording or download the transcript, then "Publish to history". Only the person who recorded sees an unpublished recording; unpublished recordings are deleted after 30 days without changes.
- **Problem it solves:** a structured meeting record in the client's history in minutes, checked by a human.
- **Who benefits:** the whole firm.

### 7.16 AI assistant for each client
- **What it does:** a chat in each client record (or from the "AI assistant" menu button) that answers questions and finds documents using only that client's documents, citing the file and passage with "Open the document". General questions (rules, deadlines, rates, procedures) not covered by the documents are searched on the web, with only a cleaned general topic. Conversations are saved for the person who asked and visible only to them, with "New conversation" and "Delete".
- **Problem it solves:** "Where is the contract with the new supplier?" or "What did the last VAT settlement say?" no longer means opening ten files.
- **Who benefits:** collaborators and owners.

### 7.17 WhatsApp Business daily summaries
- **What it does:** each person can connect the WhatsApp Business number on their phone; the app keeps working as before. Only chats with numbers that belong to clients are kept (everything else is discarded on arrival), and every day at 19:00 the AI writes one summary box per client and per colleague with that day's chat. The product never sends WhatsApp messages. Message text is deleted after the daily summary. *Built and tested; switched on once the WhatsApp platform approves the integration.*
- **Problem it solves:** a large share of client contact happens on WhatsApp and was invisible to the rest of the firm.
- **Who benefits:** the whole firm.

### 7.18 WhatsApp connection page and safeguards
- **What it does:** a "Your WhatsApp" page explains what is and is not read, requires reading the staff privacy notice, connects the number and shows its status (connected, suspended after a phone change, needs reconnecting). The person receives an email after 10 days without activity from the phone (before the number would be disconnected) and immediately if it is disconnected. Admins see only who connected a number, with its last digits.
- **Problem it solves:** the connection stays healthy without technical knowledge, and staff privacy is respected.
- **Who benefits:** collaborators and admins.

---

## 8. Email workspace

### 8.1 Connect your mailbox, read-only
- **What it does:** at first sign-in, a screen explains in two lists what the AI *can only* do (see who wrote to whom, read client emails, write a summary) and what it *will never* do (send, reply, forward, draft, modify, label, mark as read, delete), with "Connect read-only" or "Later". Only emails from the moment of connection onward are read. "Disconnect" revokes the permission at Google at once; deactivating or blocking a person disconnects their mailbox automatically. If Google stops accepting the permission, the mailbox shows "needs reconnecting" and the person gets an email. Admins see only connected / needs reconnecting / not connected, never the address.
- **Problem it solves:** colleagues can trust the integration, and the owner never reads their inboxes.
- **Who benefits:** every person who connects a mailbox.

### 8.2 Privacy notice for people connecting a mailbox
- **What it does:** before connecting, each person must tick "I have read the notice". The notice describes exactly what happens, states that the data is never used to monitor or evaluate the person's work, and is available as a printable version with the firm's details and a signature line. Versions are tracked: when the text changes, everyone confirms again while reading continues. Admins fill in the firm's details and see who has confirmed.
- **Problem it solves:** the firm meets its obligations towards employees before any automated reading starts.
- **Who benefits:** owners and staff.

### 8.3 Envelope of registered emails
- **What it does:** an envelope next to the bell, with a red badge for new items: the client emails registered from your own mailbox in the last 30 days, each with client, subject, a preview of the AI summary, when, and the sender. Opening it clears the badge; it refreshes on its own every 30 seconds. Each person sees only their own mailbox, admins included.
- **Problem it solves:** a personal inbox of what the system just filed, without opening each client record.
- **Who benefits:** everyone with a connected mailbox.

### 8.4 Full email on demand
- **What it does:** clicking an email opens it in full (From, To, Cc, subject, attachments, text), read live from Gmail at that moment and never stored, with "Open in Gmail", "Client record" and "Assign task". Opening it does not mark it as read in Gmail.
- **Problem it solves:** the full text is one click away while the product stores only the summary.
- **Who benefits:** everyone with a connected mailbox.

### 8.5 Download attachments
- **What it does:** each attachment of a client email has "Download": the file goes straight to the browser's downloads (up to 25 MB), without being stored anywhere in the product and without being seen by the AI.
- **Problem it solves:** attachments are reachable from the client's context without opening Gmail.
- **Who benefits:** collaborators.

### 8.6 Assign a task from an email
- **What it does:** "Assign task" next to any email opens a new-task form drafted by the AI from the email: client, title, description, priority and a deadline only if the email states one. The assignee is left to the person, with the hint "This client is assigned to: <name>". Everything is editable, documents can be attached, and nothing exists until "Create and assign".
- **Problem it solves:** a client's request becomes a tracked task in seconds instead of staying in someone's inbox.
- **Who benefits:** owners and collaborators.

### 8.7 "View and reply to emails" page
- **What it does:** a page listing the client emails received in your mailbox in the last month (the dates are shown at the top), each as a long, low box with client, subject, time, a one-line preview and the attachment names, plus "Assign task" and "More options".
- **Problem it solves:** a client-only view of the mailbox, without newsletters and internal mail.
- **Who benefits:** everyone with a connected mailbox.

### 8.8 Reply with AI
- **What it does:** under a received email, "What do you want to reply?" and "Generate email": the AI drafts a courteous reply in the email's language, signed with the person's and firm's names, never inventing facts, amounts or dates (anything missing goes in [square brackets] to complete). To, Cc, subject and text are editable, attachments can be added, and "Send" asks for confirmation before sending from the person's own mailbox, in the same Gmail thread. The sent reply is summarised into the client history at the next check.
- **Problem it solves:** answering routine client emails takes a sentence of instructions instead of a blank page.
- **Who benefits:** collaborators.

### 8.9 Write a new email to a client
- **What it does:** "Write a new email to a client": pick the client, "To" is filled with the client's ordinary addresses (certified addresses only if there are no others), describe what to communicate, and the AI drafts the email with the right greeting. Editable, with attachments, sent only after confirmation.
- **Problem it solves:** reminders and requests to clients are written in seconds and still land in the client's history.
- **Who benefits:** collaborators.

### 8.10 Sending permission and safeguards
- **What it does:** sending requires a separate permission that each person grants on purpose ("Allow sending emails"), only if sending is enabled for the firm; "Turn off sending" stops it at once. The product never sends anything by itself: one email at a time, confirmed by the person; no forwarding, no bulk or scheduled sending; at most 30 emails an hour and 200 a day per person. When sending is not available, "Copy the text" and "Open in Gmail" let the person send it from Gmail.
- **Problem it solves:** AI help with writing, without any risk of the AI emailing clients on its own.
- **Who benefits:** the firm and its clients.

### 8.11 Minimal Gmail data
- **What it does:** besides summaries, only two technical identifiers per email are kept (to avoid duplicates and to follow conversations); they are deleted within 30 days and immediately when a mailbox is disconnected or its permission is withdrawn.
- **Problem it solves:** the integration follows the strictest data-retention commitments for mailbox data.
- **Who benefits:** staff and the firm.

---

## 9. Platform owner console

A separate console, invisible to everyone else, to configure and support firms without ever seeing
their clients.

### 9.1 Firms overview
- **What it does:** every registered firm with sign-up date, number of people (active, waiting, without email), status (active, paused, being deleted), AI usage and a one-line email-reading summary (mailboxes connected, needing reconnection, last full check).
- **Problem it solves:** the operator sees the health of the whole platform at a glance.
- **Who benefits:** platform owner.

### 9.2 "What the firm sees"
- **What it does:** for each firm, checkboxes for every client data field, every part of the client pages (import, the eye, list filters, bulk actions, date history) and every feature, each with where it appears and its state ("Visible / Hidden", "On / Off").
- **Problem it solves:** each firm gets a product tailored to how it works, without custom code.
- **Who benefits:** platform owner and firms.

### 9.3 Per-person options and interface preview
- **What it does:** for each person, their options and a preview of their interface (menu items, sections, columns, buttons, filters they see), rebuilt from the settings, with no client data.
- **Problem it solves:** support can answer "why can't I see X?" without accessing anyone's data.
- **Who benefits:** platform owner.

### 9.4 Block and unblock a person
- **What it does:** suspends a single person's access (their mailbox is disconnected automatically) and restores it.
- **Problem it solves:** a quick response to misuse or security incidents.
- **Who benefits:** platform owner and firms.

### 9.5 Pause and resume a firm
- **What it does:** "Pause the firm" stops access for everyone in the firm ("Service paused: contact support"), keeping all data, settings and connections. No automatic process touches a paused firm, and on resume every countdown (bin, deletion, invitations) is moved forward by the length of the pause.
- **Problem it solves:** a firm can be suspended without any loss or side effect.
- **Who benefits:** platform owner and firms.

### 9.6 Delete a firm (after 30 days or immediately)
- **What it does:** the same 30-day deletion the admin can request, or "Delete immediately forever" with a plain-language warning and the firm name to type. A "Deleted firms" trail keeps only name, dates, how and by whom, never client data.
- **Problem it solves:** data-deletion requests are honoured completely and verifiably.
- **Who benefits:** platform owner and firms.

### 9.7 Reserved firm names
- **What it does:** names once used by a firm stay reserved; only the platform owner can release them, one by one or when deleting a firm, and every release is logged.
- **Problem it solves:** no impersonation of a firm, even after it changes name.
- **Who benefits:** firms.

### 9.8 Default accounting types for new firms
- **What it does:** "Use its types for new firms" copies the names of one firm's accounting types (never its clients) as the starting list for firms that sign up afterwards.
- **Problem it solves:** new firms start with a sensible, tested set of categories.
- **Who benefits:** new firms.

### 9.9 Switches reserved to the platform owner
- **What it does:** automatic email reading and email sending are switched on per firm by the platform owner only, once the related requirements are met; in-meeting answers ("Find the answer") are included by default and only the platform owner can switch them off for a firm.
- **Problem it solves:** features that need external approvals or extra checks are rolled out firm by firm, safely.
- **Who benefits:** platform owner and firms.

### 9.10 Support without seeing data
- **What it does:** the console never shows clients, communications, emails, documents or tasks; every change made from it is logged and visible to the firm in its own activity log.
- **Problem it solves:** firms can trust the operator, and support stays accountable.
- **Who benefits:** firms.

---

## 10. Background automations

### 10.1 Mailbox checks during office hours
- **What it does:** every 10 minutes, 8:00 to 21:00, Monday to Saturday (Italian time, daylight-saving aware), the platform checks every connected mailbox, even with all computers switched off.
- **Problem it solves:** the history updates itself without anyone pressing a button.
- **Who benefits:** everyone.

### 10.2 Nightly maintenance
- **What it does:** every night: empties bins after 30 days, erases firms whose 30-day deletion window has ended, removes uploads that were never completed, revokes mailbox permissions waiting in the queue, deletes Gmail technical identifiers older than 29 days, deletes unpublished recordings after 30 days, removes invited people who never joined after 30 days and cleans up abandoned email drafts and their attachments.
- **Problem it solves:** retention promises are kept automatically, and nothing is left half-done.
- **Who benefits:** firms and their staff.

### 10.3 Daily WhatsApp summary and reminders
- **What it does:** at 19:00 every day, the day's client chats are summarised; reminders and disconnection alerts are emailed as described in 7.18.
- **Problem it solves:** WhatsApp conversations reach the history without manual work.
- **Who benefits:** everyone using WhatsApp Business.

### 10.4 Paused firms are left untouched
- **What it does:** every automatic process skips paused firms and resumes from exactly where it stopped.
- **Problem it solves:** pausing a firm never causes data loss or missed emails.
- **Who benefits:** firms.

---

## 11. Public website and legal pages

### 11.1 Home page with presentation video
- **What it does:** a home page that leads with the AI features, with a presentation video in Italian or English (following the page language), subtitles, pause and sound controls, and a still image for visitors who prefer reduced motion.
- **Problem it solves:** a firm understands what the product does in about a minute and a half.
- **Who benefits:** prospective firms.

### 11.2 Legal pages in two languages
- **What it does:** privacy policy and terms of service in Italian and English, plus a public version of the staff privacy notice for mailbox connection, written on what the product actually does.
- **Problem it solves:** transparency for firms, their staff and their clients, and readiness for third-party app reviews.
- **Who benefits:** firms and reviewers.

### 11.3 Status pages
- **What it does:** clear pages for "Service paused", "Account suspended" and "Firm being deleted", with the support contact.
- **Problem it solves:** nobody is left with a cryptic error.
- **Who benefits:** everyone.

---

## 12. Trust, privacy and security

### 12.1 Complete separation between firms
- **What it does:** every firm's data is private to that firm; separation is enforced by the system itself, not just hidden in the screens, and covered by automated tests. The same rules apply to files.
- **Problem it solves:** a professional firm can put its clients' data in a shared platform.
- **Who benefits:** firms.
- **Measured effect:** in a security review, 24,156 cross-firm access attempts across all functions were all blocked.

### 12.2 Read-only by design
- **What it does:** four independent safeguards: the mailbox permission requested is read-only (sending is a separate, optional permission); the product contains no call that changes a mailbox; the AI receives text and returns text, with no access to the mailbox; and nothing is sent unless a person presses "Send" and confirms. Emails stay unread in Gmail.
- **Problem it solves:** connecting a work mailbox carries no risk of changes, deletions or unwanted messages.
- **Who benefits:** staff and owners.

### 12.3 AI that proposes, people decide
- **What it does:** imports pass through a human preview; pasted and recorded conversations are checked before saving; email replies and tasks are drafts. Content of emails, documents and chats is treated as data, never as instructions, and AI output is validated before it is saved.
- **Problem it solves:** a malicious email or document cannot make the AI take actions.
- **Who benefits:** firms and their clients.

### 12.4 Client data is not used to train AI
- **What it does:** the product only uses AI settings under which the provider does not train on the data and does not keep request content; options that would retain data longer are blocked. Web searches receive only a cleaned general topic, never documents, names or amounts.
- **Problem it solves:** confidential client data stays confidential.
- **Who benefits:** firms and their clients.

### 12.5 Private document storage in the EU
- **What it does:** all data and files are stored in the EU; documents have no public address and open only through links valid for a few minutes, created after a permission check; uploaded files are verified before they appear.
- **Problem it solves:** compliance with European data-protection expectations for professional firms.
- **Who benefits:** firms.

### 12.6 Fair-use limits
- **What it does:** AI usage is capped per person (per hour and per day), so one person cannot exhaust the firm's capacity, with a fair share per firm when the platform is busy.
- **Problem it solves:** costs stay under control and the service stays available to everyone.
- **Who benefits:** firms and the platform.

### 12.7 Accessible and responsive
- **What it does:** every control has a text label, states are shown with text and an icon (never colour alone), everything works from the keyboard and with screen readers, and every page works on phones and tablets, in light or dark theme.
- **Problem it solves:** non-technical staff, and staff with disabilities, can use the product anywhere.
- **Who benefits:** everyone.
