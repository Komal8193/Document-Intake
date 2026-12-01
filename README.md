# Client intake portal for a CPA firm

I'm a Staff Accountant on a tax team. As a personal project, I designed and built a secure client intake system for small tax firms, using AI coding tools to write the code. It has not been used with real clients. This repository is a showcase: a short description, a demo, my key decisions and a few example files. I'm keeping the full source code private while the project is in development.

## The problem

Every tax season we spent too much time chasing clients for documents and answers. I wanted one place where a client answers the questions, uploads their documents and can see what is still missing, with staff seeing the same picture.


## How it works

```mermaid
flowchart TD
    A["Staff add the client"] --> B["Client signs in with a 6-digit code sent by email"]
    B --> C["Client answers the tax questionnaire<br/>online, or on a paper form scanned back in"]
    C --> D["The answers build the client's own document checklist"]
    D --> E["Client uploads documents"]
    D --> K["Client explains any missing document<br/>doesn't apply, can't get it, or will send later"]
    E --> F["AI reads each document and suggests<br/>what it is and whose it is"]
    F --> G{"Fixed rules check<br/>the AI's suggestion"}
    G -- "Clear" --> H["Marked Received"]
    G -- "Unclear" --> I["Staff check it by hand"]
    G -- "Blank or can't be opened" --> J["Client is asked for a new copy"]
    I --> H
    J --> E
    H --> L{"Everything received<br/>or explained?"}
    K --> L
    L -- "Yes" --> M["Staff see: Ready to prepare"]
    L -- "No" --> N["Staff see what is still waiting"]
```
## What it does

**Client portal**
- Sign in with a 6-digit code sent by email
- Fill in a tax questionnaire online, or on a printed form that is scanned back in
- Upload documents and see "Still needed" and "Received"
- Say why a document is missing (doesn't apply this year, can't get it, will send later)

**Staff dashboard**
- Sign in with a password and an authenticator app
- See each client's answers, documents received against documents needed, and an activity history
- A "Ready to prepare" box that shows when a return has everything

**AI document reading**
- AI reads uploaded tax forms (W-2, 1099s) and suggests what each one is and whose it is
- Fixed rules check every suggestion. Anything unclear goes to staff.

## My role

I'm not a programmer. I worked as the product owner:
- Designed the screens and how clients and staff use them
- Wrote the questionnaire (about 230 questions), the document checklists and the rules behind them
- Set the security and privacy rules
- Set about 690 acceptance checks (drafted with AI, reviewed by me) and tested every step myself on a practice site with made-up data
- Set up the hosting and database accounts
- Made and logged every decision

The code was written with the help of AI coding tools (Claude and ChatGPT). I explained each step, reviewed the result and tried it myself before accepting it. The project has about 2,900 automated tests.

## Built with

Python (FastAPI) server and background worker, two React (TypeScript) websites, Supabase (database, sign-in, file storage), Render hosting, Postmark email, and AI models for reading documents.

## Demo

All data shown is made up.

![Client questionnaire](media/1-questionnaire.png)
![Client document list](media/2-documents.png)
![Staff client list](media/3-client-list.png)
![Staff documents tab](media/4-staff-documents.png)
![Ready to prepare](media/5-ready.png)

## Key decisions

See [docs/decisions.md](docs/decisions.md).

## Example files

The `examples` folder has a few small pieces of the project. They are excerpts, so not every file runs on its own.

| File | What it shows |
|---|---|
| `questionnaire_sample.py` | How questions and document rules are written as plain data that a CPA can review |
| `ready.py` and `test_ready.py` | The rules behind the "Ready to prepare" box, with their tests |
| `pdf_lock.py` | Refusing password-locked PDFs at upload, a problem I found while testing |

## Status

Eight of 12 build steps are done and working on a practice site with made-up data. It has not been used with real clients.
