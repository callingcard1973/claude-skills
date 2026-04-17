---
name: anofm-phone-catalog
description: Use when generating job catalogs from ANOFM phone campaign data, building dark-theme HTML catalogs from anofm_phones_*.csv files, or creating per-agent catalog variants (Tudor, Yohan, etc.) with community hub pages, translated job titles, and custom apply buttons.
---

# ANOFM Phone Campaign Catalog Generator

## Overview

Generates anonymous, dark-theme, print-ready HTML catalogs from ANOFM employer/phone CSVs. Employer names hidden. Romanian job titles translated to English. Each catalog variant has its own agent config, apply URL, and optional community hub page.

## Project Locations

| Resource | Path |
|----------|------|
| Input CSV (daily) | `/opt/ACTIVE/PHONE_CAMPAIGN/anofm_phones_YYYYMMDD.csv` |
| Extraction script | `D:\MEMORY\PHONE CAMPAIGN\CODE\extract_anofm_phones.py` |
| Catalog — Yohan | `D:\MEMORY\PHONE CAMPAIGN\CODE\generate_catalog.py` |
| Catalog — Tudor | `D:\MEMORY\PHONE CAMPAIGN\CODE\generate_catalog_tudor.py` |
| Output — Yohan | `D:\MEMORY\PHONE CAMPAIGN\CATALOGS\YOHAN\` |
| Output — Tudor | `D:\MEMORY\PHONE CAMPAIGN\CATALOGS\TUDOR\` |
| Cron (raspibig) | `30 13 * * *` runs extract_anofm_phones.py |

## Data Pipeline

```
ANOFM scraper (3×/day raspibig)
  → /opt/ACTIVE/SCRAPERS/.../anofm_jobs_YYYYMMDD_HHMMSS.csv
  → extract_anofm_phones.py (cron 13:30) deduplicates by CUI/name,
    normalizes phones to +40XXXXXXXXX E.164
  → /opt/ACTIVE/PHONE_CAMPAIGN/anofm_phones_YYYYMMDD.csv
  → SCP to DATA/ → generate_catalog_*.py → CATALOGS/AGENT/
```

Grab latest:
```bash
scp tudor@192.168.100.21:/opt/ACTIVE/PHONE_CAMPAIGN/anofm_phones_$(date +%Y%m%d).csv "D:/MEMORY/PHONE CAMPAIGN/DATA/"
```

## CONFIG Block (per catalog variant)

```python
TITLE       = "Jobs in Romania"
SUBTITLE    = "Labor Market Catalog · April 2026"   # never auto-generate month
APPLY_URL   = "https://interjob.ro/apply.html"       # Tudor
# or for Yohan: WhatsApp bridge wa.me/40723068733
CONTACT_NAME  = "Yohan"
CONTACT_PHONE = "40723068733"   # no +, for wa.me link
INPUT_PATH  = r"D:\MEMORY\PHONE CAMPAIGN\DATA\anofm_phones_YYYYMMDD_v3.csv"
OUTPUT_PATH = r"D:\MEMORY\PHONE CAMPAIGN\CATALOGS\TUDOR\jobs_catalog_april_tudor.html"
```

## Design System (CSS variables)

```css
--bg:#07070e; --s0:#0c0c18; --s1:#131320; --s2:#1c1c2e;
--border:#22223a; --text:#eaeaf0; --muted:#6b6b8a;
--accent:#f59e0b; --blue:#3b82f6; --green:#22c55e; --purple:#a855f7;
```
Fonts: `DM Sans` (body) + `Space Mono` (mono/badges). Grid lines via `background-image` on body. Gradient title via `-webkit-background-clip:text`. Print: `print-color-adjust:exact`.

## Page Structure

```
Cover → Community Hub (optional) → TOC → Sector blocks → Footer
```

Each section: `<div class="page-break">` for PDF pagination.

## Community Hub (Tudor only)

3 cards with colored top bar (3px gradient):
- **Telegram** `t.me/jobsinro` — blue top bar (`#2AABEE`)
- **WhatsApp** English Jobs in Romania group — green top bar (`#25D366`)
- **Facebook** Expats in Romania group — blue top bar (`#1877F2`)

Links:
```python
TELEGRAM = "https://t.me/jobsinro"
WA_GROUP  = "https://chat.whatsapp.com/DvnchNG3vYBLnLuqY3DW9K"
FB_GROUP  = "https://www.facebook.com/groups/expatsinromania"
```

## Anonymous Rules

1. No employer names shown — cards show city + jobs only
2. No emails, phones, websites from source
3. Data source label: `"public labor market data"` — never say ANOFM
4. Apply button → broker URL or WhatsApp only

## Apply Button

- **Tudor**: `<a href="{APPLY_URL}">Apply Now →</a>` → `interjob.ro/apply.html`
- **Yohan**: `<a href="https://wa.me/{CONTACT_PHONE}?text=...">💬 Apply Now</a>`

## Sector Translation

```python
SECTOR_MAP = {
    "Construcții / Instalații": "Construction & Installation",
    "Producție / Logistică": "Production & Logistics",
    "RESTAURANTE": "Restaurants & Food Service",
    "Turism / Alimentație": "Tourism & Hospitality",
    "Servicii transport / curierat": "Transport & Courier",
    # ... (full map in generate_catalog_tudor.py)
}
```

Job titles: TRANSLATIONS dict (60+ entries) in both scripts. Fallback: `title.title()`.

## Phone Normalization (extract_anofm_phones.py)

```python
# Romanian E.164 rules:
# 07XXXXXXXX (10 digits, leading 0) → +407XXXXXXX
# 9 digits no leading 0             → +409 digits
# already +40XXXXXXXXX (12 chars)   → keep
# foreign (+33, +39, etc.)          → skip (return "")
# short <9 digits                   → skip
```

## Stats (April 2026)

- 77 CSV files · 32 days · **8,311 unique companies**
- **8,103 valid +40 phones** · 32 sectors
- Top sectors: Construction 1,461 · Production 1,065 · Restaurants 672

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Month hardcoded | Keep `"April 2026"` literal — don't use `date.today().strftime('%B %Y')` |
| "Official" in subtitle | Forbidden — just "Labor Market Catalog" |
| Employer name visible | Cards show city + jobs only, never company_name |
| "Send Candidates" button | Yohan = "💬 Apply Now", Tudor = "Apply Now →" |
| ANOFM mentioned in HTML | Search output for "anofm" before delivery |
| Wrong output path | Yohan → `CATALOGS/YOHAN/`, Tudor → `CATALOGS/TUDOR/` |
