# Code Graph — `magar-shikoum-piruk.html`

Single-file React 18 (UMD, pre-compiled JSX → `React.createElement`), 10,929 lines / ~674 KB.
No build step, no modules, no network requests (React and the Heebo font are embedded).
Most of the file is static price data (~8,700 lines) plus the embedded React builds (~300 lines, minified).

## 1. File layout

_Line numbers refreshed 2026-12-18 against commit `dbdc44f`._

| Lines | Block | Role |
|---|---|---|
| 9–53 | `@font-face` ×5 — Heebo WOFF2 subsets, embedded (OFL 1.1) | UI font; works offline |
| 55–87 | React 18.2.0 UMD — embedded (MIT) | Runtime dependency |
| 89–357 | ReactDOM 18.2.0 UMD — embedded (MIT) | Runtime dependency |
| 363 | Hook aliases | `useState`, `useMemo`, `useEffect`, `useRef` |
| 370–9080 | `DB_ITEMS` | **602 price items, 42 chapters (cat)** |
| 9081–9089 | `ALL_CATS`, `SUB_CHAPTERS` | Derived from `DB_ITEMS` at load |
| 9090–9133 | `CAT_LETTERS` | Chapter letter (א…מב) — all 42 chapters |
| 9134–9143 | `fmt`, `fmtN` | he-IL number / ₪ formatting |
| 9144–9189 | `CAT_SHORT` | Short labels for cross-ref chips — all 42 |
| 9190–~9235 | `CAT_REFS` | Chapter → related chapters (142 edges) — all 42 |
| 9240–9273 | `LS_PREFIX`, `load` / `save` | Persistence: `window.storage` (Claude artifact API), fallback `localStorage`; `save` reports failure |
| 9274–9290 | `newSpecId`, `dedupeSpecIds` | Collision-free row ids; repairs older saved bills |
| 9291–10793 | `App` | Main component, 3 tabs; `worksBase` / `rowAmt` for `%` rows; `vatReg` / `vatTag` for VAT-registered insureds |
| 10794–10927 | `AddForm` | Modal form: qty / price / zone / notes; VAT preview uses `vatRate` / `vatRegistered` |
| 10928 | `createRoot(#root).render(App)` | Entry point |

## 2. Dependency graph

```mermaid
flowchart TD
  CDN[React 18 UMD + Heebo - embedded] --> ENTRY[createRoot.render App]
  ENTRY --> APP[App]

  subgraph DATA[Static data layer]
    DB[DB_ITEMS 602 items]
    DB --> ALLC[ALL_CATS]
    DB --> SUBC[SUB_CHAPTERS]
    LET[CAT_LETTERS]
    SHORT[CAT_SHORT]
    REFS[CAT_REFS]
    CC[CC colors - inside App]
  end

  subgraph STORE[Persistence]
    LOAD[load key,def] --> WS[(window.storage)]
    LOAD --> LS[(localStorage)]
    SAVE[save key,val] --> WS
    SAVE --> LS
    SAVE -- fails --> WARN[red warning bar]
    IDS[newSpecId / dedupeSpecIds]
  end

  subgraph STATE[App state]
    S1[tab: db / spec / report]
    S2[search, cat, subCat, sortK, sortD]
    S3[specRows]
    S4[proj header + vatRegistered]
    S5[addModal, editIdx, ready]
  end

  APP --> STATE
  APP -- mount --> LOAD
  LOAD --> IDS
  IDS --> S3
  S3 -- effect --> SAVE
  S4 -- effect --> SAVE

  S2 --> FILT[filtered useMemo]
  DB --> FILT
  S3 --> GRP[grouped useMemo by cat]
  S3 --> TOT[worksBase + pct rows -> totalBefore -> vatAmt, 0 if vatRegistered -> minus deductible -> max 0 -> totalAfter]
  S4 --> TOT

  FILT --> TDB[Tab DB: price table]
  ALLC --> TDB
  SUBC --> TDB
  REFS --> TDB
  SHORT --> TDB
  CC --> TDB
  TDB -- click add --> MOD[addModal -> AddForm]
  MOD -- addToSpec --> S3

  GRP --> TSPEC[Tab SPEC: bill of quantities]
  LET --> TSPEC
  TOT --> TSPEC
  TSPEC -- updateRow / removeRow / addCustomRow / clearSpec --> S3

  GRP --> TREP[Tab REPORT: printable]
  LET --> TREP
  TOT --> TREP
  TREP --> PRINT[window.print]
```

