<p align="center">
  <img src="assets/icon.png" width="96" height="96" alt="Stash Findr app icon" />
</p>

<h1 align="center">Stash Findr</h1>

<p align="center">
  <b>AI home inventory for iPhone and Android.</b><br />
  Snap a photo, AI writes the card. Months later, ask “where are my green boots?” and see the box, shelf or drawer.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6817072925?pt=117990315&ct=github-readme&mt=8"><img src="assets/badges/store-apple-en.svg" alt="Download on the App Store" height="48" /></a>
  <a href="https://play.google.com/store/apps/details?id=com.stashfindr.app&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme"><img src="assets/badges/store-google-en.svg" alt="Get it on Google Play" height="48" /></a>
</p>

<p align="center">
  <a href="https://stash-findr.app/?utm_source=github&utm_medium=readme">Website</a> ·
  <a href="https://stash-findr.app/blog?utm_source=github&utm_medium=readme">Blog</a> ·
  <a href="README.uk.md">Українською</a>
</p>

<p align="center">
  <img alt="Platforms: iOS, Android" src="https://img.shields.io/badge/platforms-iOS%20%7C%20Android-1f6feb" />
  <img alt="Languages: 7" src="https://img.shields.io/badge/languages-7-2da44e" />
  <img alt="Pro: one-time purchase" src="https://img.shields.io/badge/Pro-one--time%20purchase-8250df" />
</p>

<p align="center">
  <img src="assets/screens/og.jpg" width="720" alt="Stash Findr: where did I put it?" />
</p>

