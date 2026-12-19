# Shilp Residency — Rental Fit-out Pack

**Property:** Flat No. ____, C Block (3-Series), Shilp Residency, Near Olive Greens, Gota, SG Highway, Ahmedabad 382481 — 3 BHK, 2,360 sq ft built-up.

Working documents for fitting out the flat for **long-term furnished rental** (target: 2–3 years, extendable to 5–10+).

## Contents

| File | Purpose |
|---|---|
| `docs/spec-and-quotation.en.md` | Materials explained, what was negotiated, and the suggested quotation (English) |
| `docs/wardrobe-buying-guide.en.md` | What wardrobe to buy for each bedroom, sized from the unit plan |
| `docs/lights-fans-fixtures.en.md` | Fans, lights, geysers, pigeon net and bathroom fittings — live prices, Amazon/Flipkart ratings, costed buy list, and the bought-vs-pending status chart (§0) |
| `docs/painting-and-rental-readiness.en.md` | Painting (putty, lapi, primer, emulsion) costs and the pre-letting checklist — Ahmedabad rates, four costed options, all-in number |
| `docs/budget-picks.en.md` | Every head in one place: my tier scale (budget / value / slightly expensive / overkill), the pick and price per item, and the cheaper and upgrade alternatives by brand |
| `docs/visual-guide.en.md` | Mermaid diagrams: money flow, painting decision tree, order of work, tier scale, and the source links |
| `docs/painting-local-words.md` | Painting explained with the words a Gujarati painter uses (lapi, astar, putty, ghisai), with mermaid diagrams |
| `dashboard/index.html` | Offline dashboard: spend cards, a painting calculator, the stage costs and the tier scale. Open it in a browser |
| `docs/vendor-confirmation.en.md` | Work confirmation / specification sheet, English reference version |
| `docs/quotation.hi.md` | Hindi quotation — source of the PDF handed to the contractor |
| `pdf/quotation.hi.pdf` | **Hindi quotation — the file to give the furniture contractor.** It is the pre-negotiation version (₹83,835); the final agreed price was ₹71,000 |
| `docs/fitting-list.hi.md` | Hindi fitting list — source of the PDF handed to the electrician |
| `pdf/fitting-list.hi.pdf` | **Hindi fitting list — the file to give the electrician** |
| `assets/floor-plan-3bhk.webp` | Shilp 3 BHK unit plan (room dimensions used in the guides) |
| `build/md2html.js` | Renders the Hindi documents to print-ready HTML |
| `build/build-pdf.ps1` | Renders the HTML to PDF with headless Chrome |

English documents are kept as markdown for reference. Only the two documents that go to tradesmen — the quotation and the fitting list — are produced in Hindi as PDFs.

## Purchase status — updated 18 December 2026

| Bought | Qty | ₹ |
|---|---|---|
| **atomberg Renesa Prime Remote 1200 mm, Gloss White** | **6** | **23,094** |
| **Crompton 9 W bathroom lights** | **3** | 1,650 (budget price) |
| **16 W bulb + big-cup holder — foyer, balcony** | **2** | 350 (budget price) |
| **Kitchen + door laminate (contractor, negotiated from 83,835)** | **1** | **71,000** |
| **AO Smith Minibot 3 L geysers** | **3** | **10,500** |
| **Bath accessories, 15 pieces SS 304** | **1 lot** | **9,000** (negotiated from 10,755) |
| **Pigeon net, balcony + all windows, extended** | **1** | **5,500** |
| **Kitchen fan, atomberg 900 mm** | **1** | **3,400** |

**Pending:** 6 curtain rods, 3 mirrors. Dropped as not required: LED battens, night lamps, toilet and kitchen exhausts.

| | ₹ |
|---|---|
| Whole fit-out (furniture + fixtures + geysers + net) | 1,43,644 |
| Spent | 1,35,244 |
| Still to spend | 8,400 |

**Lights: nothing left to buy** — the 12 LED battens and 3 night lamps were dropped on 18 Dec. Fitted: 3 bathroom lights, foyer, balcony. The itemised chart is **§0** and the room-by-room list is **§1** of `docs/lights-fans-fixtures.en.md`.

The itemised bought/pending chart, with the order to buy the rest in, is **§0 of `docs/lights-fans-fixtures.en.md`**. The Hindi fitting list already reflects it: **5 fans to fit now, 1 bedroom fan and the kitchen fan deferred, with their points and hooks prepared now.**

## Rebuilding the PDFs

```powershell
node build/md2html.js
powershell -ExecutionPolicy Bypass -File build/build-pdf.ps1
```

## Key decisions locked

- **Core material:** branded plywood (not MDF / particle board).
- **Kitchen ply:** `IS 710` (BWR/BWP — boiling-water-proof).
- **Wardrobe ply:** `IS 710` preferred, `IS 303` (MR) minimum.
- **Laminate:** 1 mm on both faces.
- **Edge banding:** 2 mm PVC, fully sealed on every edge.
- **Hardware:** branded (Ebco / Hettich). No local no-name.
- **Excluded:** granite counter (already installed), sink, hob, chimney, fans, lights, curtains, paint, AC pelmet, appliances, loose furniture.
