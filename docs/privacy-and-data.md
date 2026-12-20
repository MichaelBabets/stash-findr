# Privacy and data

A plain-language summary. The binding text is the [privacy policy](https://stash-findr.app/privacy?utm_source=github&utm_medium=docs) and the
[terms of use](https://stash-findr.app/terms?utm_source=github&utm_medium=docs).

## The short version

- Your cards and catalogs are **stored on your phone**. With a signed-in account they can also sync between your
  devices.
- Your **photos stay where you choose**: on the phone, or with Pro in your own folder, on an SD card, in iCloud or in
  your Google Drive.
- **Nothing is sent to AI unless you use an AI feature** and agree to it in the app. You can withdraw that in the
  app's profile settings.
- **Your data isn't sold.**
- **You can take everything with you** as a ZIP at any time, and delete your account from the app or at
  [stash-findr.app/delete-account](https://stash-findr.app/delete-account?utm_source=github&utm_medium=docs).

## Where each kind of data lives

```mermaid
flowchart TB
    subgraph Phone["📱 Your phone"]
        DB[("Cards, catalogs,<br/>shopping list")]
        P1["Photos (default)"]
    end
    subgraph Yours["☁️ Storage you connect (Pro)"]
        P2["Your folder · SD card ·<br/>iCloud · Google Drive"]
    end
    subgraph Cloud["Stash Findr cloud"]
        Sync[("Account and sync copy<br/>of cards and catalogs")]
        Shared["Photos of shared catalogs<br/>(kept 30 days at most)"]
    end
    AI["AI provider<br/>(only when you use AI)"]
    DB <-->|signed-in account| Sync
    P1 -.->|you choose| P2
    P1 -->|shared catalog| Shared
    DB -->|AI card / AI search,<br/>after you agree| AI
```

## What goes to AI, and when

Only when you make an AI card or run an AI search:

- for an AI card: the item's photos and your note;
- for an AI search: the words of your question;
- in both cases: the names of your catalogs, tags and fields, so the answer fits your stash.

The AI provider does not train its models on this content. Voice input is turned into text by your phone's own
speech service (Apple or Google).

## Offline

Every card and catalog, shared ones included, is kept on the device, so browsing and ordinary search work without a
connection. AI cards, AI search, sync and sharing need the internet.

## Security

Data is encrypted in transit; access to server data is limited to your own account; the app can be locked with a PIN,
Face ID or Touch ID.
