# CardPerks — Personal Credit Card Offers Tracker

> Know exactly which card to use, every time you shop.

CardPerks is a personal-use web app built in plain HTML, CSS, and JavaScript. It runs entirely in your browser — no server, no backend, no accounts, no API keys. Open the file and go.

---

## Who This Is For

This is a single-user personal tool built for one person (me). It is not a multi-user platform. No accounts, no login, no cloud sync required.

---

## The Problem

You have multiple credit cards. Each has rotating offers on Zomato, Amazon, BookMyShow, fuel stations, and more. The offers are buried across different bank apps, SMS messages, and emails. You either forget to use them or miss them entirely.

**CardPerks solves this** by letting you store all your cards and their offers in one place — visible at a glance.

---

## How It Works

- Everything runs in **one browser tab** — open `index.html` and you're done
- All data is saved in your **browser's localStorage** first — works offline, no internet needed
- Offers are **entered manually** by you — you copy the offer from your bank app and paste it here
- **Cross-device sync via GitHub Gist** — enter your GitHub Personal Access Token once in Settings, and all your data syncs to a private Gist on your GitHub account. Open the app on any device, enter your token, and everything is there instantly

### Sync Modes

| Mode | How it works |
|---|---|
| **Local only** (no token set) | Data lives in localStorage on that device only |
| **Synced** (token set) | Data saved to localStorage AND pushed to your GitHub Gist. Pull from Gist on any new device. |

> Your GitHub token is stored only in your browser's localStorage. It is never sent anywhere except directly to GitHub's API (api.github.com).

---

## Features

### Core
- Add your credit cards (by name or from a dropdown list of known cards)
- Add offers to each card manually (merchant, offer details, expiry date)
- Landing page shows **offer tiles** — one tile per merchant, showing how many of your cards have an offer
- Click any tile to see the full offer breakdown per card
- **My Cards tab** — view and manage all your added cards

### Smart Offer Tools
- **Smart Checkout Assistant** — type a merchant name, instantly see which of your cards has the best offer
- **Best Card Picker** — when multiple cards have offers for the same merchant, highlights the winner with reasoning
- **Offer Comparison View** — side-by-side when 2+ cards cover the same merchant

### Staying on Top
- **Expiry countdown** on each tile — "Expires in 3 days"
- **Expiring Soon** section on the landing page (offers ending in ≤7 days)
- **New This Week** section for recently added offers

### Savings Tracking
- **Mark as Used** — mark an offer as redeemed
- **Savings Dashboard** — running total of savings logged this month and year
- **Card ROI tracker** — annual fee vs. logged savings per card

### Discovery & Browsing
- **Category filters** — Food, Travel, Shopping, Entertainment, Fuel, Utilities
- **Search** — find offers by merchant name across all your cards
- Minimum spend reminder shown on each tile

### Other
- Dark mode toggle
- Export all data as a JSON file (backup)
- Import data from a JSON backup file

---

## Screens / Tabs

| Tab | Purpose |
|---|---|
| Offers (Home) | Tiles of all active offers across all cards |
| My Cards | Add, view, and remove cards |
| Smart Checkout | Type a merchant → get best card recommendation |
| Savings | Log and view savings history |
| Settings | Theme, data backup/restore |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Markup | Plain HTML5 |
| Styling | Plain CSS3 (no frameworks) |
| Logic | Vanilla JavaScript (no libraries required) |
| Primary Storage | Browser localStorage (offline-first) |
| Sync / Backup | GitHub Gist API (free, uses your GitHub account) |
| Hosting | GitHub Pages (free) |

**No Node.js. No npm. No build step. No external server. No database.**  
The only "API" used is GitHub's own — which you already have an account on.

---

## Getting Started

```
1. Clone or download this repository
2. Open index.html in any web browser
3. That's it — the app works locally without any setup
```

### To enable cross-device sync (one-time setup):
```
1. Go to github.com → Settings → Developer Settings → Personal Access Tokens
2. Create a token with the "gist" scope only
3. Open the app → Settings tab → paste your token → click "Connect to GitHub"
4. The app creates a private Gist on your account and saves all data there
```

### To use on a second device:
```
1. Open the app (via GitHub Pages URL or local file)
2. Go to Settings → paste the same GitHub token → click "Connect to GitHub"
3. App detects your existing Gist and pulls all your data automatically
```

### To host on GitHub Pages:
```
1. Push this repo to GitHub
2. Go to Settings → Pages → Source: main branch / root
3. App is live at https://YOUR_USERNAME.github.io/cardperks
```

---

## File Structure

```
/cardperks
  index.html          Main app (landing page — offer tiles)
  cards.html          My Cards tab
  checkout.html       Smart Checkout Assistant
  savings.html        Savings Dashboard
  settings.html       Settings + data backup
  style.css           All shared styles
  app.js              All shared JavaScript logic
```

---

## Data Storage

Data is stored in two places simultaneously when sync is enabled:

| Location | When used |
|---|---|
| Browser localStorage | Always — primary store, works offline |
| GitHub Gist (private) | When GitHub token is set — syncs across devices |

**localStorage keys:**

| Key | What it stores |
|---|---|
| `cp_cards` | List of your credit cards |
| `cp_offers` | All offers linked to your cards |
| `cp_redemptions` | Log of redeemed offers + savings amounts |
| `cp_watchlist` | Merchants you're watching |
| `cp_settings` | Theme, currency, GitHub token, Gist ID |

**GitHub Gist structure:**  
One private Gist named `cardperks-data.json` is created on your account. It contains all the above data as a single JSON object. The app reads from and writes to this file on every save.

---

## Roadmap

- [x] Offer tile landing page
- [x] Add cards + add offers manually
- [x] Smart Checkout Assistant
- [x] Expiry countdown + Expiring Soon
- [ ] Savings Dashboard
- [ ] Category filters + Search
- [ ] Dark mode
- [ ] JSON export / import (backup)

---

## License

Personal use only. Not intended for public distribution.

---

## Author

Built by Venky — venky@inficare.com
