# Japan FSA EDINET Cross-Shareholdings & 13D Data - Public Samples (Hillmere)

Audited, zero-PII public sample CSVs from the **Hillmere Japan FSA EDINET Governance & Cross-Shareholding Unwind Dataset** (TSE Prime, Standard, and Growth issuers).

- **Canonical Tracker & Dataset Page:** https://hillmerehouse.com/data/jp-cross-shareholdings/
- **Vendor Comparison (Bloomberg & QUICK vs. Hillmere):** https://hillmerehouse.com/compare/bloomberg-japan-cross-shareholdings-alternative/
- **2-Page Research Brief (PDF):** https://hillmerehouse.com/data/jp-cross-shareholdings/Hillmere-JP-378B-Cross-Shareholding-Unwind-Brief-2026.pdf
- **Snowflake Marketplace Listing:** `GZSWZ1NDJKQQ1` ([Provider Profile](https://app.snowflake.com/marketplace/providers/GZSWZ7YDQBJ/hillmere-private-limited))

## Included Audited Sample Files

| File | Full Production Table Scope | Key Structured Fields |
|---|---|---|
| `samples/sample_jp_cross_shareholdings_25.csv` | **174,928** multi-year (FY2020-FY2026) and **36,530** latest-FY Yuho policy shareholdings totaling **US$420.27B** across **2,562** TSE holders | Holder EDINET code & ticker, investee English name, share counts, carrying value (JPY/USD), YoY unwind deltas, reciprocal stake flags, English governance stance |
| `samples/sample_jp_edinet_13d_enriched.csv` | **81,740** official FSA EDINET activist filings + **28,633** redacted zero-PII 5% large-shareholding (13D) records | Filing `docID`, issuer code, institutional filer classification, holding ratio delta, purpose classification, zero natural-person PII |

## Additional Japan Governance Tables in Production

- **6,284** monthly share buyback execution notices (`docTypeCode=220`)
- **30,911** monthly TSE PBR-reform snapshots across **3,099** issuers
- **1,612** MS-Warrant / third-party allotment filings (`docTypeCode=030`) and **394** tender offer filings (`docTypeCode=240`)
- **15,775** JPX reportable short positions, **2,245** live TDnet catalysts, and **1,146** weeks (22Y, 2005-2026) of Japan MOF international portfolio flows

## Commercial Licensing & Delivery

- **Single-Market Japan Annual Licence:** From US$36,000/yr (firm-wide 7-market APAC Alpha Suite: US$60,000 to US$120,000/yr).
- **Delivery:** Snowflake Direct Share (`GZSWZ1NDJKQQ1`), Databricks Delta Sharing, or SHA-256 S3 Parquet.
- **Enquiries:** [enquiries@hillmerehouse.com](mailto:enquiries@hillmerehouse.com) · [Order Desk](https://hillmerehouse.com/order/)

## Mandatory Japan FSA EDINET Attribution (PDL 1.0)

出典：EDINET閲覧（提出）サイト（https://disclosure2.edinet-fsa.go.jp/）、PDL1.0（https://www.digital.go.jp/resources/open_data/public_data_license_v1.0）
EDINET閲覧（提出）サイト（https://disclosure2.edinet-fsa.go.jp/）をもとにHillmere Private Limited作成

Source: Japan Financial Services Agency EDINET (https://disclosure2.edinet-fsa.go.jp/), Public Data License v1.0 (https://www.digital.go.jp/resources/open_data/public_data_license_v1.0). EDINET-derived content was edited and processed by Hillmere Private Limited. It is not unedited material created by the Government of Japan.
