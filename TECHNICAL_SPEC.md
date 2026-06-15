# CardPerks — Technical Specification

**Version:** 2.0  
**Author:** Venky (venky@inficare.com)  
**Last Updated:** June 2026  
**Intended Use:** Personal use only — single user, single device  

---

## 1. Overview

CardPerks is a personal credit card offers tracker built entirely in plain HTML, CSS, and JavaScript. It runs in any web browser with no server, no backend, no database, and no API keys. All data is stored in the browser's localStorage. The entire app can be uploaded to GitHub and served via GitHub Pages at zero cost.

---

## 2. Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│              Browser (Chrome / Safari)               │
│                                                      │
│  index.html + cards.html + checkout.html             │
│  savings.html + settings.html                        │
│                                                      │
│  style.css        (all visual styles)                │
│  app.js           (all logic including sync)         │
│                                                      │
│  localStorage ◄──► Sync Layer ◄──► GitHub Gist API  │
│  (offline store)   (app.js)        (api.github.com)  │
└─────────────────────────────────────────────────────┘
```

**Plain English:** The app lives entirely in your browser. localStorage stores data locally so it works offline. When you set your GitHub token, a sync layer in app.js also reads and writes your data to a private file on your GitHub account (called a Gist). Any device that has your token can pull that data down.

### Sync Flow

```
On app load:
  1. Load data from localStorage (instant, offline)
  2. If GitHub token exists → fetch Gist → merge with local data → save merged result

On any data change (add card, add offer, mark used, etc.):
  1. Save to localStorage immediately
  2. If GitHub token exists → push updated data to Gist in background

On new device first launch:
  1. localStorage is empty
  2. User enters GitHub token in Settings
  3. App fetches Gist → all data loaded → saved to localStorage
```

---

## 3. Guiding Principles

- **Plain HTML only.** No React, no Vue, no Angular, no npm, no build tools.
- **No server.** No Node.js, no Python backend, no cloud functions.
- **No login.** Personal use — no accounts or authentication needed.
- **Offers entered manually.** You copy offer details from your bank app and paste them in. No auto-scraping.
- **Offline-first.** localStorage is the primary data store. The app always works without internet.
- **Cross-device sync via GitHub Gist.** One GitHub Personal Access Token (PAT) entered once in Settings enables two-way sync across all your devices.
- **Portable.** The whole app is a folder of files. Can be hosted free on GitHub Pages.

---

## 4. Data Storage Design (localStorage)

Since there is no database, all data is stored in the browser's localStorage as JSON strings.

### 4.1 Cards  
**Key:** `cp_cards`

```json
[
  {
    "id": "card_001",
    "card_name": "HDFC Regalia",
    "bank_name": "HDFC",
    "card_network": "Visa",
    "last_four": "4321",
    "annual_fee": 2500,
    "added_at": "2026-06-15"
  }
]
```

### 4.2 Offers  
**Key:** `cp_offers`

```json
[
  {
    "id": "offer_001",
    "card_id": "card_001",
    "merchant_name": "Zomato",
    "category": "Food",
    "offer_title": "20% off up to ₹150",
    "offer_details": "Valid on orders above ₹299. Use code HDFC20.",
    "min_spend": 299,
    "max_discount": 150,
    "valid_from": "2026-06-01",
    "valid_until": "2026-06-30",
    "is_active": true,
    "added_at": "2026-06-15"
  }
]
```

### 4.3 Redemption Log  
**Key:** `cp_redemptions`

```json
[
  {
    "id": "redeem_001",
    "offer_id": "offer_001",
    "card_id": "card_001",
    "merchant_name": "Zomato",
    "redeemed_at": "2026-06-10",
    "amount_saved": 120
  }
]
```

### 4.4 Watchlist  
**Key:** `cp_watchlist`

```json
[
  {
    "id": "watch_001",
    "merchant_name": "Amazon",
    "added_at": "2026-06-15"
  }
]
```

### 4.5 Settings  
**Key:** `cp_settings`

```json
{
  "theme": "light",
  "currency": "INR",
  "expiry_warning_days": 7
}
```

---

## 5. JavaScript Logic (app.js)

All logic lives in a single `app.js` file. Key functions to implement:

### Storage Helpers
```javascript
// Read data from localStorage
function getData(key) {
  return JSON.parse(localStorage.getItem(key)) || [];
}

