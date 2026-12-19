# How Stash Findr works

Stash Findr turns the things in your home into **cards** kept in **catalogs**, and finds any of them when you ask in
your own words. This page walks through each part with diagrams.

- [The core loop](#the-core-loop)
- [Cards and catalogs](#cards-and-catalogs)
- [Making a card with AI](#making-a-card-with-ai)
- [Finding a thing](#finding-a-thing)
- [Expiry reminders and the shopping list](#expiry-reminders-and-the-shopping-list)
- [Sharing a catalog with family](#sharing-a-catalog-with-family)
- [AI tokens](#ai-tokens)

## The core loop

```mermaid
flowchart LR
    Snap["📷 Snap"] --> Write["✨ AI writes the card"] --> Check["✅ Check & save"] --> Stash[("🗂️ Stash")]
    Ask["💬 Ask Findr"] --> Stash --> Where["📍 Box, shelf or drawer"]
```

Three steps, about ten seconds per thing, no forms to fill in and no tags to remember.

## Cards and catalogs

A **card** is one thing: its photos, title, description, tags, the place it lives and any fields you need.
A **catalog** is a place or a group: a room, a wardrobe, a shelf, a numbered moving box. Catalogs can sit inside
other catalogs, so a home can be modelled the way it actually is.

```mermaid
flowchart TD
    Home["🏠 Home"] --> Garage["🔧 Garage"]
    Home --> Bedroom["🛏️ Bedroom"]
    Home --> Move["📦 Moving"]
    Garage --> Shelf2["Shelf 2"]
    Shelf2 --> Tent["Tent, 4-person"]
    Shelf2 --> Drill["Cordless drill"]
    Bedroom --> Drawer["Top drawer"]
    Drawer --> Passports["Passports"]
    Move --> Box1["Box 1 · Kitchen"]
    Move --> Box3["Box 3 · Living room"]
    Box1 --> Kettle["Electric kettle"]
    Box3 --> Vinyl["Vinyl records"]
```

Every catalog has a color and an icon (and, with Pro, a skin). A card can carry any of these fields:

| Field | Example |
|---|---|
| Title, description, tags | Winter hiking boots · waterproof, size 42 · boots, winter, hiking |
| Catalog and place | Garage · box 3 |
| Quantity and minimum | 2 packs, minimum 1 → shopping list |
| Price and purchase date | $129, March 2025 |
| Brand, model, serial number | for the insurance list |
| Warranty and expiry date | reminders before it runs out |
| Barcode | scan to add, scan to find |
| Your own fields | anything you create |

## Making a card with AI

```mermaid
sequenceDiagram
    actor You
    participant App as Stash Findr
    participant AI as AI vision model
    You->>App: 1–4 photos (+ an optional note)
    App->>AI: photos, note, your catalogs, your language
    AI-->>App: title, description, tags, category,<br/>catalog, place, expiry date, fields
    App->>You: a filled-in card to check
    You->>App: fix anything, save
    Note over App: The card is stored on the phone.<br/>One AI card costs one token.
```

AI reads what's in the photos: what the thing is, its brand and model when they're visible, and dates printed on
packaging, such as an expiry date. It also suggests which of *your* catalogs the card belongs to. Nothing is saved
until you check it.

Without AI the same card takes a minute or two to type. A home has hundreds of things, which is why home inventories
usually get abandoned on day two:

| | By hand | With AI |
|---|---|---|
| Per thing | about 1–2 min | about 10 s |
| 100 things | about 2–3 hours | under 20 minutes |
| Cost | always free | 1 token per card |

## Finding a thing

```mermaid
flowchart TD
    Q["💬 “where are my green boots?”<br/>typed or spoken"] --> Mode{Search type}
    Mode -->|Ordinary search| Local["Search titles, tags, catalogs,<br/>notes and places on the phone<br/>(works offline)"]
    Mode -->|AI search| AI["AI turns the question into a search:<br/>synonyms, filters, language"]
    AI --> Local
    Local --> R["📍 Winter hiking boots<br/>Garage · box 3"]
    Scan["🔎 Barcode scan"] --> R
```

- **Ordinary search** runs on the phone and works offline.
- **AI search** understands questions in your own words (“medicine that expires soon”, “which box is the kettle
  in?”) and adds synonyms itself. 1 token pays for 10 AI searches.
- **Barcode**: scan a thing you added by its barcode to jump straight to its card.

## Expiry reminders and the shopping list

```mermaid
timeline
    title An expiry date on a card
    30 days before : First reminder
    7 days before : Second reminder
    1 day before : Last reminder
    Expiry date : Snooze it, or turn reminders off for this one thing
```

```mermaid
flowchart LR
    Card["☕ Coffee beans<br/>quantity 1 · minimum 2"] -->|runs low| List["🛒 Shopping list"]
    Bread["“bread” typed in"] --> List
    List -->|marked bought| Up["Card's quantity goes up"]
```

Food, medicine, cosmetics, documents and warranties can all carry an expiry date. Set a minimum on things you use
up, and they land on the shopping list by themselves. With Pro the list is shared with your family.

## Sharing a catalog with family

```mermaid
sequenceDiagram
    actor Owner
    actor Family as Family member
    participant App as Stash Findr
    Owner->>App: Share the “Garage” catalog
    App-->>Owner: An invite link
    Owner->>Family: Sends the link
    Family->>App: Opens it, joins as editor or viewer
    Note over Owner,Family: Both see changes as they happen.<br/>Shared catalogs are kept on each phone too,<br/>so they open offline.
```

Sharing is a Pro feature, for everyone in the catalog. The owner chooses who can edit and who can only view.

## AI tokens

```mermaid
pie showData
    title One way to spend 15 tokens ($0.99): 10 AI cards and 50 AI searches
    "Tokens on 10 AI cards" : 10
    "Tokens on 50 AI searches" : 5
```

- New accounts get **5 tokens** to try; **Pro adds 30**.
- Packs: **15 tokens $0.99 · 50 tokens $2.99 · 175 tokens $9.99** (US App Store); with Pro every pack has 30% more.
- Tokens **never expire**. Cards made by hand never cost anything.

See also: [features](features.md) · [pricing](pricing.md) · [architecture](architecture.md).
