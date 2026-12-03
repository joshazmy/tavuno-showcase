# Tavuno

An AI phone receptionist for small service businesses. It answers the calls the owner
misses, writes the job down, and books the appointment. A booking is confirmed only after
the calendar API reports success.

**Status:** in development. A private pilot runs at app.tavuno.tech. Live phone and
calendar acceptance with a real business is still open, so this page shows what is built,
not usage numbers. Site: [tavuno.tech](https://tavuno.tech).

The source is private: it holds customer workflows and provider configuration. This repo
is the public overview. I'm happy to walk through the code in an interview.

![Tavuno owner app walkthrough](media/walkthrough.gif)

[Watch the 50-second walkthrough (MP4)](media/walkthrough.mp4). Screens are from the
pilot's fictional test workspace.

## The problem

A pool or lawn company owner is out on a route all day. A missed call usually means the
job goes to the next company the customer calls. Voicemail doesn't book anything.

First market: pool service companies in Central Florida.

## What it does

- **Answers the call.** An ElevenLabs voice agent on a Twilio number takes the caller's
  name, address, and job details.
- **Books only on success.** It doesn't tell the caller "you're booked" until the calendar
  call (Cal.com → Google Calendar) has returned success. If booking fails, it takes a
  callback instead of promising a slot.
- **Uses approved facts only.** The owner keeps a business profile (services, hours, service
  area, prices). The receptionist answers from that profile and nothing else.
- **Owner app.** Daily overview, searchable call activity, a review queue for anything the
  agent wasn't sure about, follow-ups, and scheduled exports. Light, dark, and system themes;
  works on a 390px phone screen.
- **Built-in assistant.** A private Hermes agent helps the owner with drafts and business info.

| | |
|---|---|
| ![Overview](media/overview.png) | ![Workflows](media/workflows.png) |
| **Overview:** today's calls, bookings, and follow-ups | **Workflows:** receptionist and business finder |
| ![Receptionist](media/receptionist.png) | ![Assistant](media/assistant.png) |
| **Receptionist:** greeting, trade questions, activation | **Assistant:** drafts using approved business info |

## Architecture

```mermaid
flowchart LR
    Caller((Caller)) -->|phone call| Twilio
    Twilio -->|signed webhook| EL[ElevenLabs voice agent]
    EL -->|authenticated tool calls| App
    subgraph Cloudflare
        App[Django app on Workers]
        App --> D1[(D1 database)]
        App --> R2[(R2 backups)]
        Cron[Cron Triggers] --> App
        App -->|private service binding| Hermes[Hermes assistant container]
    end
    App -->|book| Cal[Cal.com / Google Calendar]
    Owner((Owner)) -->|login| App
```

| Layer | Choice | Why |
|---|---|---|
| Voice and numbers | ElevenLabs Agents + Twilio | Natural voice, real phone numbers, signed webhooks |
| App | Django on Cloudflare Workers | One codebase for auth, owner UI, and provider hooks |
| Data | Cloudflare D1, one database per environment | Cheap, managed SQLite |
| Backups | Daily D1 exports to private R2, 30-day retention | Restore without depending on the app being up |
| Background jobs | Workers Cron Triggers | Reconciliation and retention on a schedule |
| Assistant | Hermes in a private container, no public route | Keeps the model and tenant data off the public internet |

## Engineering decisions

- **D1 doesn't support Django transactions.** The D1 adapter turns `transaction.atomic()`
  into a no-op. Writes that touch several rows use D1's transactional `batch()` with
  explicit preconditions instead of trusting the ORM.
- **Restore is tested.** A fresh-D1 restore from R2 and a source rollback have both been
  run, not just written down.
- **Secrets stay out of Git.** Provider keys live in a password manager and Cloudflare
  secrets. The repo holds none.
- **Cost cap.** Hosting target is $15–25 a month on the Workers paid plan.

## Built with

Python · Django · Cloudflare Workers, D1, R2 · Twilio · ElevenLabs · Cal.com · Hermes

---

Joshua Azmy · [joshazmy.me](https://joshazmy.me) · joshuaazmy@pm.me
