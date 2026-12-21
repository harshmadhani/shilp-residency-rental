# Visual Guide

**Diagrams for the fit-out, the painting decision and the spend.** Rendered by GitHub from the mermaid blocks below. An interactive version is in `dashboard/index.html` (open it in any browser).

## 1. Where the money goes

```mermaid
flowchart LR
    F["Fit-out<br/>1,43,644"] --> R["Ready to let"]
    P["Painting<br/>40,000 to 1,39,600"] --> R
    D["Readiness<br/>12,700"] --> R
    R --> A["All-in<br/>1,96,344 to 2,95,944"]
```

## 2. Fit-out: spent vs remaining

```mermaid
pie showData
    title Fit-out 1,43,644
    "Spent" : 135244
    "Still to spend" : 8400
```

Remaining is curtain rods 6,000 + mirrors 2,400 + installation 8,650 + geyser fitting 2,100.

## 2a. Every bought item, with its price

| Item | Brand / spec | ₹ |
|---|---|---|
| Kitchen + doors | IS 710 ply, 1 mm laminate, Ebco | 71,000 |
| 6 ceiling fans | atomberg Renesa Prime Remote 1200 | 23,094 |
| Kitchen fan | atomberg 900 mm | 3,400 |
| 3 bath lights + foyer/balcony lamps | Crompton 9 W, 16 W bulbs | 2,000 |
| Bath accessories, 15 pcs | Acura 708 / 704 / 706 + Hector | 9,000 |
| 3 geysers | AO Smith Minibot 3 L | 10,500 |
| Pigeon net | Plastic mesh, all windows + balcony | 5,500 |
| Electrician installation | | 8,650 |
| Geyser fitting | | 2,100 |
| Mirrors (pending) | Local 18 × 24 | 2,400 |
| Curtain rods (pending) | Local SS 1" | 6,000 |
| **Fit-out** | | **1,43,644** |

## 3. How I tier a purchase

```mermaid
flowchart LR
    B["Budget<br/>cheapest branded, warranted"] --> V["Value<br/>1.2 to 2x, my default"]
    V --> S["Slightly expensive<br/>2 to 4x"]
    S --> O["Overkill<br/>tenant sees nothing"]
```

## 4. Painting decision tree

```mermaid
flowchart TD
    T["Nine putty checks"] --> D{"Damp test fails?"}
    D -->|Yes| X["Fix water first<br/>10-25k, then recheck"]
    X --> T
    D -->|No| W{"Wipe test:<br/>powder stops?"}
    W -->|No| SE["Add wall sealer<br/>+6-10k"]
    W -->|Yes| TS{"Tape, scratch,<br/>water pass?"}
    SE --> TS
    TS -->|Yes| P1["Primer + 2 coats Tractor<br/>37-45k"]
    TS -->|Few walls fail| P2["Spot putty + 1 lapi<br/>49-60k"]
    TS -->|Most walls fail| P3["Full re-putty<br/>76,800 white cement<br/>98,000 acrylic + sealer"]
```

## 5. Order of work

```mermaid
flowchart LR
    A["Fix damp"] --> B["Scrape loose"] --> C["Putty or lapi"] --> S["Sand"] --> Q{"Chalky?"}
    Q -->|Yes| SE["Sealer"] --> P["Primer"] --> E["2 coats emulsion"]
    Q -->|No| P
```

## 6. Where each source is

| What | Link |
|---|---|
| Asian Paints Tractor, official spec and MRP | https://www.asianpaints.com/paint-products/interior-wall-paints/plain-finishes/tractor-emulsion.html |
| Tractor 20 L, online street price | https://home-run.co/products/asian-paints-tractor-emulsion |
| Tractor 20 L, another online price | https://paintnhardware.com/wall-finishes/297-tractor-emulsion-white-20l.html |
| Asian Paints / Birla Opus dealer in Ahmedabad | https://khodiyartraders.com/ |
| Ahmedabad paint dealer directory | https://ahmedabad.idbf.in/paint-and-hardware |
| Plywood and kitchen board rates, Lati Bazar | https://samtaplywood.in/kitchen-cabinet-cost.html |
| Deep cleaning, Ahmedabad | https://hometriangle.com/ahmedabad/house-cleaning |
| Deep cleaning, second source | https://techsquadteam.com/deep-home-cleaning-in-ahmedabad |
| Pest control, Ahmedabad | https://www.servicebazzar.com/ahmedabad/pest-control-services |
| Ahmedabad construction and labour rates | https://genuinerate.com/rates/ahmedabad |
| House painting, Ahmedabad | https://aapkapainter.com/services/house-painting/ahmedabad |
| Homefab curtains, 2-panel pack | https://www.amazon.in/Homefab-India-Royal-Polyester-Curtain/dp/B00NRQOYZG |

Product pages for the fans, geysers, bath set and net were verified in earlier sessions but I do not have their URLs in this one, so I am not listing a guessed link.
