# Architecture

A high-level view of how Stash Findr is built. The app's source code is not public; this page describes the design
choices, not the implementation.

## Principles

1. **Offline-first.** The phone holds the whole stash. Every screen reads from a local database, so the app opens
   instantly and works in a basement, a storage unit or on a moving day without signal.
2. **The cloud is a mirror, not the source.** Sync copies changes between your devices and the people you share
   with; it never has to be reachable for the app to work.
3. **Your photos, your storage.** Photos live on the phone by default, or in storage you connect yourself.
4. **AI only on request.** AI is called only when you ask for an AI card or an AI search, and only after you agree to
   it in the app.
5. **One codebase, two platforms.** iPhone and Android ship from the same code.

## Stack

| Layer | Technology |
|---|---|
| App | React Native with Expo, Expo Router, TypeScript |
| Local database | SQLite on the device, with Drizzle ORM |
| State | Zustand (UI state), TanStack Query (server state) |
| Accounts, sync, sharing | Firebase (Auth, Firestore, Cloud Functions) |
| AI | A vision-capable LLM, called through the app's own server functions |
| On-device features | Barcode scanning, speech-to-text, local notifications, home screen widgets |
| Localization | i18next, 7 languages |
| Purchases | Native App Store and Google Play in-app purchases |

## Overview

```mermaid
flowchart TB
    subgraph Device["📱 Phone"]
        UI["Screens<br/>(Expo Router)"]
        Store["UI state"]
        DB[("SQLite<br/>cards · catalogs · list")]
        Photos["Photo storage<br/>phone / folder / SD / iCloud / Drive"]
        Native["Camera · barcode · voice ·<br/>notifications · widgets"]
        UI <--> Store
        UI <--> DB
        UI <--> Photos
        UI <--> Native
    end
    subgraph Server["☁️ Backend"]
        Auth["Accounts"]
        Mirror[("Sync mirror")]
        Fn["Server functions<br/>AI · purchases · sharing"]
    end
    LLM["AI vision model"]
    Stores["App Store /<br/>Google Play"]
    DB <-->|background sync| Mirror
    UI --> Auth
    UI -->|AI card / AI search| Fn
    Fn --> LLM
    UI --> Stores
    Stores -->|receipt check| Fn
```

## Code organization

The app is split by feature, each with the same three layers, in the spirit of Clean Architecture:

```
src/
  app/          thin routes (Expo Router)
  core/         theme, shared components, cross-cutting services
  features/
    cards/      data/ → domain/ → presentation/
    catalogs/
    ai/
    search/
    voice/
    reminders/
    shopping/
    shares/
    widgets/
    backup/
    purchases/
    tokens/
    ...
```

- **data**: local database tables, sync and network calls
- **domain**: types and use cases, free of UI and storage details
- **presentation**: screens, components and hooks

## Data model

```mermaid
erDiagram
    ACCOUNT ||--o{ CATALOG : owns
    CATALOG ||--o{ CATALOG : contains
    CATALOG ||--o{ CARD : holds
    CARD ||--o{ PHOTO : has
    CARD ||--o{ FIELD_VALUE : has
    FIELD ||--o{ FIELD_VALUE : defines
    CARD ||--o| REMINDER : "expiry date"
    CARD ||--o| LIST_ITEM : "runs low"
    CATALOG ||--o{ MEMBER : "shared with"

    CATALOG {
        string title
        string color
        string icon
        string place
    }
    CARD {
        string title
        string description
        string tags
        int quantity
        int minimum
        date expires
    }
    MEMBER {
        string role "editor or viewer"
    }
```

## Sync

```mermaid
sequenceDiagram
    participant P1 as Phone A
    participant DB1 as SQLite (A)
    participant C as Sync mirror
    participant DB2 as SQLite (B)
    participant P2 as Phone B
    P1->>DB1: Edit a card (saved instantly, offline OK)
    DB1-->>C: Push the change when online
    C-->>DB2: Deliver to other devices and catalog members
    DB2->>P2: Screen updates
```

Writes always land in the local database first. A change is pushed when the phone is online and delivered to the
owner's other devices and to members of a shared catalog. Photos of a shared catalog travel through short-lived cloud
storage only to reach its members.

## AI card pipeline

```mermaid
flowchart LR
    Ph["1–4 photos<br/>+ note"] --> Rs["Resize on<br/>the phone"]
    Rs --> Fn["Server function<br/>checks tokens"]
    Ctx["Your catalogs,<br/>tags, fields,<br/>language"] --> Fn
    Fn --> M["Vision model"]
    M --> J["Structured card:<br/>title · description · tags ·<br/>category · catalog · place ·<br/>expiry · fields"]
    J --> Rv["You review<br/>and save"]
```

The model returns structured data rather than free text, so the card can be filled field by field and checked
before it's saved. Spending a token happens on the server, so a balance can't be changed on the phone.

## Quality

- Unit tests for domain logic and data mapping
- End-to-end UI flows run on iOS simulators and Android emulators, including two-device sharing scenarios
- Store screenshots are taken from the real app with a seeded demo stash, in every language