## 3. Data flow (claim workflow)

```
DB_ITEMS ─filter/sort─► DB tab ─► AddForm(qty, price=pRef, zone, notes)
     └────────────────────────────────► addToSpec ─► specRows ─► window.storage
specRows ─group by cat─► SPEC tab (editable) ─► REPORT tab ─► print / PDF
Σ rowAmt (qty×unitPrice; %-rows = worksBase×qty×price/100) → + VAT(proj.vatRate; nil if insured is VAT-registered) → − deductible → max(0, …) = totalAfter
```

## 4. Data profile

- 602 items, 0 duplicate IDs, 0 missing required fields, 0 `pMin ≤ pRef ≤ pMax` violations.
- Units: יח' 243 · מ"ר 190 · מ' 80 · עבודה 35 · other 54 (בדיקה, יום, חודש, טון, % …).
- Sources: "מחירי שוק 2025" 330 (55%), עוז בנייה 54, חברות שיקום 24, מחירון דקל 23, claim 250012243804 19.
- Largest chapters: טיח/שפכטל/צבע 48 · שיקום חשמל 44 · שיקום נזקי אש 43 · אלומיניום 42.

## 5. Findings

| # | Severity | Finding | Effect |
|---|---|---|---|
| 1 | ~~High~~ **Fixed** | `NZ-008` (management & supervision) has unit `%`, pRef 5, but totals compute `qty × unitPrice` | Adding it yields **₪5**, not 5% of works — supervision fee silently understated |
| 2 | ~~High~~ **Fixed** | 18 of 42 chapters have no entry in `CAT_LETTERS` (all water-damage, "לפי מידה", roofing, carpentry, careful dismantling chapters) | Spec and printed report show chapter **"?"** and row refs **"?-1"** — unacceptable in a formal loss-assessment document |
| 3 | ~~Medium~~ **Fixed** | `window.storage` exists only inside the Claude artifact runtime; `load`/`save` swallow errors | Opened as a plain HTML file, the spec is **not persisted** — refresh loses the work with no warning |
| 4 | ~~Medium~~ **Fixed** | 12 chapters missing from `CAT_SHORT`, 5 from `CAT_REFS` (water-damage group) | Cross-ref chips fall back to long names; 5 chapters show no related chapters |
| 5 | ~~Low~~ **Fixed** | `specId = Date.now()+""` | Two rows created in the same millisecond collide (edit/delete hits both) |
| 6 | ~~Low~~ **Fixed** | `const VAT = 0.18` unused; header comment says "48 items, 8 categories" | Stale/dead code, misleading documentation |
| 7 | ~~Low~~ **Fixed** | React loaded from cdnjs | Offline use (site inspection without signal) fails to render |
| 8 | ~~Note~~ **Fixed** | Deductible subtracted after VAT on the gross amount | Consistent with common practice, but should be stated explicitly in the report wording |

### Fix log

