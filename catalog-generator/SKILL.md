---
name: catalog-generator
description: Use when generating HTML catalogs of employers, jobs, companies, or listings from JSON/CSV data. Use when user asks for a catalog, PDF-ready listing, employer directory, or anonymous job catalog with WhatsApp or contact buttons.
---

# Catalog Generator

## Overview

Generate self-contained, dark-theme HTML catalogs from structured data (JSON/CSV). Output is print-ready (PDF via browser print). Catalogs are anonymous by default — no branding, no contact data from source, apply buttons route to a broker via WhatsApp.

## When to Use

- User asks for a "catalog", "directory", "listing", or "PDF of employers/jobs"
- Need to turn structured JSON/CSV data into a presentable, printable document
- Anonymous distribution of job/employer data without revealing sources
- Any sector: factory, construction, agriculture, hospitality, etc.

## Config Block

Every catalog script starts with a CONFIG block. Customize per catalog:

```python
# ═══════════════════════════════════════════
# CONFIG — change these per catalog
# ═══════════════════════════════════════════
TITLE = "Factory & Manufacturing Jobs in Romania"
SUBTITLE = "Complete Employer Catalog"
CONTACT_NAME = "Yohan"
CONTACT_PHONE = "40723068733"        # no + prefix, for wa.me link
DATA_SOURCE_LABEL = "public data"    # never reveal actual source
INPUT_PATH = r'path/to/data.json'    # JSON with {employers:[...]} or CSV
OUTPUT_PATH = r'path/to/catalog.html'
COUNTRY = "Romania"

# Optional overrides
CURRENCY = "RON"
EUR_DIVISOR = 5                      # RON/EUR rough conversion
ACCENT_COLOR = "#f59e0b"             # amber default
```

## Design System (CSS Variables)

```css
:root {
  --bg: #08080d;
  --surface: #0f0f17;
  --surface-raised: #1a1a28;
  --border: #1e1e30;
  --text: #e8e8ec;
  --text-muted: #7e7e96;
  --text-dim: #4a4a62;
  --accent: #f59e0b;
  --green: #22c55e;
  --font: 'DM Sans', sans-serif;
  --mono: 'Space Mono', monospace;
}
```

Fonts loaded from Google Fonts. Noise texture overlay via SVG `feTurbulence`. Grid lines via CSS `background-image` on `body::after`. Print styles preserve dark background with `print-color-adjust: exact`.

## HTML Structure

```
Cover Page     → title, stats, WhatsApp Apply, contact info
TOC            → sector list with counts
Overview       → stats table, top regions
Sector Blocks  → grouped employer cards (page-break before each)
Footer         → contact, WhatsApp, data source note
```

Each section uses `<div class="page-break">` for PDF pagination.

## Employer Card Template

```python
def make_card(employer):
    company = employer['company']
    sector = employer['sector']
    jobs = employer['job_titles']
    county = employer['county']

    # WhatsApp deep link with pre-filled message
    wa_msg = f"Hi {CONTACT_NAME}, I'm interested in the {jobs} position at {company} ({county})."
    wa_url = f"https://wa.me/{CONTACT_PHONE}?text={urllib.parse.quote(wa_msg)}"

    return f'''<div class="emp-card">
      <div class="card-header">
        <div class="card-icon">{sector_icon(sector)}</div>
        <h4>{company}</h4>
        <span class="card-positions">{positions} positions</span>
      </div>
      <div class="card-jobs">🔧 {jobs}</div>
      <div class="card-salary">💰 {formatted_salary}</div>
      <div class="card-addr">📍 {location}</div>
      <div class="card-desc">{description}</div>
      <a href="{wa_url}" class="card-apply">
        <svg>...</svg> Apply Now
      </a>
    </div>'''
```

## Key Patterns

### Sector Icons
Map sector names to emoji. 28+ mappings. Default fallback: 🏭

```python
SECTOR_ICONS = {
    'Warehouse & logistics': '📦',
    'Transport & delivery': '🚛',
    'Factory & production': '🏭',
    'Construction': '🔨',
    'Food processing': '🥩',
    'Agriculture & farming': '🌾',
    # ... add per domain
}
```

### Salary Formatting
Parse salary strings, add EUR estimate:
```python
# "4050.00-7000.00 RON gross" → "4,050–7,000 RON gross (≈€810–€1,400)"
eur = int(ron_value / EUR_DIVISOR)
```

### Grouping & Sorting
- Group employers by `sector` field using `defaultdict(list)`
- Sort sectors by employer count (descending)
- Sort cards within sector by `positions` (descending)

### Windows UTF-8
Always add at script start:
```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')
```

## Anonymous Rules

1. **No domain names or branding** — title is generic ("Jobs in Romania")
2. **No employer contact data rendered** — no emails, phones, websites from source
3. **Data source = "public data"** — never mention ANOFM, TED, SEAP, registries
4. **Apply only via broker** — WhatsApp button to contact person
5. **No logos** — only the dark theme design system

## Adapting for New Sectors

1. Change CONFIG block (title, input path, contact)
2. Update `SECTOR_ICONS` dict for domain-relevant icons
3. Adjust salary parsing if currency differs
4. Swap county/region display mapping if not Romania
5. Modify card fields if data schema differs

## Reference Implementation

`D:\MEMORY\A2_SITE_DEPLOYER\FACTORYJOBS\OUTPUT\generate_employer_catalog.py` — 470 lines, generates 5.5MB HTML catalog of 2,809 Romanian factory employers.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forgetting `overwrite=1` in cPanel upload | Always include in multipart form |
| Unicode errors on Windows | Add `sys.stdout` UTF-8 wrapper |
| JSON is dict not list | Access `data['employers']` not `data[0]` |
| European number format in CSV | Handle `'347 720,00'` with regex before `float()` |
| WhatsApp link encoding | Use `urllib.parse.quote()` on message text |
| Branding leaks | Search output HTML for domain names before delivery |
