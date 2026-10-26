# MTG Grimoire

A zero-dependency, single-file browser toolkit for Magic: The Gathering deckbuilding and collection management, powered by the Scryfall & MTGJSON APIs. Enrich decklists with live prices and oracle text, analyze CSV collections in the Collection Codex, architect mana bases in the Land Station, diff precons, and export visual wanted lists to Excel or print-ready PDF.

[![Scryfall API](https://img.shields.io/badge/Powered%20by-Scryfall%20API-eb6f25)](https://scryfall.com/docs/api)
[![Tech](https://img.shields.io/badge/Stack-Vanilla%20HTML%2FCSS%2FJS-blue)]()
[![Deploy](https://img.shields.io/badge/Deployment-GitHub%20Pages-success)]()

---

## Features

### 1. Grimoire Enrichment
* **Batch Scryfall Lookups:** Queries card sets, collector numbers, or names using Scryfall's `/cards/collection` endpoint in optimized batches of 75 items.
* **Special Printings & Flavor Names Fallback:** Automatically resolves Universes Beyond, Secret Lair, and special printing skin names (e.g. *Black Panther's Claws* → *Hammer of Nazahn*, *Godzilla*, *Dracula* series). When Scryfall's bulk collection endpoint misses a flavor name, the engine executes a targeted single-card fallback via `/cards/named` to recover the canonical Oracle card identity, collector number, and market price.
* **Rich Metadata:** Formats entries with collector number, mana cost, card types, oracle rules text (fully supporting MDFC / split cards), and market pricing (USD/foil/etched).
* **Sorting Modes:** Sort generated outputs by original input order, card name, market price, converted mana cost (CMC), or card type.
* **Multi-File Upload & Export:** Select and upload multiple `.txt`, `.csv`, or `.dec` files at once to instantly merge them. Export or copy enriched lists with a single click.
* **Mobile-Responsive UI:** Fully fluid and touch-friendly interface for managing your collection on the go.

### 2. Text-to-Grimoire Extraction
* **Prose Scanning:** Extracts card names, quantities, and set codes embedded inside raw paragraphs, forum posts, or AI/LLM deck write-ups.
* **Regex Fallbacks & Header Skips:** Captures full standard entries (`1 Jet, Freedom Fighter (TLA) 229`), set-only lines (`1 Sol Ring (C19)`), basic lands, and loose card names without set identifiers, while intelligently ignoring conversational fluff and CSV header rows.
* **Dual Output Formats:** Output immediately as a sanitized plain decklist or pipe directly into Scryfall batch enrichment.

### 3. List Comparison (Bulk & Want List Intersection + Missing Cards)
* **Dual Output Lists (Overlapping & Missing):** Compares a want list / decklist (List A) against a binder or collection export (List B) and outputs two side-by-side lists: **Overlapping Cards (Found in Bulk)** (capped to available quantities) and **Missing Cards (Not in Bulk / Shortfall)**, each with Copy and `.TXT` Download buttons.
* **Robust Multi-Format & Multi-Binder CSV Parsing:** Recognizes standard text lists, `.dec` files, MTG Arena exports, and native CSV exports from **ManaBox** (both single-binder exports starting with `Name,Set code,...` and full multi-binder collection exports starting with `Binder Name,Binder Type,Name,...`), **Moxfield**, and **Deckbox**.
* **Smart MDFC & Flavor Name Matching:** Matches front-face split/MDFC names (e.g. `Sink into Stupor` ↔ `Sink into Stupor // Soporific Springs`) as well as Universes Beyond / Secret Lair flavor names resolved via Scryfall (e.g. `Black Panther's Claws` ↔ `Hammer of Nazahn`).
* **Live Format Switcher & Value Calculation:** Switch both output lists live between *With Price ($)*, *Simple Decklist (Qty + Name)*, and *Scryfall Enriched (Full Oracle)*, while tracking both Overlap Value and Missing Estimated Cost.

### 4. Diff Precon (Upgrade Tracker)
* **Precon Upgrade Analysis:** Paste your modified decklist and instantly compare it against the original preconstructed deck to see exactly which cards you cut and which ones you added.
* **Live MTGJSON Integration:** Search and fetch the official decklist for every Commander, Brawl, and Challenger precon ever printed using a native, searchable dropdown powered by MTGJSON—no third-party proxies or backend required.
* **Set- & Skin-Agnostic Matching:** Resolves cards via Scryfall (including Secret Lair / Universes Beyond flavor names) and ignores set codes and collector numbers during comparison, so upgrading a basic land or swapping a card's printing/skin won't falsely flag as a "cut" and "addition."
* **Scryfall-Enriched Diff Export (Clipboard & `.TXT`):** Automatically enriches every card in the modified deck, cuts, and additions with Scryfall prices, mana costs, type lines, and oracle text, and formats them into a unified plaintext report (`modified deck:`, `cards cut:`, `cards added:`) ready to copy to the clipboard or download as `Grimoire_Diff_Enriched.txt`. Also calculates total modified deck value and added upgrades cost.

### 5. Wanted List & What's Missing (.xlsx & PDF)
* **What's Missing Calculator:** Paste a list of cards you want (e.g. a deck you are building) and optionally paste a list of cards you already own. The app automatically subtracts your owned cards and calculates exactly what you still need to acquire.
* **Visual Shopping List:** Instantly preview your missing cards in a visual grid with direct Scryfall card links.
* **Interactive Card Deletion:** Remove individual cards directly from the generated preview grid using the `×` button to fine-tune your list prior to generating exports.
* **Copy Plaintext Names:** One-click copy of missing card names as plaintext without quantities or prices, perfect for pasting into trade forums or card stores.
* **Direct Image Copying:** Copy a compiled grid of card images directly to your OS clipboard to paste into Discord, Notion, or MS Word. 
* **Native Excel Export:** Generates a zero-dependency `.xlsx` file entirely in the browser. The spreadsheet includes embedded physical card art (dynamically sized), quantities, Scryfall links, and interactive Yes/No dropdowns to track your shopping progress.
* **Printable PDF:** Generates a print-ready PDF in the browser with 3×3 cards per page at real card size (63×88 mm), card names above each image, and a plain white background to save ink. Supports A4 and US Letter (Letter scales cards down slightly to fit). Scryfall JPEGs are embedded as-is, so they keep their full quality.

### 6. Collection Codex (CSV Ingestion, Commander Identity Filtering & Export)
* **ManaBox / Moxfield / Deckbox CSV Parsing:** Ingests complete collection backups and tracks exact printings using Scryfall IDs, collector numbers, quantities, foil statuses, and purchase prices.
* **Commander Color Identity & Custom Color Combination Filtering:** Filter your collection using individual W/U/B/R/G/C pips or quick Guild/Shard/Wedge presets across 4 distinct matching modes:
  * **Commander Legal (`⊆`):** Shows all cards legal in a Commander deck of the selected colors—automatically including colorless artifacts, colorless utility lands, and on-color lands/spells while excluding off-color cards (e.g. selecting Boros `W/R` includes White, Red, Boros, Colorless cards, and legal lands).
  * **Commander Colored Only (`⊆`):** Same subset legality as Commander mode, but excludes colorless cards unless `C` is explicitly toggled.
  * **Exact Color Combination (`=`):** Returns only cards whose color identity matches the exact selected color combination.
  * **Contains Any Selected Color (`∩`):** Returns cards containing at least one of the selected colors.
* **Interactive Analytics & Multi-Key Sorting:** Generates real-time Color Identity pie donuts, top sets volume histograms, non-land mana curves, and "The Vault" (top 5 most valuable cards in the active filter). Sort in both Table and Grid views by Total Value, Unit Price, Commander Color Identity (`WUBRG → Colorless → Lands`), Card Name, Set Code, Collector Number, Mana Value, or Quantity.
* **3-Format Collection Export (Copy & Download):** Export your currently filtered and sorted collection view at any time in three formats:
  * **Standard `.TXT`:** `Quantity Name (SET) CollectorNumber` (e.g. `1 Forlorn Flats (OTJ) 258`)
  * **Spreadsheet `.CSV`:** ManaBox-compatible CSV enriched with Color Identity, Type Line, Mana Value, and live USD pricing.
  * **Scryfall-Enriched `.TXT`:** Full Grimoire oracle output (`Quantity Name (SET) No. - $Price - Mana Cost - Type Line - Oracle Text`).

### 7. Land Station (Commander Land Base Explorer)
* **Targeted Land Base Generator:** Dynamic Scryfall questionnaire tailored for Commander deck building with golden attire styling.
* **Color Identity Mapping:** Select individual mana colors (W, U, B, R, G, C) or choose from standard Guild, Shard, and Wedge presets, mapped directly to Scryfall's `ci<=` syntax.
* **Color Match Mode (Commander Legality vs. Strict Match):** Toggle between searching *Any Selected Colors* (allows 2-color duals, triomes, and rainbow lands legal in the identity) and *Must Produce ALL Selected* (`produces>=`), which returns only lands capable of tapping for all selected colors simultaneously (e.g. 5-color rainbow lands or Esper tri-lands, completely excluding 2-color duals).
* **Speed & ETB Condition Toggles:** Filter by Always Untapped (painlands, filterlands, horizons, duals), Conditional Untapped (shocklands, fastlands, checklands, slowlands, bondlands), and Always Tapped (triomes, bouncelands, scrylands). When searching 3+ colors in strict mode, ETB clauses dynamically adapt to prevent cycle collisions.
* **Cycle-Specific Overrides:** Checkbox controls for individual land cycles (Fetchlands, Shocklands, Painlands, etc.) with smart on-color basic land type matching for fetches.
* **Budget & Live In-Browser Filtering:** Pre-filter with `usd<1`, `usd<5`, `usd<10`, or `usd<20`, then fine-tune results post-fetch with a client-side max price slider, text search, speed selector, sort dropdown, and a live "Produce All Selected" checkbox.
* **Seamless Export:** One-click "+Want" integration with Tab 5 (Wanted List), clipboard decklist copying, and live Scryfall query generation.

### 8. Resilient Networking & Debugging
* **IndexedDB Multi-Alias Caching:** Fast 7-day client-side cache storing cards under canonical name, flavor/alternate names, set/collector numbers, and UUIDs.
* **Rate-Limit Safe:** Automatic delay between batches and exponential backoff retry on HTTP 429 or 5xx responses.
* **Session Logs:** Downloadable in-memory operation logs (`Grimoire_Logs.txt`) capturing batch requests, HTTP status codes, resolution fallbacks, and unparsed lines.

---

## Supported Input Formats

The parser automatically detects and supports standard MTG formats, delimited lines, and various collection manager exports:

```text
# Standard format with set code and collector number
1 Kitsune, Dragon's Daughter (TMT) 41

# Set code without collector number
1 Black Panther's Claws (MSC)

# Basic lands
12 Plains

# Split / MDFC Cards
1 Woodwork Prodigy // Soul Tether (FRA) 165

# Alternate / Universes Beyond / Secret Lair flavor names
1 Black Panther's Claws
1 Black Panther's Claws [Hammer of Nazahn]

# Loose card names
1 Sol Ring

# Embedded prose
"The deck relies on 1 Jet, Freedom Fighter (TLA) 229 to win."

# Native CSV Exports (ManaBox, Moxfield, Deckbox)
Name,Set code,Set name,Collector number,Foil,Rarity,Quantity,...
Extinguisher Battleship,EOE,Edge of Eternities,242,normal,rare,1,...
```