- **#1** — `App` now computes `worksBase` (sum of all non-`%` rows, before VAT) and `rowAmt(row)`; a row with unit `%` is priced as `worksBase × qty × unitPrice / 100`. Used in the row totals, chapter subtotals and grand total of both the spec and report tabs. The report shows the rate as `5%`; `AddForm` shows "% of works – calculated in the bill" in place of a ₪ amount.
- **#2** — The 18 missing chapters get letters כה … מב in database order (e.g. חיפויים, גינון ומומחים = לח, סיכוך גג ומבנה = מב).
- Checked in headless Chromium: 10 m² × ₪215 + 2 × ₪1,000 + NZ-008 at 5% → NZ-008 = ₪208 (5% of ₪4,150), subtotal ₪4,358, VAT ₪784, less ₪800 deductible → ₪4,342. No "?" chapter labels; no page errors.
- **#3** — `load` reads `window.storage` first, then `localStorage` (keys prefixed `magar-shikoum-piruk:`). `save` writes to both and returns whether either succeeded; if neither did, `App` shows a red, non-printing warning bar telling the user to export the report before leaving. Checked: (a) plain browser, no `window.storage`: the bill survives a reload; (b) artifact runtime: still saves to `window.storage`; (c) both stores failing: the warning appears. No page errors.
- **#9 (deductible exceeds damage)** — the claim total is now `max(0, works + VAT − deductible)`. When the deductible is larger, the spec tab and the printed report show ₪0 with the note "סכום הנזק (כולל מע"מ) נמוך מסכום ההשתתפות העצמית – לא קיימים תגמולי ביטוח לתשלום". Checked: ₪200 + VAT − ₪800 → 0 with note; 10 m² × ₪215 + VAT − ₪800 → ₪1,737, no note.
- **#4** — Short labels added for the 12 missing chapters (e.g. ייבוש ורטיבות, נזקי מים – גמרים, סיכוך גג). Related chapters added for the 5 water-damage chapters, following the water-loss sequence: drying → mould → walls / finishes → plumbing completions → replacement of damaged components. Links were also added so that every chapter is referred to by at least one other; 8 of these were added (3 new chapters, 3 water chapters, 2 original chapters that never had incoming links). The map now has 142 links (was 115), with no dangling or self-references. Checked: the page renders the new chips with no errors.
- **#7** — React 18.2.0 and ReactDOM 18.2.0 production builds (MIT, licence headers kept) are now embedded in the HTML instead of loaded from cdnjs. They are the npm-published builds, checked against the registry checksum. The file grows from ~394 KB to ~543 KB. Checked with the browser fully offline: the app renders, adds an item, keeps it across a reload and produces the report with no errors.
- **Fonts** — Heebo (SIL Open Font License 1.1) is embedded as five WOFF2 subsets (Hebrew, Latin, Latin-ext, math, symbols; ~95 KB, one variable-weight file each). The two Google Fonts requests are removed, as is Rubik, which was requested but never used. The file is now ~673 KB and makes no network requests. Checked offline: the interface renders in the embedded Heebo (previously it fell back to Liberation Serif), and the add → reload → report flow still works with no errors. The printed report keeps its Arial styling, as before.
- **#5** — New rows get their id from `newSpecId()`: `crypto.randomUUID()` where available, otherwise time + a running counter + a random suffix. On load, `dedupeSpecIds()` gives a fresh id to any saved row whose id is missing or duplicated, which repairs bills saved by earlier versions. Checked with both generators: two saved rows sharing an id → deleting one leaves the other; two rows created in the same instant → distinct ids. On the previous version the same test deleted both rows and gave both new rows the same id.
- **#6** — Removed the unused `const VAT = 0.18`; the header comment now reads "602 סעיפים, 42 פרקים". While doing so, the add-item form's VAT preview was found to use a fixed 18% (`× 1.18`). It now uses the project's VAT rate (`vatRate` passed from `App`). Checked: ₪200 item → preview ₪236 at 18%, ₪234 at 17%.
- **#8** — Below the totals table, the printed report now states "ההשתתפות העצמית מנוכה מסכום הנזק כולל מע\"מ." whenever a deductible is entered (hidden when it is ₪0). The calculation is unchanged. Checked in headless Chromium: deductible ₪800 and ₪100,000 → line shown; ₪0 → line hidden; no page errors.
- **VAT-registered insured (follow-up to #8)** — New project setting `vatRegistered` (checkbox under the project details, default off; projects saved earlier load as off). When on, the insured is treated as able to reclaim input VAT: VAT is not added, so the deductible comes off the amount before VAT and the claim is stated net of VAT. The spec tab, the printed report (header line, VAT row shown as "לא משולם", total labelled "ללא מע\"מ", the explanation line and the deductible-exceeds-loss note) and the add-item preview all follow the setting. Checked in headless Chromium with a ₪200 item: not registered, deductible ₪800 → ₪0 with note (as before); registered, ₪800 → ₪0, note reads "ללא מע\"מ"; registered, ₪100 → ₪100; registered, ₪0 → ₪200, the line reads only "…מחושבים ללא מע\"מ."; the setting survives a reload; no page errors.
