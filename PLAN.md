# Claude Code Plan: Downtown Boone / King Street Directory
> Inspired by: Potential New Boyfriend, 647 Haywood Rd, Asheville NC
> Mode: Plan Mode (read-only analysis → implementation)

---

## 🎯 Project Overview

Build a styled, single-page web directory for downtown Boone, NC — centered on King Street — listing coffee shops, dispensaries, tattoo parlors, restaurants, and clothing stores. Aesthetic: Appalachian mountain town meets college-town cool. Think weathered wood, deep blues, hand-lettered vibes.

---

## 📁 File Structure to Create

```
boone-directory/
├── index.html          # Single-file app (HTML + CSS + JS)
├── data/
│   └── businesses.json # All business data
└── README.md           # Setup instructions
```

---

## 📋 Phase 1 — Data Layer

**File:** `data/businesses.json`

Populate with verified King Street businesses organized by category:

### ☕ Coffee Shops
| Name | Address |
|------|---------|
| Drip Coffee Bar | 642 W King St |
| Common Good Espresso + Nosh Bar | 685 W King St |
| Rooted on King | 659 W King St |
| Mo's Cloud Cafe | 494 W King St |

### 🍽️ Restaurants
| Name | Address |
|------|---------|
| Wild Craft Eatery | 506 W King St |
| The Social Boone | 585 W King St |
| Vidalia | 831 W King St |
| SouthEnd Brewing Co. | 747 W King St |
| The Local | 179 Howard St |

### 🪡 Tattoo Parlors
| Name | Address |
|------|---------|
| Noble Tattoos & Piercings | 432 W King St |
| Elevated Body Art | 740 W King St |
| Primal Flame Tattoo | 1434 NC-105, Unit 5 |

### 👗 Clothing Stores
| Name | Address |
|------|---------|
| Lililu on King | 549 W King St |
| Boone Belles | 617 W King St |
| Lucky Penny | 693 W King St |

### 🌿 Dispensaries
| Name | Address |
|------|---------|
| Apotheca Cannabis Dispensary | 161 Howard St, Ste C |
| Alpine's Farmacopia & Dispensary | 135 Hardin St |
| Holistic Health Solutions | 244 Shadowline Dr, Unit B |

**JSON schema per business:**
```json
{
  "id": "drip-coffee",
  "name": "Drip Coffee Bar",
  "address": "642 W King St, Boone, NC 28607",
  "category": "coffee",
  "rating": 4.1,
  "phone": "+1 828-865-3747",
  "hours": "Mon-Fri 7am-6pm, Sat 7am-7pm, Sun 7am-7pm",
  "tags": ["espresso", "local", "downtown"]
}
```

---

## 📋 Phase 2 — UI Architecture

**File:** `index.html`

### Component Layout (top → bottom)

```
┌─────────────────────────────────┐
│  HERO / HEADER                  │  "Downtown Boone, NC"
│  Sidewalk A-frame sign style    │  King Street Guide
├─────────────────────────────────┤
│  CATEGORY FILTER BAR            │  [All] [Coffee] [Food] [Ink] [Wear] [Green]
├─────────────────────────────────┤
│  BUSINESS GRID                  │  Card per business
│  ┌────────┐ ┌────────┐          │
│  │ Card   │ │ Card   │          │
│  └────────┘ └────────┘          │
├─────────────────────────────────┤
│  FOOTER                         │  "King Street, Boone NC 28607"
└─────────────────────────────────┘
```

### Business Card Fields
- Business name (large, styled)
- Category icon/badge
- Address
- Phone (tap-to-call on mobile)
- Hours summary
- Star rating (if available)

---

## 📋 Phase 3 — Visual Design System

### Color Palette (Appalachian + College Town)
```css
--color-bg:        #0f1923;   /* Deep mountain night */
--color-surface:   #1a2535;   /* Card background */
--color-primary:   #4a90c4;   /* Blue Ridge sky blue */
--color-accent:    #e8c47a;   /* Warm gold / lantern light */
--color-text:      #f0ece3;   /* Warm off-white */
--color-muted:     #7a8fa6;   /* Fog grey */
--color-coffee:    #c4813a;   /* Coffee brown */
--color-green:     #5aab6e;   /* Dispensary green */
--color-ink:       #9b59b6;   /* Tattoo purple */
--color-food:      #e05c45;   /* Restaurant red-orange */
--color-clothing:  #e8c47a;   /* Boutique gold */
```

### Typography
```css
--font-display:  'Playfair Display', serif;   /* Headers */
--font-body:     'Source Serif 4', serif;     /* Body text */
--font-mono:     'JetBrains Mono', monospace; /* Addresses */
```

### Card Design
- Slightly rotated (-1deg to +1deg) for hand-placed feel
- Left color border per category
- Subtle paper texture background
- Hover: lifts with shadow + straightens rotation

---

## 📋 Phase 4 — Interactivity (Vanilla JS)

### Features
1. **Category filter** — click tab → filter cards (CSS class toggle, no reload)
2. **Search bar** — live filter by name as user types
3. **Click to call** — `tel:` links on phone numbers
4. **Click for maps** — address links to Google Maps
5. **Sort toggle** — A–Z or by rating

### JS Modules (all inline, no build step)
```
renderCards(businesses)     → builds card HTML from data
filterByCategory(cat)       → filters displayed cards
filterBySearch(query)       → live search filter
initFilters()               → attaches click listeners
```

---

## 📋 Phase 5 — Responsive Behavior

| Breakpoint | Layout |
|------------|--------|
| < 480px    | 1 column, full-width cards |
| 480–768px  | 2 column grid |
| 768–1200px | 3 column grid |
| > 1200px   | 4 column grid |

Filter bar scrolls horizontally on mobile.

---

## 📋 Phase 6 — README

**File:** `README.md`

```markdown
# Downtown Boone, NC — King Street Directory

A local business guide for King Street and surrounding downtown Boone.

## Categories
- ☕ Coffee Shops
- 🍽️ Restaurants  
- 🪡 Tattoo Parlors
- 👗 Clothing Stores
- 🌿 Dispensaries

## Run Locally
Open index.html in any browser. No build step required.

## Update Businesses
Edit data/businesses.json to add, remove, or update listings.
```

---

## ✅ Execution Checklist (in order)

- [ ] Create `boone-directory/` project folder
- [ ] Create `data/businesses.json` with all 17 businesses
- [ ] Build `index.html` — HTML structure
- [ ] Add CSS — design system variables, layout, cards
- [ ] Load JSON data via `fetch()` or inline JS object
- [ ] Render cards dynamically from data
- [ ] Add category filter tabs
- [ ] Add search bar
- [ ] Add tap-to-call + maps links
- [ ] Test responsive layout at 3 breakpoints
- [ ] Write `README.md`

---

## ⚠️ Constraints & Notes

- **No framework** — plain HTML/CSS/JS only. Zero dependencies.
- **No build step** — must open directly in browser.
- **Mobile-first** — most users will view on phone while walking King St.
- **Offline-capable** — data embedded in JS, no API calls needed.
- **NC dispensaries** — these are hemp/CBD dispensaries operating legally in NC.

---

*Plan generated for Claude Code Plan Mode — approve to execute.*
