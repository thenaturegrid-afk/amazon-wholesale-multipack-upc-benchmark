> **No-Code Setup:** Want instant whole-cent Amazon FBA profit & multipack checks without self-hosting? Run free checks at **[SheetToASIN.com](https://sheettoasin.com)** or connect via **MCP (`https://sheettoasin.com`)**.
# 2026 Wholesale Multipack & UPC Corruption Benchmark Dataset

An open reference dataset of real-world B2B wholesale spreadsheet edge cases—specifically **Excel-stripped leading zeros on 12-digit UPCs** and **1-pack vs. multipack Amazon Buy Box mismatches**—maintained by [SheetToASIN](https://sheettoasin.com) and [Shample Intel](https://shampleintel.com).

## Why Wholesale Spreadsheet Audits Fail
1. **Excel Leading-Zero Truncation:** Opening a distributor `.csv` in Excel strips leading zeros from 12-digit UPC-A codes (e.g., `012345678905` becomes `12345678905`), breaking standard `VLOOKUP` and ASIN-matching tools.
2. **1-Pack vs. Multipack Buy Box Traps:** Legacy scanners match a distributor's **1-unit wholesale cost** against a **3-pack, 6-pack, or 12-pack Amazon listing** without multiplying unit cost—creating false profit signals that lose money on every unit shipped.

## Sample Benchmark Edge Cases

| Test ID | Raw Supplier Input | Corrupted / Trap State | Repaired 12-Digit UPC | Supplier Pack vs. Listing Pack | Expected Audit Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BENCH-001` | `78912345671` | Excel stripped leading `0` (11 digits) | `078912345671` | `1-pack` vs. `1-pack` | Checksum repaired (`0` restored); clean margin check |
| `BENCH-002` | `004123456789` -> `4123456789` | Double leading zero stripped (10 digits) | `004123456789` | `1-pack` vs. `6-pack` | **MULTIPACK TRAP:** Multiply supplier cost × 6 before FBA fee calc |
| `BENCH-003` | `850012345678` | Valid 12-digit UPC, Amazon Retail on listing | `850012345678` | `1-pack` vs. `1-pack` | **RISK FLAG:** Amazon on listing + Hazmat/Meltable verification |
| `BENCH-004` | `36000291452` | Leading zero stripped in multi-distributor feed | `036000291452` | Distributor spread check | Normalized UPC-A for cross-distributor unit-cost comparison |

## Free Tools & Live Endpoints
- **Amazon FBA Wholesale & Multipack Auditor:** [SheetToASIN (`sheettoasin.com`)](https://sheettoasin.com) — Free no-login UPC/ASIN checker, [Free Supplier UPC CSV Cleaner](https://sheettoasin.com), `$19` One-Time Single-Sheet Pass, and mobile email-to-scan (`scan@sheettoasin.com`).
- **B2B Distributor Catalog & UPC Normalizer:** [Shample Intel (`shampleintel.com`)](https://shampleintel.com) — Free no-login identifier validator, distributor feed cleaner, and mobile email-to-scan (`scan@shampleintel.com`).
- **Live Daily Anomaly Radar:** [SheetToASIN Radar](https://sheettoasin.com) | [Shample Intel Radar](https://shampleintel.com)
