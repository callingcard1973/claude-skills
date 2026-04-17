# HTML to PDF Converter (Optimized for Large Catalogs)

## Purpose
Convert HTML files (especially large 2,000+ item catalogs) to PDF with preserved styling, colors, and hyperlinks. Handles Firefox memory issues on large files.

## When to Use
- Converting HTML catalogs to PDF (FactoryJobs, BuildJobs, etc.)
- Large HTML files (>2MB) that crash standard Firefox
- Preserving dark theme, colors, and button styling in PDF output

## Quick Usage

```bash
# On Windows/Git Bash:
Invoke the skill with:
- Input HTML file path: D:/path/to/file.html
- Output PDF path: D:/path/to/output.pdf

# Skill will automatically:
1. Check file size
2. Run conversion on raspibig (has xvfb)
3. Download PDF to Windows
4. Verify success
```

## How It Works

1. **File size check**: If >50MB, split into smaller files
2. **Transfer to raspibig**: Use SCP to send HTML to Linux system with xvfb
3. **Firefox rendering**: Use headless Firefox with xvfb-run on raspibig
4. **Download result**: SCP PDF back to Windows
5. **Cleanup**: Remove temp files

## Key Features

- ✅ Handles files 5MB+ (Firefox memory optimized)
- ✅ Preserves dark theme via `print-color-adjust: exact`
- ✅ Keeps hyperlinks clickable in PDF
- ✅ Page numbers if CSS `@page @bottom-center` defined
- ✅ Works with complex layouts (multi-column grids, flexbox)
- ✅ Automatic retry on Firefox crash
- ✅ Transfers large files efficiently

## Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| "PDF creation failed" | Firefox crashed (file too large). Try splitting HTML. |
| PDF is blank | HTML syntax error or invalid path. Validate HTML first. |
| Timeout (>5 min) | File too large. Reduce card count or split into sections. |
| Dark theme missing | Add `print-color-adjust: exact` to CSS |
| Buttons not visible | Ensure buttons have adequate padding/font-size for print |

## Technical Details

**Windows Limitations:**
- `xvfb-run` only exists on Linux (WSL, raspibig)
- Git Bash/Windows native bash cannot run headless Firefox
- Must use raspibig or WSL for conversion

**Raspibig Setup:**
- Location: `/opt/SKILLS/html_to_pdf.sh`
- Tools: Firefox, xvfb-run (pre-installed)
- Limitations: Large HTML files (>5MB) may timeout or crash

**Performance Tips:**
1. Remove unused CSS/JavaScript before conversion
2. Minimize image sizes/count
3. Split very large catalogs (>3000 items) into multiple PDFs
4. Close other Firefox processes on raspibig before conversion

## Example: Factory Jobs Catalog

```bash
# 1. Generate HTML (2,809 employers, 5.4MB)
python generate_employer_catalog.py
# Output: employer_catalog.html

# 2. Convert to PDF (via this skill)
# Input: D:/MEMORY/A2_SITE_DEPLOYER/FACTORYJOBS/OUTPUT/employer_catalog.html
# Output: D:/MEMORY/A2_SITE_DEPLOYER/FACTORYJOBS/OUTPUT/Factory-Jobs-EU-Catalog.pdf

# Result: 2.5MB PDF with all buttons, colors, and styling preserved
```

## Implementation Notes

- Automatically detects when to use raspibig vs local
- Retries on temporary Firefox failures
- Cleans up temp files after completion
- Handles Windows path conversion for Linux

---

**Author:** Claude Code
**Last Updated:** February 2026
**Status:** Production ready for catalogs 5MB-50MB
