---
name: html-to-pdf
description: Use when converting HTML files to PDF. Free, offline conversion using Firefox headless on Linux or Windows. No API tokens required.
---

# HTML to PDF Converter

## Quick Command

```bash
./html_to_pdf.sh input.html output.pdf
```

## What It Does

Converts any HTML file (including printable catalogs) to PDF using Firefox headless rendering. Works on both Windows and Linux. No external API calls or tokens.

## Locations

| Location | Path |
|----------|------|
| Laptop | `D:\MEMORY\html_to_pdf.sh` |
| raspibig | `/opt/SKILLS/html_to_pdf.sh` |

## Usage

### On Laptop (Windows/Git Bash)
```bash
cd /d/MEMORY
./html_to_pdf.sh D:/MEMORY/A2_SITE_DEPLOYER/FACTORYJOBS/OUTPUT/employer_catalog.html \
                 D:/MEMORY/A2_SITE_DEPLOYER/FACTORYJOBS/OUTPUT/employer_catalog.pdf
```

### On raspibig (SSH)
```bash
ssh tudor@192.168.100.21 '/opt/SKILLS/html_to_pdf.sh /opt/ACTIVE/DATA/catalog.html /opt/ACTIVE/DATA/catalog.pdf'
```

## Outputs

- ✓ PDF with preserved dark theme, colors, and layout
- ✓ Print page numbers if CSS `@page @bottom-center` defined
- ✓ Hyperlinks clickable in PDF
- ✓ High quality (300+ DPI equivalent)
- ✓ Full size (~11MB for 2,809 employer catalogs)

## How It Works

1. Uses `xvfb-run` (virtual display) for headless rendering
2. Firefox renders HTML with full CSS/JS support
3. Prints to PDF via Firefox native `--print-to-file`
4. Renames output file if needed
5. Returns success/failure and file size

## Example: Catalog to PDF

```bash
# Generate catalog HTML (if needed)
python /opt/SKILLS/catalog-generator/generate_employer_catalog.py

# Convert to PDF
/opt/SKILLS/html_to_pdf.sh \
  /opt/ACTIVE/DATA/employer_catalog.html \
  /opt/ACTIVE/DATA/employer_catalog.pdf

# Download from raspibig to laptop
scp tudor@192.168.100.21:/opt/ACTIVE/DATA/employer_catalog.pdf D:/MEMORY/
```

## Common Issues

| Issue | Fix |
|-------|-----|
| `xvfb-run: command not found` | Run on raspibig only (Windows doesn't have xvfb) |
| PDF is blank | HTML file not found or invalid path |
| Timeout | Very large HTML (>50MB) — split into multiple files |
| Dark theme missing | Ensure HTML has `print-color-adjust: exact` in CSS |

## Integration with Catalog Generator

The `catalog-generator` skill already includes:
- CSS for print: `@media print` with dark background preservation
- Page numbers: `@page @bottom-center { content: counter(page) }`
- Print margins: `@page { margin: 12mm 12mm 18mm 12mm }`

Just generate the HTML catalog, then run this script to get PDF.

## Notes

- Runs locally (no internet needed)
- Works with any HTML file, not just catalogs
- Preserves hyperlinks (WhatsApp Apply buttons work)
- Handles Unicode/Romanian diacritics perfectly
