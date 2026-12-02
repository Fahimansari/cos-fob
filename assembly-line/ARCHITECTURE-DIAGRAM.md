# Assembly Line — Architecture & How Repos Connect

## The Big Picture

Assembly Line automates repeatable business procedures (invoice processing, bank reconciliation, email capture, etc.) using a **manufacturing assembly line metaphor**.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        THE ASSEMBLY LINE METAPHOR                   │
│                                                                     │
│   Raw Material        Station 1       Station 2       Finished      │
│   (documents,    ──►  (classify)  ──► (extract)  ──►  Product       │
│    emails, URLs)       ▼ fails         ▼ fails       (Zoho entry,   │
│                       [failed bin]    [failed bin]    report, file)  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## How the Repos Map Together

```
                    ┌──────────────────────────────────┐
                    │   assemblyline.sh                │
                    │   (Marketing Site + Docs)        │
                    │   Port 4020                      │
                    │   "The front door"               │
                    └──────────────┬───────────────────┘
                                   │ links to
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│              orchestrator.assemblyline.sh                           │
│              (The Central Brain — Next.js + PostgreSQL)             │
│              Port 4022                                              │
│                                                                     │
│   ┌─────────────┐  ┌──────────────┐  ┌────────────────┐           │
│   │   Lines      │  │  Stations    │  │  Work Records  │           │
│   │ (pipelines)  │  │  (steps in   │  │  (execution    │           │
│   │              │  │   a line)    │  │   history)     │           │
│   └─────────────┘  └──────────────┘  └────────────────┘           │
│                                                                     │
│   Responsibilities:                                                 │
│   • Holds all definitions (what lines/stations exist)              │
│   • Schedules runs (cron, manual trigger, push-chain)              │
│   • Dispatches tasks to factories (via polling)                    │
│   • Stores immutable work records of every run                     │
│   • NEVER executes step code itself                                │
│                                                                     │
└────────┬──────────────────┬──────────────────┬──────────────────────┘
         │                  │                  │
         │ poll/complete    │ REST API         │ REST API
         │ /api/factory/*   │ /api/v1/*        │ /api/v1/*
         │                  │                  │
         ▼                  ▼                  ▼
┌─────────────────┐  ┌─────────────┐  ┌──────────────────┐
│                 │  │             │  │                  │
│   lib-factory   │  │   al-orc    │  │   al-control     │
│   (npm library) │  │   (CLI)     │  │   (CLI)          │
│                 │  │             │  │                  │
│ The engine that │  │ "Remote     │  │ "Factory floor   │
│ every factory   │  │  control"   │  │  monitor"        │
│ depends on      │  │             │  │                  │
│                 │  │ • push/pull │  │ • bin counts     │
│ • poll loop     │  │   lines &   │  │ • workpiece      │
│ • step runner   │  │   stations  │  │   tracking       │
│ • bin management│  │ • trigger   │  │ • failure        │
│ • workpiece     │  │   runs      │  │   diagnosis      │
│   lifecycle     │  │ • view work │  │ • pm2 process    │
│                 │  │   records   │  │   control        │
│                 │  │             │  │ • works over SSH │
└────────┬────────┘  └─────────────┘  └────────┬─────────┘
         │                                      │
         │ imported by                          │ same config + probe
         │                                      │
         ▼                                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                    FACTORY REPOS (the workers)                      │
│                    Each is a long-running Node.js process            │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │
│  │factory-      │ │factory-alex  │ │factory-alex  │               │
│  │template      │ │              │ │-mac          │               │
│  │              │ │ Finance:     │ │              │               │
│  │ Example:     │ │ • Statements │ │ Mac-only:    │               │
│  │ word count   │ │ • Email txns │ │ • Voice Memos│               │
│  │              │ │ • Bookkeeping│ │ • YouTube    │               │
│  └──────────────┘ └──────────────┘ │ • Archiving  │               │
│                                     └──────────────┘               │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐               │
│  │factory-      │ │factory-      │ │factory-      │               │
│  │chisel        │ │vrudhijain    │ │actual        │               │
│  │              │ │              │ │              │               │
│  │ Bookkeeping: │ │ Bookkeeping: │ │ Budget sync: │               │
│  │ Chisel Labs  │ │ Vrudhijain   │ │ bank txns →  │               │
│  │ (GST/Zoho)   │ │ (GST/Zoho)   │ │ Actual Budget│               │
│  └──────────────┘ └──────────────┘ └──────────────┘               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │
         │ GUI for
         ▼
┌──────────────────┐
│  control-room    │
│  (Desktop App)   │
│  Tauri/Rust      │
│                  │
│  Visual version  │
│  of al-control   │
│  • Browse lines  │
│  • Watch bins    │
│  • Retry failures│
│  • Integrated    │
│    terminal      │
└──────────────────┘
```

