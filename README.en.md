# Automation portfolio · Erinaldo Silva

*[Versão em português](README.md)*

I build applications that take repetitive work off people's hands: reading data from websites, filling in forms, organizing photos and producing reports.

> This page shows what each project does. The code is private, and company, client and system names are omitted for confidentiality.

| Project | What it solves | Technologies |
| --- | --- | --- |
| Work order manager | Moving many orders between accounts | Python, PySide6, GitHub Actions |
| Field service dashboard with AI | Tracking deadlines and filling in forms | JavaScript, Electron, AI APIs |
| Route planner | Assigning the day's work and entering requests | Python, PySide6, Supabase |
| Photo organizer with OCR | Sorting photos received by message | Node.js, Electron, SQLite |
| Form extension | Repeating identical form entries | JavaScript, Supabase |

## 1. Work order manager

A Windows and macOS app that brings orders from every account together and transfers them in batches.

```mermaid
flowchart LR
    A[Order list] --> B[Validation]
    B -->|approved| C[Transfer]
    B -->|blocked| D[Warning with reason]
    C --> E[History]
```

- Validates each order before sending and blocks closed or canceled ones.
- Has a test mode that simulates without changing anything.
- Installs with a single command; GitHub Actions builds each version.

## 2. Field service dashboard with AI

A dashboard that combines jobs, deadlines and pending items, and helps fill in forms from photos.

```mermaid
flowchart LR
    A[Job photos] --> B[AI analysis]
    B --> C[Suggested answers]
    C --> D[Human review]
    D --> E[Saved form]
```

- Highlights rush jobs, upcoming deadlines and returned work.
- Works with several AI providers and switches when a quota runs out.
- Flags uncertain answers for review and shows the AI cost per job.

## 3. Route planner and automatic job entry

A macOS app that reads the schedule, assigns orders to the right person and enters requests across systems.

- Offers a no-save simulation with a report of what would be done.
- Has per-client licensing with a key, expiry date and digital signature.
- Has more than 220 automated tests.

## 4. Photo organizer with OCR

A macOS app that receives photos by message, reads the order number and files them in the right folder.

```mermaid
flowchart LR
    A[Photos received] --> B[OCR reads the number]
    B -->|read| C[Assignee's folder]
    B -->|unread or incomplete| D[Review]
```

- Checks the number and size of files before confirming.
- Never overwrites an existing file.

## 5. Browser extension for forms

An extension that records a form entry once and replays it when needed, with licensing and an admin dashboard.

## How I work

- **Test before real:** apps that change data have a simulation mode.
- **People in control:** uncertain cases go to review.
- **Protected passwords:** kept in the operating system's own vault, not in the code.
- **AI-assisted development:** I define the problem, the rules and the usage tests, and develop with AI support.

## Education in progress

**Full Stack Python Developer program**, EBAC (Escola Britânica de Artes Criativas e Tecnologia).

I can demonstrate the projects live in an interview, using fictional data.