> **About this repository.** This is the public knowledge base of Stash Findr: what the app does, how it works,
> pricing, FAQ, diagrams, store texts and summaries of every guide on the blog, as plain Markdown. It contains no app source
> code. The app itself is on the [App Store](https://apps.apple.com/app/id6817072925?pt=117990315&ct=github-readme&mt=8) and
> [Google Play](https://play.google.com/store/apps/details?id=com.stashfindr.app&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme).

The name is spelled **Stash Findr**: one word “Findr”, no “e”. People often search for it as *Stash Finder* or
*StashFindr*.

## Where did I put it?

Nobody remembers what's in box 14, which drawer has the passports, or what the TV cost three years ago, until
it suddenly matters.

- **Box 14 of 23.** You packed the passports. You don't know where. Now you're opening every box in the hallway.
- **“Mum, where's my…?”** You're the only one who knows where things are, so everyone asks you.
- **“Prove what you had.”** After a flood or a burglary, the insurer wants a list with photos, prices and serial numbers.
- **Expired. Again.** The cough syrup, the sunscreen, the berries at the back of the freezer. Found a month too late.

Stash Findr is a catalog of everything you own that fills itself in. Take a photo, say where it lives, and stop
searching.

## How it works

```mermaid
flowchart LR
    A["📷 Snap it<br/>1–4 photos, a note<br/>or a barcode"] --> B["✨ AI writes the card<br/>title, description, tags,<br/>catalog, place, expiry"]
    B --> C["✅ You check<br/>and save"]
    C --> D[("🗂️ Your stash<br/>catalogs inside catalogs")]
    E["💬 Ask Findr<br/>“where's the tent?”"] --> D
    D --> F["📍 Garage · shelf 2"]
```

1. **Snap it.** 1–4 photos from the camera or your gallery, and a note if you like. Or scan the barcode, and scan it again later to find the thing.
2. **AI writes the card.** Title, description, tags, catalog, place and even the expiry date, read off the photos. You only check.
3. **Ask Findr.** Type it or say it. Findr looks through titles, tags, catalogs, notes and places, and adds synonyms itself.

About ten seconds per thing. **100 things: about 2–3 hours by hand, under 20 minutes with AI.** Prefer to type?
Cards made by hand are always free.

More: [How it works, with diagrams](docs/how-it-works.md).

## What people use it for

| | Use case | What Stash Findr does |
|---|---|---|
| 📦 | [Moving home or office](docs/use-cases.md#moving) | Every box numbered and photographed; ask “where's the kettle?” and Findr names the box |
| 🧾 | [Home inventory for insurance](docs/use-cases.md#insurance) | Photo, price, serial number and warranty on every card; a free PDF with the total value |
| 💊 | [Food, medicine, cosmetics](docs/use-cases.md#expiry) | Expiry reminders 30, 7 and 1 day before; what runs low lands on the shopping list |
| 🗃️ | [Basement, attic, storage unit](docs/use-cases.md#storage) | What's in every closed box. Christmas decorations? Basement, box 7 |
| 👟 | [Wardrobe and seasonal clothes](docs/use-cases.md#wardrobe) | Clothes and shoes by season, room or person; the right vacuum bag in seconds |
| 🔧 | [Garage and tools](docs/use-cases.md#garage) | Each tool and spare part with its shelf; ask “where's the cordless drill?” |
| 👨‍👩‍👧 | [The whole family](docs/use-cases.md#family) | Shared catalogs with a link; who can edit and who can only view |

## Features

- **AI cards from photos**: title, description, tags, category, catalog, place, expiry date
- **AI search in your own words**, typed or spoken, in 7 languages
- **Catalogs inside catalogs**: rooms, shelves, boxes, with a color and an icon each, and 24 catalog skins in Pro
- **Your own fields**: quantity, price, brand, size, warranty, serial number or a field you create
- **Free PDF inventory** with photos, prices, serial numbers and the total value, for your insurer
- **Expiry reminders** a month, a week and a day before
- **Shopping list that fills itself**: set a minimum, and what runs low lands on the list
- **Barcode scanner**: scan to add, scan again to find
- **Stored on your phone**: cards and catalogs live on the device; browsing and ordinary search don't need a connection
- **Photos stored your way**: on the phone, in your folder, on an SD card, in iCloud or Google Drive
- **Shared family catalogs**, sync between devices (Pro)
- **PIN and Face ID / Touch ID lock**, **ZIP export and import**, **home screen widgets**

Every feature on its own page: [docs/features](docs/features/README.md).

## Pricing

No subscription. Pro is a one-time purchase; AI runs on tokens that never expire.

| Free | Pro: **$9.99 once** |
|---|---|
| 20 cards by hand, more with AI | Unlimited cards by hand and catalogs |
| 3 catalogs | +30 bonus AI tokens, 30% more tokens in every pack |
| 5 AI tokens to start | Sync between your devices |
| PDF list for insurance | Shared catalogs with family |
| Reminders, shopping list, barcode, widgets | Photos in your folder, on an SD card or in your cloud |
| With ads | All catalog colors, icons and skins; ZIP import; no ads |

**1 AI token = 1 AI card, or 10 AI searches.** Packs: 15 tokens $0.99 · 50 tokens $2.99 · 175 tokens $9.99.
US App Store prices; other countries and Google Play may differ slightly. Details: [docs/pricing.md](docs/pricing.md).

## Languages

English · Українська · Polski · Deutsch · Français · Español · Italiano: the app, the AI cards and AI search.

## Repository map

| Folder | What's inside |
|---|---|
| [`docs/`](docs) | Features (one page each), how it works, use cases, pricing, FAQ, privacy and data, press kit |
| [`articles/`](articles) | Summaries of the [Stash Findr blog](https://stash-findr.app/blog?utm_source=github&utm_medium=readme) guides, in 7 languages, with links to the full articles |
| [`store-listing/`](store-listing) | The App Store and Google Play texts, in 7 languages |
| [`checklists/`](checklists) | The free home inventory checklist: printable PDF and CSV for Excel / Google Sheets, in 7 languages |
| [`assets/`](assets) | App icon, screenshots, product photos, a short demo video |
| [`llms.txt`](llms.txt) | A short, machine-readable summary of the app for AI assistants |

## Popular guides

- [The best home inventory apps in 2026, compared](articles/en/best-home-inventory-apps-2026.md)
- [How to make a home inventory for insurance](articles/en/home-inventory-for-insurance.md)
- [Free home inventory checklist and template](articles/en/home-inventory-checklist.md)
- [How to keep track of what's in every moving box](articles/en/moving-box-tracker-app.md)
- [Moving boxes: sizes, how many you need, and how to keep track of them](articles/en/moving-boxes.md)
- [How to keep track of expiry dates (without a spreadsheet)](articles/en/expiration-date-tracker-app.md)
- [Sortly vs Stash Findr](articles/en/sortly-vs-stash-findr.md)

All articles: [articles/README.md](articles/README.md).

## FAQ

<details><summary><b>What exactly does the AI do?</b></summary>

AI looks at your 1–4 photos (and your note, if you add one) and fills in the title, description, tags, catalog,
place and fields like brand, size or expiry date within seconds. You check it, fix anything, and save. AI search
works the same way: you ask in your own words, and AI turns it into the right search with synonyms and filters.
</details>

<details><summary><b>Is Pro a subscription?</b></summary>

No. Pro is a one-time purchase tied to your Apple ID or Google Play account. Only AI tokens are sold separately, in packs.
</details>

<details><summary><b>Does it work without internet?</b></summary>

Yes, for everything on your phone: browsing and ordinary search work offline. AI cards, AI search, sync and
sharing need a connection.
</details>

<details><summary><b>Where are my photos kept?</b></summary>

Where you choose: on the phone, or with Pro in a folder you pick, on an SD card, in iCloud or in your Google Drive.
You can export everything to a ZIP at any time.
</details>

More answers: [docs/faq.md](docs/faq.md).

## Links

- Website: [stash-findr.app](https://stash-findr.app?utm_source=github&utm_medium=readme)
- App Store: [apps.apple.com/app/id6817072925](https://apps.apple.com/app/id6817072925?pt=117990315&ct=github-readme&mt=8)
- Google Play: [play.google.com/store/apps/details?id=com.stashfindr.app](https://play.google.com/store/apps/details?id=com.stashfindr.app&referrer=utm_source%3Dgithub%26utm_medium%3Dreadme)
- Support: [stash-findr.app/support](https://stash-findr.app/support?utm_source=github&utm_medium=readme)
- Privacy policy: [stash-findr.app/privacy](https://stash-findr.app/privacy?utm_source=github&utm_medium=readme) · Terms of use: [stash-findr.app/terms](https://stash-findr.app/terms?utm_source=github&utm_medium=readme)

## License

The texts, diagrams and checklists in this repository are licensed under
[CC BY 4.0](LICENSE): share and adapt them with a link back to [stash-findr.app](https://stash-findr.app?utm_source=github&utm_medium=readme).
“Stash Findr”, the app icon and the screenshots are the app's trademarks and product images: use them to refer to
the app, not as your own brand.
