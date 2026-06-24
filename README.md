# BuildWise

> Construction estimation made simple.

A lightweight, wall-by-wall construction estimation tool for civil engineers.
Runs entirely in the browser — no backend, no database, no login.

---

## Tech Stack

- React 18
- Vite 6
- Tailwind CSS 4
- Deployed on Vercel

---

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## Build for Production

```bash
npm run build
```

---

## Deploy to Vercel

```bash
npx vercel
```

Or connect your GitHub repo to [vercel.com](https://vercel.com) and it auto-deploys.

---

## User Flow

1. Select **Country** → currency auto-sets
2. Toggle **Labour** on/off
3. Add **Rooms** (Hall, Kitchen, Bedroom…)
4. Inside each room, add **Walls** with width, height, condition
5. Select **Services** (Putty / Primer / Paint / Crack Filling / Labour)
6. Enter optional **Rates** per service
7. Click **Generate Estimate** → view wall-by-wall breakdown, room totals, grand total

---

## Calculation Engine

All formulas live in `src/estimateEngine.js`.

Placeholder formulas are used by default — replace them with real values from your engineer.

| Service | Formula |
|---|---|
| Putty | 1 bag per 50 sq ft |
| Primer | 1 litre per 40 sq ft |
| Paint | 1 litre per 35 sq ft (2 coats) |
| Crack Filling | 1 kg per 80 sq ft |
| Labour | 1 painter, 1 day per 200 sq ft |

---

## Notes

- No data is ever saved. Closing the tab clears everything.
- No localStorage, no cookies, no backend.
- All calculations happen inside the browser.