// Write data to localStorage AND push to Gist if token exists
function saveData(key, value) {
  localStorage.setItem(key, JSON.stringify(value));
  syncToGist(); // fires in background, non-blocking
}
```

### Core Functions

| Function | What it does |
|---|---|
| `loadOfferTiles()` | Groups offers by merchant, renders tiles on landing page |
| `getBestCard(merchantName)` | Compares offers across cards for a merchant, returns best one |
| `getExpiringOffers(days)` | Returns offers expiring within X days |
| `getNewOffers(days)` | Returns offers added in last X days |
| `markOfferUsed(offerId, amountSaved)` | Logs redemption, marks offer as used |
| `getTotalSavings(period)` | Sums amount_saved from redemption log |
| `filterOffers(category)` | Returns offers matching a category |
| `searchOffers(query)` | Returns offers matching merchant name search |
| `exportData()` | Bundles all localStorage keys into a JSON download |
| `importData(file)` | Reads a JSON backup file and restores localStorage |

### GitHub Gist Sync Functions

| Function | What it does |
|---|---|
| `connectGitHub(token)` | Validates token, finds or creates the CardPerks Gist, saves Gist ID to settings |
| `syncToGist()` | Bundles all localStorage data into one JSON object, PATCHes the Gist via GitHub API |
| `syncFromGist()` | Fetches the Gist, parses JSON, writes each key back to localStorage |
| `mergeData(local, remote)` | Merges local and remote data on conflict — newer `added_at` timestamp wins |

### GitHub API calls used (no extra libraries needed)

```javascript
// Create a new Gist
fetch('https://api.github.com/gists', {
  method: 'POST',
  headers: {
    'Authorization': `token ${githubToken}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    description: 'CardPerks Data',
    public: false,
    files: { 'cardperks-data.json': { content: JSON.stringify(allData) } }
  })
});

// Update existing Gist
fetch(`https://api.github.com/gists/${gistId}`, {
  method: 'PATCH',
  headers: { 'Authorization': `token ${githubToken}` },
  body: JSON.stringify({
    files: { 'cardperks-data.json': { content: JSON.stringify(allData) } }
  })
});

// Read Gist
fetch(`https://api.github.com/gists/${gistId}`, {
  headers: { 'Authorization': `token ${githubToken}` }
});
```

> These are standard browser `fetch()` calls — no npm packages, no libraries required.

---

## 6. Screen-by-Screen Specification

### Screen 1: index.html — Offer Tiles (Landing Page)

**Purpose:** All active offers, grouped by merchant, shown as tiles.

**Layout:**
```
[CardPerks Logo]        [Search Bar]        [+ Add Offer]
─────────────────────────────────────────────────────────
[All] [Food] [Travel] [Shopping] [Entertainment] [Fuel] [Expiring Soon]
─────────────────────────────────────────────────────────
⚠ EXPIRING SOON
┌──────────────┐  ┌──────────────┐
│ Zomato       │  │ BookMyShow   │
│ 2 cards      │  │ 1 card       │
│ Best: 20%off │  │ 15% off      │
│ 3 days left  │  │ 5 days left  │
└──────────────┘  └──────────────┘

ALL OFFERS
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Amazon       │  │ Swiggy       │  │ MakeMyTrip   │
│ 1 card       │  │ 2 cards      │  │ 1 card       │
│ 10% cashback │  │ Best: 25%off │  │ ₹500 off     │
│ 20 days left │  │ 12 days left │  │ 15 days left │
└──────────────┘  └──────────────┘  └──────────────┘
```

**Bottom navigation:** Offers | Cards | Checkout | Savings | Settings

---

### Screen 2: Offer Detail (Modal or inline expand)

**Triggered by:** Clicking any offer tile.

**Layout:**
```
Zomato                              [X Close]
────────────────────────────────────────────
HDFC Regalia          ★ BEST DEAL
20% off up to ₹150
Min. spend: ₹299 | Expires: 30 Jun 2026
Code: HDFC20
[Full terms ▼]              [Mark as Used]

────────────────────────────────────────────
Axis Flipkart
10% cashback up to ₹100
Min. spend: ₹200 | Expires: 25 Jun 2026
[Full terms ▼]              [Mark as Used]
```

---

### Screen 3: cards.html — My Cards

**Purpose:** View, add, and remove your credit cards.

**Layout:**
```
My Cards                            [+ Add Card]
────────────────────────────────────────────────
[HDFC Logo]  HDFC Regalia   ••••4321   Visa  [🗑]
[Axis Logo]  Axis Flipkart  ••••9876   Visa  [🗑]
[SBI Logo]   SBI SimplyCLICK ••••1234  MC   [🗑]
```

**Add Card Flow:**
1. Click "+ Add Card"
2. Modal appears with two options:
   - Option A: Select from known card list (dropdown with 50+ common cards pre-loaded in app.js)
   - Option B: Type manually (Bank name, Card name, Last 4 digits)
3. Optionally enter annual fee
4. Card saved to `cp_cards` in localStorage

---

### Screen 4: checkout.html — Smart Checkout Assistant

**Purpose:** Answer "which card should I use right now?"

**Layout:**
```
Smart Checkout
──────────────────────────────────────
Where are you shopping?
[  Search merchant...              🔍 ]

──────────────────────────────────────
✅ Best card for Zomato:

  HDFC Regalia
  20% off up to ₹150 (Min. ₹299)
  Code: HDFC20  |  Expires: 30 Jun

  vs. Axis Flipkart: 10% up to ₹100
──────────────────────────────────────
```

**Logic:** Calls `getBestCard(merchantName)` which compares `max_discount` across all active offers for that merchant.

---

### Screen 5: savings.html — Savings Dashboard

**Purpose:** Track how much you've saved using offers.

**Layout:**
```
Savings Dashboard
─────────────────────────────────────
This Month:  ₹1,240 saved
This Year:   ₹8,900 saved

[Bar chart: savings per month]

Card ROI
HDFC Regalia   Fee: ₹2,500 | Saved: ₹4,200  ✅ Worth it
Axis Flipkart  Fee: ₹500   | Saved: ₹1,100  ✅ Worth it
SBI SimplyCLICK Fee: ₹499  | Saved: ₹200   ⚠ Not yet

Recent Redemptions
Jun 10  Zomato   HDFC Regalia   ₹120 saved
Jun 08  Amazon   Axis Flipkart  ₹350 saved
```

---

### Screen 6: settings.html — Settings

**Layout:**
```
Settings
─────────────────────────────────────
Theme:          [ Light ● ]  [ Dark  ]
Currency:       [ INR ▼ ]
Expiry Warning: [ 7 ] days before

GitHub Sync
GitHub Token:   [________________________] [Connect]
Status:         ✅ Connected — last synced 2 mins ago
                                           [Sync Now]

Data Management
[📥 Export Backup (JSON)]
[📤 Import Backup]
[🗑 Clear All Data]
```

**Connect to GitHub flow:**
1. User pastes their GitHub Personal Access Token (needs `gist` scope only)
2. App calls `connectGitHub(token)`:
   - Searches existing Gists for one named `CardPerks Data`
   - If found: saves the Gist ID and pulls all data down
   - If not found: creates a new private Gist and pushes current local data up
3. Status shows "Connected" with last sync timestamp

---

## 7. File Structure

```
/cardperks
  index.html          Landing page — offer tiles
  cards.html          My Cards — add/manage cards
  checkout.html       Smart Checkout Assistant
  savings.html        Savings Dashboard + Card ROI
  settings.html       Settings + data backup/restore

  style.css           All shared styles (colors, layout, tiles, modals)
  app.js              All shared logic (localStorage helpers, core functions)
```

All pages link to the same `style.css` and `app.js`. Navigation between pages is standard HTML links — no router needed.

---

## 8. Navigation

Simple bottom nav bar included in every HTML file:

```html
<nav class="bottom-nav">
  <a href="index.html">Offers</a>
  <a href="cards.html">Cards</a>
  <a href="checkout.html">Checkout</a>
  <a href="savings.html">Savings</a>
  <a href="settings.html">Settings</a>
</nav>
```

---

## 9. GitHub Pages Hosting

The app requires no build step. To publish on GitHub Pages:

1. Create a new GitHub repository named `cardperks`
2. Upload all files to the root of the `main` branch
3. Go to **Settings → Pages → Source: Deploy from branch → main / root**
4. App is live at `https://YOUR_USERNAME.github.io/cardperks`

> The app still works offline after the first load since everything is static HTML.

---

## 10. Security Notes

- **No full card numbers stored.** Only last 4 digits for display.
- When sync is off: all data stays on your local device. Nothing is transmitted anywhere.
- When sync is on: data is sent only to `api.github.com` using your own token. The Gist is private (only visible to your GitHub account).
- The GitHub token is stored in localStorage only. It is never logged, displayed in full, or sent to any third party.
- The token only needs the `gist` scope — it cannot access your code repositories or other GitHub data.
- Since this is personal use only, there is no authentication or login required.
- For extra safety, use the Export Backup feature regularly to save a local JSON copy of your data.

---

## 11. Development Phases

### Phase 1 — Core App
- index.html with offer tiles
- cards.html with add/remove cards
- Manual offer entry form
- Basic localStorage read/write

### Phase 2 — Smart Features
- Smart Checkout Assistant (checkout.html)
- Expiry countdown on tiles
- Expiring Soon section
- Category filters + Search

### Phase 3 — Tracking
- Mark as Used functionality
- Savings Dashboard (savings.html)
- Card ROI tracker

### Phase 4 — Polish
- Dark mode
- JSON export / import backup
- Settings page
- Responsive design for mobile

---

*End of Technical Specification*
