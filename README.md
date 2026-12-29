# MTG Grimoire

A zero-dependency, single-file browser workbench for Magic: The Gathering deckbuilding and collection management (`deck-enricher-batch.html`), powered directly by the Scryfall & MTGJSON APIs. Enrich decklists with live USD/EUR pricing, mana curves, Commander deck audits, and auto-generated token lists; inspect CSV collections in the Collection Codex; build Commander mana bases in the Land Station; diff official precons; export visual shopping or proxy sheets to Excel (`.xlsx`) and print-ready PDF; track multi-deck card swaps in the Upgrade Queue; and test physical shuffling physics & randomness in the Shuffle Lab.

[![Scryfall API](https://img.shields.io/badge/Powered%20by-Scryfall%20API-eb6f25)](https://scryfall.com/docs/api)
[![MTGJSON](https://img.shields.io/badge/Precons-MTGJSON-c82829)](https://mtgjson.com)
[![Tech](https://img.shields.io/badge/Stack-Vanilla%20HTML%2FCSS%2FJS-0e68ab)]()
[![Deploy](https://img.shields.io/badge/Deployment-GitHub%20Pages-0b7242)]()

---

## Quick Start & Privacy

* **Zero Setup & Zero Page-Load Tracking:** Open `deck-enricher-batch.html` directly in any modern browser or host it on GitHub Pages—no build step, backend, cookies, analytics, or external font/JS CDN requests on initial page load.
* **Local-First Storage:** Your decklists, CSVs, Saved Local Collection, Upgrade Queue projects, and cached MTGJSON precon index stay strictly in your browser's **IndexedDB (`GrimoireCache` v2)** and `localStorage`. Card metadata is queried directly from `api.scryfall.com`, and official precon decks are fetched on demand from `mtgjson.com` only when you click a lookup or **Browse Precons** action.
* **Archival WUBRG Design System:** Persistent left sidebar with collapsible mobile drawer, single-hue OKLCH color tokens, alpha borders, and a **Plains (Light)** / **Swamp (Dark)** switcher (saved in `localStorage`, or forced via `?theme=light` / `?theme=dark`).
* **Global USD / EUR Currency Switcher:** Switch between **USD (`$`)** and **EUR (`€`)** in the sidebar footer (persisted in `localStorage`). Instantly updates pricing across Enrich, Extract, Compare, Diff Precon, Codex, Land Station (including `usd<` / `eur<` query syntax), and Upgrade Queue with zero extra API requests.
* **Keyboard & Hash Navigation:** Jump directly between all 9 tools with `Alt + 1` through `Alt + 9` or URL hashes (`#enrich`, `#extract`, `#compare`, `#diff`, `#wanted`, `#codex`, `#lands`, `#upgrades`, `#shuffle`).

---

## Tools

### 1. Enrich Grimoire (`Alt+1` · `#enrich`)
* **Batch Scryfall Lookups:** Queries sets, collector numbers, UUIDs, or card names via `/cards/collection` in batches of 75 cards, backed by a 7-day IndexedDB cache.
* **Flavor Name & Special Printing Fallback:** Automatically resolves Universes Beyond and Secret Lair skin names (e.g., *Black Panther's Claws* → *Hammer of Nazahn*) via `/cards/named` and `/cards/search` fallbacks.
* **Rich Output & Sorting:** Appends set/collector numbers, USD/EUR pricing, mana costs, type lines, and full Oracle rules text (including MDFC/split cards). Sort by original order (preserving blank lines in place), name, price, mana value, or type (omitting blank lines).
* **Mana Curve & Commander Deck Audit:** Renders a visual non-land **Mana Curve** plus a **Commander Deck Audit** strip showing card type breakdowns (Lands, Creatures, Artifacts, Enchantments, Instants, Sorceries, Planeswalkers, Battles) and Commander legality alerts (flagging banned or illegal cards).
* **Auto Token List Generator:** Inspects `all_parts` for token components, displays a **Tokens Needed (N)** strip with batch-fetched token art previews, and sends tokens straight to **Wanted List / Print PDF** in one click.

### 2. Extract from Text (`Alt+2` · `#extract`)
* **Prose & Multi-CSV Scanner:** Extracts clean card references from articles, primers, chat notes, or multiple merged `.txt`/`.csv`/`.dec` files while ignoring surrounding prose and category headers.
* **Dual Output Modes:** Export immediately as a clean plain decklist or enrich via Scryfall with live USD/EUR pricing and multi-mode sorting.

### 3. Compare Lists (`Alt+3` · `#compare`)
* **Overlap vs. Shortfall:** Intersects a want list (List A) against a binder or collection export (List B) into **Overlapping (Found in Bulk)** and **Missing (Shortfall)** with live USD/EUR totals.
* **Bidirectional Flavor-Name & MDFC Matching:** Resolves both List A and unmatched List B entries via Scryfall (leveraging IndexedDB cache) so Universes Beyond / Secret Lair skins and split/MDFC names match by canonical Oracle name and `oracle_id` in either direction.
* **Saved Collection & Cross-Tab Pipelines:** Load your **Saved Local Collection** into List B in one click, switch output formats (*With Price*, *Simple Decklist*, *Scryfall Enriched*), and push shortfalls directly via **Send → Wanted**.

### 4. Diff Precon (`Alt+4` · `#diff`)
* **Upgrade Tracker:** Compares your modified deck against any stock precon to show exact cuts, additions, total deck value, and upgrade cost in USD or EUR.
* **Instant Searchable MTGJSON Precon Picker:** Search official Commander, Brawl, Challenger, and Duel decks by name, set code, year, or deck-type filter pills (cached locally in IndexedDB for 7 days), and optionally click **Track in Upgrade Queue →** to start an upgrade plan in one click.
* **Printing-Agnostic Matching & Audit:** Aggregates by canonical Oracle name so swapping printings or skins never produces false diffs, displays a **Commander Deck Audit** strip for the modified deck with a one-click **Send → Shuffle Lab** button, and includes **Send Added → Wanted** plus unified enriched `.TXT` export (`modified deck:`, `cards cut:`, `cards added:`).

### 5. Wanted List (`Alt+5` · `#wanted`)
* **Canonical Owned Subtraction & Cost Estimate:** Paste cards you need alongside an optional owned/binder list (or click **Use Saved Collection**). Both lists are resolved via Scryfall before subtracting quantities by canonical `oracle_id` / Oracle name, displaying a live **Est. Total** in USD or EUR.
* **Interactive Visual Grid & Clipboard Tools:** Preview cards with Scryfall links, remove individual entries with `×`, and copy `Qty + Name` text, Scryfall links, or compiled PNG card art grids (arts only or arts + names) directly to the OS clipboard.
* **Zero-Dependency `.xlsx` Export:** Generates a native Excel workbook in-browser with embedded card art, quantities, Scryfall hyperlinks, and Yes/No *Bought* dropdowns.
* **Dual-Mode Print-Ready PDF Export (A4 & Letter):** Embeds Scryfall JPEGs losslessly via `/DCTDecode` in two selectable modes:
  * **Shopping Sheet (default):** 1 copy per unique card in a 3×3 grid with quantity & name headers above each card.
  * **Playtest / Proxy Sheet:** Expands card quantities into individual copies at true `63×88 mm` dimensions with zero gap, no text headers, and subtle light-gray corner cut marks at grid intersections (for personal, non-commercial playtesting only).

### 6. Collection Codex (`Alt+6` · `#codex`)
* **Drag-and-Drop CSV Ingestion:** Drop or paste ManaBox (single-binder or multi-binder), Moxfield, or Deckbox collection exports with exact Scryfall ID, foil, set, and collector number tracking.
* **Saved Local Collection:** Click **Save as My Collection** to persist your collection in IndexedDB for instant one-click reload in Codex (**Open Saved Collection** / **Remove Saved**) and reuse across **Compare (List B)**, **Wanted List (Owned)**, and **Land Station** (`Owned` badges & **Hide Owned** filter).
* **Commander Color Identity Filtering:** Filter by `W`/`U`/`B`/`R`/`G`/`C` pips or Guild/Shard/Wedge presets across 4 modes (*Commander Legal*, *Commander Colored Only*, *Exact Combination*, *Contains Any*).
* **Live Analytics, Table & Grid Views:** Real-time WUBRG identity donut, top sets histogram, non-land mana curve, **The Vault** (top 5 cards by market price), viewport-clamped hover previews, and multi-column sorting.
* **Export & Cross-Tab Pipelines:** Copy or download the filtered view as `.TXT`, ManaBox-compatible `.CSV` (in USD or EUR), or Scryfall-enriched `.TXT`, or pipe directly via **Send → Compare (List B)** and **Send → Enrich**.

### 7. Land Station (`Alt+7` · `#lands`)
* **Commander Mana Base Builder:** Dynamic Scryfall query generator with a WUBRG identity stripe, individual color toggles, and Guild/Shard/Wedge/5-Color/Colorless presets.
* **Commander Legality vs. Strict Production:** Toggle between *Any Selected Colors* (`ci<=`) and *Must Produce ALL Selected* (`produces>=`).
* **Speed Tiers & 18 Land Cycles:** Filter by Always Untapped (`painland`, `filterland`, `horizon`, `dual`, `vergeland`, `pathway`), Conditional Untapped (`shockland`, `fastland`, `checkland`, `slowland`, `bondland`), and Always Tapped (`triome`, `bounceland`, `scryland`, `surveilland`), or pinpoint any of **18 specific cycles** including **Verge Lands** and **Snow Duals** with on-color fetch matching.
* **Budget, Collection Awareness & Pagination Safeguards:** Cap Scryfall queries in active currency (`usd<` or `eur<`), refine live with a max-price slider, search box, Fetchable toggle, and **Hide Owned** filter (with `Owned` badges from your Saved Local Collection). Displays a clear truncation banner with a direct Scryfall link whenever results exceed the 3-page (~525-card) API fetch cap.

### 8. Upgrade Queue (`Alt+8` · `#upgrades`)
* **Multi-Deck Swap Ledger:** Manage separate upgrade queues per deck with **New Deck**, **Rename**, and **Delete** controls, all auto-saved locally in IndexedDB (`GrimoireCache` v2 `projects` store).
* **Collapsible `[DECKLIST]` & Autocomplete:** Edit or upload your active decklist with a live card count badge; the **Cut Card** field autocompletes directly from cards currently in your deck.
* **Paired Swaps & Unpaired Candidates:**
  * Enter both **Cut** and **Add** to create a **Paired Swap**, or enter only one (or use **Bulk Paste**) to populate **Unpaired Adds** and **Unpaired Cuts**, then merge any pair in one click.
  * Track each swap through `PLANNED` → `ORDERED` → `ARRIVED` → `APPLIED` with editable notes, Scryfall hover previews, and live USD/EUR price deltas (`+$X.XX` / `-$X.XX`).
  * Clicking **Apply Swap** automatically removes/decrements the Cut card and inserts/increments the Add card in `[DECKLIST]` with an **Undo Apply** rollback action.
* **Cross-Tab Integration:** Push `PLANNED` (or `PLANNED + ORDERED`) Add cards straight to **Wanted List**, or send the active decklist straight to **Enrich**.
* **Portable `.grimoire.txt` Export & Import:** Copy, download, bundle all decks, or import single/multi-deck human-readable `.grimoire.txt` plans across devices, Discord, or AI chats:

```text
=== GRIMOIRE UPGRADE PLAN v1 ===
Deck: Deck Name
Updated: YYYY-MM-DD

[SWAPS]
- [PLANNED] 1 Cut Card -> 1 Add Card | Note: Optional reason
- [ORDERED] 1 Cut Card -> 1 Add Card | Note: Optional reason
- [ARRIVED] 1 Cut Card -> 1 Add Card | Note: Optional reason
- [APPLIED] 1 Cut Card -> 1 Add Card | Note: Optional reason

[UNPAIRED ADDS]
- [PLANNED] 1 Add Card | Note: Optional reason

[UNPAIRED CUTS]
- [PLANNED] 1 Cut Card | Note: Optional reason

[DECKLIST]
1 Card Name
```

### 9. Shuffle Lab (`Alt+9` · `#shuffle`)
* **Cross-Tab Deck Import & Presets:** Send resolved decks straight from **Enrich**, **Diff Precon** (directly from the Commander Deck Audit strip), or **Upgrade Queue** into Shuffle Lab (automatically checking IndexedDB for cached card types, with optional 1- or 2-commander exclusion and one-click Scryfall type resolution), or configure synthetic decks using presets (Commander 98/99, 60-Card Constructed, 40-Card Limited, Standard 52-Card, Custom) with editable card-type counts and starting orders (*Type Blocks*, *Type + A–Z*, *Manual Mana Weave*, *Perfect Alternating*, *Pre-Randomized*).
* **9 Physical Shuffling Engines & Realism Controls:** Simulate Standard Riffle/Mash (Gilbert-Shannon-Reeds), Quarter-Mash Cross (`1a+2b`, `1b+2a`), Quarter-Mash Parallel (`1a+2a`, `1b+2b`), Pile Shuffle (`2`–`12` piles, sequential/reverse/random pickup), Overhand (`3`–`15` card packets), Deck Cut (random 25%–75% or fixed %), Strip/Hindu, Perfect Faro (Out/In), and Smoosh/Wash—with **Clumpiness / Imperfection** (`0%`–`100%`) and **Split Variance** sliders persisted in `localStorage`.
* **Custom Routine Builder & A/B Comparison:** Compose ordered routines with repeat loops, load classic presets, copy/import Routine JSON, and compare **Routine A** vs. **Routine B** side by side.
* **Live 60 FPS Canvas Stage, Deck DNA & London Mulligan:** Watch card-by-card splits, 4-packet quarter-mash pairing arcs, pile deals, cuts, and swirls (`0.5x`–`10x` + `Instant`); inspect the interactive **Deck DNA Barcode** with per-card tooltips; and test sample opening hands with **Draw Next** and **London Mulligan** (`7 → 6 → 5...`).
* **Randomness Analytics & Non-Blocking Monte Carlo Lab:** Run `100`–`5,000` chunked trials measuring Verdict (`Stacked`, `Artificially Weaved (Illegal)`, `Partially Mixed`, `Tournament Random`), Adjacent Land Pairs vs. $L(L-1)/N$, Longest Streaks, Bayer-Diaconis Rising Sequences, Wald-Wolfowitz Runs Z-Score, Positional Displacement, cut-invariant Shannon Entropy, and Opening 7-Card Hand probabilities—visualized with 3 interactive `<canvas>` charts (**Convergence Line Chart**, **Opening Hand Histogram vs. Exact Hypergeometric**, and **Start-vs-End Position Heatmap**).

---

## Caching, Resilience & Diagnostics

* **7-Day IndexedDB Cache:** Caches fetched cards locally under canonical name, flavor name, set/collector number, and Scryfall UUID. On page load, if cached records exist, the **Clear Cache** button is revealed immediately in the masthead.
* **Rate-Limit Protection:** Politeness delays between Scryfall requests plus automatic exponential backoff on HTTP `429` and `5xx` responses.
* **Session Logs:** Downloadable `Grimoire_Logs.txt` capturing batch payloads, HTTP responses, fallback resolutions, and unparsed lines.

---

## Supported Input Formats

```text
# Standard format with set code and collector number
1 Kitsune, Dragon's Daughter (TMT) 41

# Set code without collector number
1 Black Panther's Claws (MSC)

# Basic lands
12 Plains

# Split / MDFC cards
1 Woodwork Prodigy // Soul Tether (FRA) 165

# Universes Beyond / Secret Lair flavor names
1 Black Panther's Claws
1 Black Panther's Claws [Hammer of Nazahn]

# Loose card names (including quoted names)
1 Kongming, "Sleeping Dragon"
1 Sol Ring

# Embedded prose
"The deck relies on 1 Jet, Freedom Fighter (TLA) 229 to win."

# Native CSV Exports (ManaBox Single/Multi-Binder, Moxfield, Deckbox)
Name,Set code,Set name,Collector number,Foil,Rarity,Quantity,...
Extinguisher Battleship,EOE,Edge of Eternities,242,normal,rare,1,...
```

---

## Legal, Attribution & License

* **Wizards of the Coast Fan Content Policy:** Grimoire is unofficial Fan Content permitted under the [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.
* **Data Attribution:** Card metadata, pricing, and imagery are fetched directly from [Scryfall](https://scryfall.com/docs/api); official preconstructed decklists are fetched on demand from [MTGJSON](https://mtgjson.com).
* **Privacy:** Grimoire sets zero cookies, runs zero analytics, and makes zero third-party network requests on page load. All user data stays locally in your browser (`localStorage` / `IndexedDB`). When hosted on GitHub Pages, standard web server access logs are governed by the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
* **License:** Released under the [MIT License](LICENSE) — provided "as is", without warranty of any kind.
