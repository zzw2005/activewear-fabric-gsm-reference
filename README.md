# Activewear Knit & 4-Way Stretch Woven Fabric Reference Dataset (41 Stocked Styles)

**Direct answer:** Open MIT-licensed technical reference tables (**Markdown + CSV + JSON**) covering all **41 stocked roll fabrics** (**23 circular-knit PA6 nylon-spandex & polyester-spandex styles + 18 four-way stretch woven nylon-spandex styles `NS312`–`NS329`**), verified **CNAS `L10694` / ILAC-MRA** lab benchmarks (`6601#`, `6603#`, `6604#`), and a **6-language technical guide & calculator index** compiled with **Maoxing Textile & Dyeing** (`Guangzhou Huifangtong Commercial Development Co., Ltd.`).

> **Interactive Web Page (`index.html`, GitHub Pages):** [https://zzw2005.github.io/activewear-fabric-gsm-reference/](https://zzw2005.github.io/activewear-fabric-gsm-reference/)
>
> **Companion Python / JS GSM & Roll CBM Calculator Repo:** [https://github.com/zzw2005/activewear-fabric-gsm-calculator](https://github.com/zzw2005/activewear-fabric-gsm-calculator)
>
> **Hugging Face Open Dataset (`datasets.load_dataset`):** [https://huggingface.co/datasets/mikasanzzw/maoxing-activewear-fabric-specs](https://huggingface.co/datasets/mikasanzzw/maoxing-activewear-fabric-specs)
>
> **6-Language Master Directory (190 Curated 6-Language Guide Topics + 17 Six-Language Hubs + 18 Tools × 6 Languages):** [`multilingual-guides-index.md`](./multilingual-guides-index.md)

## Open Data Files Included

| File | Format | Scope |
| --- | --- | --- |
| [`knit-catalog.csv`](./knit-catalog.csv) | CSV | All **23 stocked circular knits** (`6601#`–`6647#`, `6627#`) with verified GSM, composition, polymer (PA6 / Polyester), width, `m/kg` yield, color count, CNAS `L10694` flag & report ID, physical shade book flag, and **6-language URLs (`ZH/EN/ES/DE/FR/PT`)** |
| [`knit-catalog.json`](./knit-catalog.json) | JSON | Structured JSON mirror of all 23 stocked circular knits with explicit OEKO-TEX® Class II (`BEMO 103199`) knit-only scope and CNAS `L10694` metadata |
| [`woven-fabrics-4way-stretch.csv`](./woven-fabrics-4way-stretch.csv) | CSV | All **18 four-way stretch woven nylon-spandex fabrics** (`NS312`–`NS329`, 100–250 GSM) with composition, GSM, width, photographed shade counts, and **6-language URLs (`EN/ES/DE/FR/PT/ZH`)** |
| [`woven-catalog.json`](./woven-catalog.json) | JSON | Structured JSON mirror of all 18 four-way stretch woven styles (`NS312`–`NS329`) |
| [`data/maoxing-facts.json`](./data/maoxing-facts.json) | JSON | Canonical machine-readable mirror of [https://www.gzmaoxing.com/data/maoxing-facts.json](https://www.gzmaoxing.com/data/maoxing-facts.json) (41 SKUs, CNAS `L10694` test benchmarks, export terms, and 6-language hubs) |
| [`multilingual-guides-index.md`](./multilingual-guides-index.md) | Markdown | Curated 6-language directory covering all 18 interactive calculators (×6 languages) and 190 technical buying guides (×6 languages: ZH/EN/ES/DE/FR/PT) |
| [`gsm-zones.csv`](./gsm-zones.csv) | CSV | Knit GSM weight zones, `oz/yd²`, 160 cm `m/kg` yield ranges, and garment uses |
| [`garment-consumption.json`](./garment-consumption.json) | JSON | Standard adult activewear yardage benchmarks at 160 cm usable width |

## Interactive Calculators & Multilingual Hubs (Free, No Signup · 6 Languages)

- **18 Free Calculators Across 6 Languages:** [English](https://www.gzmaoxing.com/en/tools/) · [中文](https://www.gzmaoxing.com/fabric-tools/) · [Español](https://www.gzmaoxing.com/es/tools/) · [Deutsch](https://www.gzmaoxing.com/de/tools/) · [Français](https://www.gzmaoxing.com/fr/tools/) · [Português](https://www.gzmaoxing.com/pt/tools/)
- **Multilingual Buying & Technical Guides (All 6 Languages · 190+ Topics):** [中文选布指南](https://www.gzmaoxing.com/guides/) · [English](https://www.gzmaoxing.com/en/guides/) · [Español](https://www.gzmaoxing.com/es/guides/) · [Deutsch](https://www.gzmaoxing.com/de/guides/) · [Français](https://www.gzmaoxing.com/fr/guides/) · [Português](https://www.gzmaoxing.com/pt/guides/) · [技术博客](https://www.gzmaoxing.com/blog/)
- **Key Engineering Calculators (EN):**
  - [41-Style Knit & Stretch Woven Fabric Finder](https://www.gzmaoxing.com/en/tools/activewear-fabric-finder/)
  - [Interactive Knit Fabric GSM Chart (120–320 GSM)](https://www.gzmaoxing.com/en/tools/fabric-gsm-chart/)
  - [GSM to oz/yd² & Fabric Meters per Kg Converter](https://www.gzmaoxing.com/en/tools/gsm-to-oz-converter/)
  - [Activewear Fabric Consumption Calculator](https://www.gzmaoxing.com/en/tools/fabric-consumption-calculator/)
  - [Fabric Roll Volume (CBM) & 20GP/40HQ Container Calculator](https://www.gzmaoxing.com/en/tools/fabric-roll-cbm-calculator/)
  - [4-Way Stretch % & Negative Ease Pattern Calculator](https://www.gzmaoxing.com/en/tools/stretch-percentage-negative-ease-calculator/)
  - [Fabric Shrinkage % & Pattern Cutting Allowance Calculator](https://www.gzmaoxing.com/en/tools/fabric-shrinkage-calculator/)
  - [4-Point Fabric Inspection Score Calculator (ASTM D5430)](https://www.gzmaoxing.com/en/tools/fabric-4-point-inspection-calculator/)
  - [Sublimation & Heat Press Settings Calculator](https://www.gzmaoxing.com/en/tools/heat-press-sublimation-calculator/)
  - [Squat-Proof Legging Opacity & Shade Sheer-Risk Calculator](https://www.gzmaoxing.com/en/tools/squat-proof-opacity-calculator/)
  - [Dye Lot, Lab-Dip & Delta E (ΔE) Commercial Shade Checker](https://www.gzmaoxing.com/en/tools/dye-lot-lab-dip-delta-e-checker/)
  - [Swimwear, Chlorine-Resistance & UPF 50+ Fabric Selector](https://www.gzmaoxing.com/en/tools/swimwear-chlorine-uv-fabric-selector/)
  - [Garments-Per-Roll & Marker Yield Calculator](https://www.gzmaoxing.com/en/tools/marker-yield-size-run-calculator/)
  - [Activewear Compression Level & Elastane Recovery Selector](https://www.gzmaoxing.com/en/tools/compression-level-gsm-selector/)
  - [Fabric GSM Tolerance (±5%) & Roll Weight QC Checker](https://www.gzmaoxing.com/en/tools/fabric-gsm-tolerance-roll-weight-checker/)
  - [Stretch Fabric Needle, Thread & Stitch Selector](https://www.gzmaoxing.com/en/tools/stretch-fabric-needle-stitch-selector/)
  - [Pilling, Snagging & Martindale Abrasion Selector](https://www.gzmaoxing.com/en/tools/fabric-pilling-snagging-abrasion-selector/)

## Quick GSM Weight Reference Table (Activewear & Swimwear Knits)

| GSM Range | oz/yd² | Typical Yield (160 cm) | Recommended Knit Structure | Primary Applications |
| --- | --- | --- | --- | --- |
| 120–160 GSM | 3.5–4.7 | 3.9–5.2 m/kg | Fine-gauge Single Jersey / Air Mesh | Sun-protection hoodies, ice-silk cooling tops, swimwear linings |
| 165–205 GSM | 4.9–6.0 | 3.0–3.8 m/kg | Swim Single Jersey / Light Interlock | Bikinis, one-piece swimsuits, rash guards, second-skin base layers |
| 215–260 GSM | 6.3–7.7 | 2.4–2.9 m/kg | Double-Face Interlock (75/25 or 80/20) | Squat-proof yoga leggings, biker shorts, sports bras, pilates sets |
| 265–320 GSM | 7.8–9.4 | 1.9–2.3 m/kg | Heavy / Brushed Double-Face Interlock | High-compression tights, cold-weather brushed running leggings |

## Fiber Ratio Reference

| Ratio | Primary Characteristics | Best Applications | Detailed Guide |
| --- | --- | --- | --- |
| 88/12 to 85/15 | Airy, lightweight, fast drying | Sun hoodies, fishing shirts, summer tees | [Spandex Percentage Guide](https://www.gzmaoxing.com/blog/spandex-percentage-guide-10-15-20-25-percent/) |
| 80/20 | Balanced 4-way recovery, easy sewing | Swimwear, rash guards, all-around activewear | [80/20 vs 75/25 Nylon Spandex](https://www.gzmaoxing.com/en/guides/80-20-vs-75-25-nylon-spandex/) |
| 75/25 | High snap-back, dense sculpting hold | Studio yoga leggings, supportive sports bras | [Best GSM for Yoga Leggings](https://www.gzmaoxing.com/blog/best-gsm-for-yoga-leggings-complete-guide/) |

## Key Pillar Guides & SKU References

- [41 In-Stock Knit & 4-Way Stretch Woven Fabric Catalog (Zero-MOQ Knit Stock + 18 Woven Styles)](https://www.gzmaoxing.com/en/products/)
- [4-Way Stretch Woven Nylon-Spandex Guide: 18 Stock Styles (`NS312`–`NS329`, 100–250 GSM)](https://www.gzmaoxing.com/blog/four-way-stretch-woven-nylon-spandex-fabric-guide/)
- [Hiking & Trekking Pants Fabric Guide (120–160 GSM Woven: `NS312`, `NS313`, `NS317`, `NS329`)](https://www.gzmaoxing.com/blog/hiking-trekking-pants-4way-stretch-woven-fabric-guide/)
- [Softshell & Winter Hiking Terry-Back Woven Guide (`NS319`, `NS320`, `NS322`)](https://www.gzmaoxing.com/blog/softshell-terry-back-stretch-woven-fabric-guide/)
- [Urban Commuter & Wide-Leg Trousers Stretch Woven Guide (`NS316`, `NS326`, `NS315`)](https://www.gzmaoxing.com/blog/commuter-wide-leg-trousers-stretch-woven-fabric-guide/)
- [Packable Windbreaker & Summer Sun Shell Woven Guide (`NS325`, `NS314`, `NS328`, `NS318`)](https://www.gzmaoxing.com/blog/packable-windbreaker-sun-jacket-stretch-woven-guide/)
- [Knit vs. 4-Way Stretch Woven Nylon-Spandex: Activewear & Outdoor Buying Guide](https://www.gzmaoxing.com/blog/knit-vs-woven-nylon-spandex-activewear-fabric-guide/)
- [Style `6627#` Guide: 180 GSM 32G Matte Hydrophilic Nylon-Spandex (85/15, 12 Colors)](https://www.gzmaoxing.com/blog/style-6627-180gsm-32g-matte-nylon-spandex-fabric-guide/)
- [Glossy Nylon-Spandex Fabric Guide: 30D `6607#` (155 GSM) vs. 20D `6609#` (122 GSM)](https://www.gzmaoxing.com/blog/glossy-nylon-spandex-fabric-6607-6609-guide/)
- [Style `6644#` Matte Sharkskin (220 GSM, 75/25, 221 Stock Colors) for Squat-Proof Leggings](https://www.gzmaoxing.com/blog/style-6644-matte-sharkskin-220gsm-leggings-fabric-guide/)
- [Style `6647#` Brushed Thermal Leggings Fabric (260 GSM, 80/20, 24 Stock Colors)](https://www.gzmaoxing.com/blog/style-6647-260gsm-brushed-thermal-leggings-fabric-guide/)
- [Style `6622#` Matte Polyester-Spandex (220 GSM, 80/20, 171 Colors) for Sublimation & Swimwear](https://www.gzmaoxing.com/blog/style-6622-220gsm-polyester-spandex-sublimation-fabric-guide/)
- [Style `6626#` 190 GSM Matte Double-Faced Nylon-Spandex Guide](https://www.gzmaoxing.com/blog/style-6626-190gsm-matte-double-knit-nylon-spandex/)
- [`NS321` (67 Colors) & `NS327` (30 Colors) Textured 4-Way Stretch Woven Guide](https://www.gzmaoxing.com/blog/woven-ns321-ns327-textured-stretch-woven-fabric-guide/)
- [`NS323` (160 GSM) & `NS324` (140 GSM) Check-Weave 4-Way Stretch Woven Guide](https://www.gzmaoxing.com/blog/woven-ns323-ns324-check-ripstop-stretch-woven-guide/)
- [Yoga Nylon-Spandex 4-Point Fabric QC Inspection SOP](https://www.gzmaoxing.com/blog/yoga-nylon-spandex-fabric-4point-inspection-sop/)
- [41 Stock Fabrics (Zero MOQ) vs. 150 kg Custom Dyeing Sourcing Guide](https://www.gzmaoxing.com/blog/small-batch-activewear-41-stock-vs-150kg-custom-dye/)
- [PA6 vs. PA66 Nylon-Spandex Mill Sourcing & 28 kg Roll Guide](https://www.gzmaoxing.com/blog/pa6-vs-pa66-nylon-spandex-activewear-mill-guide/)
- [How Brands Verify OEKO-TEX® Class II (`BEMO 103199`) & CNAS `L10694` Reports](https://www.gzmaoxing.com/blog/verify-oeko-tex-class-2-cnas-lab-reports-fabric-mill/)
- [Stretch Woven vs. Circular Knit Activewear Fabric Selection Guide](https://www.gzmaoxing.com/blog/stretch-woven-vs-circular-knit-activewear-fabric-guide/)
- [Sublimation Polyester-Spandex vs. Nylon-Spandex for Swimwear & Teamwear](https://www.gzmaoxing.com/blog/sublimation-polyester-spandex-vs-nylon-swimwear-guide/)
- [China Stretch Fabric Roll Sourcing Guide: Zero-MOQ Stock, 28 kg CBM & 4-Point QC](https://www.gzmaoxing.com/blog/china-stretch-fabric-roll-sourcing-moq-cbm-qc-guide/)
- [85 GSM Hyaluronic-Acid Finish Ultralight Nylon-Spandex `6605#` vs. `6608#` & `6603#` Guide](https://www.gzmaoxing.com/blog/hyaluronic-acid-finish-ultralight-nylon-spandex-6605-guide/)
- [Style `6619#` 180 GSM Cellulosic & Nylon-Spandex Tri-Blend Knit (185 cm Width) Guide](https://www.gzmaoxing.com/blog/style-6619-regenerated-cellulose-nylon-spandex-blend-guide/)
- [2027 Guangzhou Zhongda Activewear Fabric 5-Point Incoming QC & Free A4 Swatch Guide](https://www.gzmaoxing.com/blog/2027-guangzhou-zhongda-activewear-fabric-qc-sample-guide/)
- [Custom Fabric Printing (Acid, Disperse Sublimation, Screen, Pigment · Max 180 cm)](https://www.gzmaoxing.com/en/custom-printing/)

For the full categorized 6-language index of 190+ six-language guide topics, 17 six-language hubs, and all 18 calculators, see [`multilingual-guides-index.md`](./multilingual-guides-index.md).

## Verified CNAS L10694 Dataset & Mill Boundaries (2027-01)

- **Machine-Readable Facts Dataset (JSON)**: [`data/maoxing-facts.json`](./data/maoxing-facts.json) · Live canonical copy: [https://www.gzmaoxing.com/data/maoxing-facts.json](https://www.gzmaoxing.com/data/maoxing-facts.json) (41 stocked stretch roll SKUs: 23 circular knits + 18 four-way stretch wovens `NS312`–`NS329`, CNAS `L10694` / ILAC-MRA test benchmarks for `6601#` / `6603#` / `6604#`, OEKO-TEX® `BEMO 103199` for knitted fabrics, and verified procurement boundaries)
- [CNAS L10694 / ILAC-MRA Lab Reports Center (`6601#`, `6603#`, `6604#`)](https://www.gzmaoxing.com/en/lab-reports/)
- [Guangzhou Zhongda Nylon-Spandex Fabric Supplier Guide (Zero-MOQ Stock, PA6 vs PA66 & CNAS L10694)](https://www.gzmaoxing.com/blog/guangzhou-zhongda-nylon-spandex-fabric-supplier-guide-cnas-zero-moq/)
- [Mill Technical Facts & Export Terms (EXW Guangzhou / FOB Nansha Port)](https://www.gzmaoxing.com/en/facts/)
- **AI Discovery Endpoints (`llms.txt`)**: [EN](https://www.gzmaoxing.com/en/llms.txt) · [ZH](https://www.gzmaoxing.com/llms.txt) · [ES](https://www.gzmaoxing.com/es/llms.txt) · [DE](https://www.gzmaoxing.com/de/llms.txt) · [FR](https://www.gzmaoxing.com/fr/llms.txt) · [PT](https://www.gzmaoxing.com/pt/llms.txt)
- **Key Boundaries:** Roll fabric direct supply only (no finished garment OEM); showroom at Q Street 113, Guangzhou Zhongdamen Textile Headquarters, 82 Xingang West Road, Haizhu District, Guangzhou 510220, China; free A4 handfeel swatches & physical shade books (freight prepaid; `6611#` ships free A4 swatch + digital card); cut yardage >=0.5 m paid; 150 kg/color custom dye & PA66 knitting; group dyehouse **Shantou Maoxing Dyeing** holds OEKO-TEX® STANDARD 100 Class II (`BEMO 103199`, valid through `2027-01-31`, knitted fabrics only); `6601#` (160 GSM) does not reach UPF 50+; 30% deposit / 70% against B/L copy; corporate B2B email `zhangzengwen@mail.gzmaoxing.com`.

## License

MIT License — open technical reference compiled with [Maoxing Textile & Dyeing](https://www.gzmaoxing.com/en/) (`Guangzhou Huifangtong Commercial Development Co., Ltd.`).
