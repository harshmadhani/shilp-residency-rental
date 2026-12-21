# Painting, in the words a Gujarati would use

**English text, with the local terms in transliteration** so you can say them to a painter. Spelling is pronunciation, not textbook Gujarati. If you want a Hindi-script version as a PDF, the build is already in this repo; Gujarati script I would not trust myself to write.

## 1. The words

| English | What a person says here | What it actually means |
|---|---|---|
| Putty | **putty** | White-cement powder mixed with water. The *material* |
| Lapi | **lapi / lape / puning** | Spreading a thin full-wall coat of putty. The *action* |
| Astar | **astar** | The *base coat*. Most painters mean the primer; some also call the first putty coat "astar" |
| Primer | **primer** | The sealed coat the paint sticks to |
| Sealer | **sealer** | Stronger primer for chalky walls |
| Prep | **taiyari / ghisai-safai** | Everything done before paint: clean, scrape, sand, fill, mask |
| Spot putty | **khol bharvana / khali jagah putty** | Filling only cracks, holes and corners |
| One coat | **ek kot / ek fera** | One layer |
| Sanding | **ghisai / ragad** | Rubbing the wall smooth |
| Emulsion | **emulsion / plastic paint** | The wall paint |
| Distemper | **chuna / distemper** | The cheapest paint |
| Ceiling | **chhat** | |
| Wall | **dival** | |
| Damp | **bheenu / seen** | Moisture in the wall |
| Paint peeling | **ukhadva / nikalva** | Paint coming off |
| Hollow patch | **khokhlu** | Loose layer behind the putty |
| Labour | **majuri** | |
| Material | **samagri / material** | |
| Advance | **paghdi** | |
| Balance | **bakki** | |
| Guarantee | **guarantee / bharoso** | |

## 2. Is putty the same as lapi or astar?

**No, but they are related.** Putty is the material. Lapi is the job of spreading it. Astar is the base coat under it.

```mermaid
flowchart LR
    P["Putty<br/>the powder"] --> S["Spot putty<br/>khol bharvana"]
    P --> L1["Lapi ek kot<br/>thin, full wall"]
    L1 --> L2["Lapi be kot<br/>if still rough"]
    S --> A["Astar / primer"]
    L2 --> A
    A --> PA["2 coats paint<br/>rang"]
```

Think of it as cooking: **putty is the masala, lapi is the cooking.** You buy putty to do lapi. So when a painter says "1 coat primer/putty", he is mixing two different stages into one line, and you should ask which one he means.

## 3. What the wall is made of, layer by layer

```mermaid
flowchart TB
    A["Plaster<br/>semento ni dival"] --> B["Putty or lapi<br/>safed layer"]
    B --> C["Primer or sealer<br/>the glue"]
    C --> D["2 coats emulsion<br/>the colour"]
    D --> E["Tenant"]
```

Every layer must be dry before the next one. Paint over damp and the whole stack comes off.

## 4. The powder test, in local words

You already did the first step: "hathel thi dival ghiso, safed powder aave chhe."

```mermaid
flowchart TD
    A["Hathel thi dival ghiso"] --> B{"Safed powder aave?"}
    B -->|"Nahi, thoda j"| C["Primer ane 2 coats paint"]
    B -->|"Ha, khub"| D["Kapan thi feri ghiso"]
    D --> E{"Fer powder aave?"}
    E -->|"Nahi"| C
    E -->|"Ha"| F["Sealer pehlo coat<br/>+6-10k"]
    F --> C
    A --> G{"Dival bheeni chhe?<br/>plastik tap 24 kalak"}
    G -->|"Ha"| H["Pehla paani thik karo<br/>10-25k"]
    H --> C
```

## 5. What to say to the painter

> "Bhai, kitna square feet hai? 2,360 built-up nahi, dival aur chhat ka area hai, lagbhag 4,100. Lapi kitne kot, kahan kahan? Putty kaunsi company ki? Primer included hai ke nahi? Paint kaunsi aur kitne litre? Material aap laoge? Bill mere naam par aavse? 12 mahine guarantee likhit me aapse?"

If he answers "bhai badhu included hai", ask for it in writing with the brand and the litres. That is the whole negotiation.

## 6. One set of numbers, no confusion

**3,735 is an area. 37,000 is money.** They are different things and both are right in their own place:

- 4,100 sq ft = what gets painted (dry areas, toilets excluded).
- 3,735 sq ft = the same, if you also skip the balcony and the wash.
- ₹40,000 = the painter's quote at 4,100, which scales to about ₹36,450 at 3,735.
- ₹37,000–45,000 = the independent market estimate for primer + 2 coats Tractor at 4,100.

| Path | Range | Middle | When |
|---|---|---|---|
| Tractor + primer, no lapi | 37,000–45,000 | 41,000 | Putty sound |
| 1 lapi coat | 49,000–60,000 | 54,500 | Few walls fail the tape/water test |
| 2 lapi coats | 61,000–73,000 | 67,000 | Most walls fail, or you want a smooth finish |
| Full re-putty + Apcolite, white cement | 75,000–78,000 | 76,800 | Bare or patchy plaster |
| Full re-putty + acrylic + sealer | 96,000–1,00,000 | 98,000 | Premium finish; not for a rental |

Add **6,000–8,000** for a sealer if the powder does not stop after wiping. Add **10,000–25,000** if the damp test fails, and fix the water before anything else.