---

## The Workpiece Lifecycle (Inside Every Factory)

This is the core concept. Every piece of work flows through filesystem directories:

```
                    ┌─────────┐
                    │  INPUT  │ ◄── workpieces land here (from intake or conveyor)
                    └────┬────┘
                         │
                         ▼
                    ┌─────────┐
                    │  DOING  │ ◄── step handler picks up and processes
                    └────┬────┘
                         │
                    ┌────┴────┐
                    │         │
               success?   failure?
                    │         │
                    ▼         ▼
              ┌──────────┐ ┌──────────┐
              │  OUTPUT  │ │  FAILED  │
              └────┬─────┘ └──────────┘
                   │         (operator can requeue → back to INPUT)
                   ▼
              ┌──────────┐
              │   DONE   │
              └──────────┘
                (cleared periodically)
```

Each station in a line has these 5 bins as actual folders:
```
temp/stations/
├── EX0/
│   ├── input/
│   ├── doing/
│   ├── output/
│   ├── done/
│   └── failed/
└── EX1/
    ├── input/    ◄── conveyor moves EX0/output → EX1/input
    ├── doing/
    ├── output/
    ├── done/
    └── failed/
```

---

## The Request Flow (What Happens When a Station Runs)

```
 1. Trigger
    (cron / manual / push-chain / bin-watch)
         │
         ▼
 2. Orchestrator freezes step definitions
    into an immutable WorkRecord
         │
         ▼
 3. Steps queued in StepQueue
         │
         ▼
 4. Factory polls GET /api/factory/poll
    (filtered by location, e.g. "alex-linux-pc")
         │
         ▼
 5. Factory claims task, runs step handler
    (the actual code in src/steps/)
         │
         ▼
 6. Step completes → POST /api/factory/complete
    Step fails    → POST /api/factory/failed
         │
         ▼
 7. Orchestrator queues next step (if any)
    or marks WorkRecord as completed/failed
         │
         ▼
 8. Watchers notified via email (if configured)
```

---

## The Three Planes

The tooling splits into three concerns:

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  RECORD PLANE (what should happen)                      │
│  ┌─────────────────────────────────────────────┐       │
│  │  al-orc CLI + orchestrator.assemblyline.sh  │       │
│  │  Lines, stations, work records, tags         │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
│  BUILD PLANE (how it runs)                              │
│  ┌─────────────────────────────────────────────┐       │
│  │  lib-factory + npx factory                   │       │
│  │  Step definitions, local testing, schemas    │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
│  FLOOR PLANE (what is happening now)                    │
│  ┌─────────────────────────────────────────────┐       │
│  │  al-control CLI + control-room desktop app   │       │
│  │  Bin counts, workpieces, pm2, failures       │       │
│  └─────────────────────────────────────────────┘       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Repo Categories at a Glance

```
PLATFORM CORE                    TOOLING                    CONTENT
─────────────                    ───────                    ───────
orchestrator.assemblyline.sh     al-orc (CLI)               assemblyline.sh (website)
lib-factory (library)            al-control (CLI)           skills (Claude Code plugin)
                                 control-room (desktop)

CUSTOMER FACTORIES               ARCHIVED
──────────────────               ────────
factory-template (starter)       al-factory (deprecated CLI)
factory-alex                     lib-factory-archive
factory-alex-mac
factory-chisel
factory-vrudhijain
factory-actual
```

---

## Location Routing (How Factories Get Their Work)

Each factory registers with a `FACTORY_LOCATION`. The Orchestrator only dispatches work to factories whose location matches the line's location:

```
Orchestrator
     │
     ├── Location: "alex-linux-pc"
     │   ├── factory-alex        (finance lines: SV, AV, SI, EM)
     │   ├── factory-chisel      (bookkeeping: BK-DI, BK-LS, BK-OD)
     │   └── factory-vrudhijain  (bookkeeping: BK-DI, BK-EM, BK-LS)
     │
     ├── Location: "alexs-mbp-16"
     │   └── factory-alex-mac    (Mac lines: VM, CAR, M, Y, AR)
     │
     └── Location: "alex-linux-pc-actual"
         └── factory-actual      (budget sync: TA, TU)
```

Only one factory session per (org, location) is allowed at a time.
