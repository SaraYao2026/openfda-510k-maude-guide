# FDA 510(k), PMA, Recall & MAUDE Public Research Guide

A practical, source-linked reference for regulatory affairs (RA) specialists, quality engineers, medtech founders, and investors working with public **openFDA** medical device datasets.

Interactive research tools and monitoring workflows are available at **[510k Watch](https://510kwatch.com/)**.

---

## Quick Links to Free Public-Record Tools

| Workflow | Tool | What It Returns |
| --- | --- | --- |
| 510(k), PMA & Recall Lookup | [Clearances & Approvals Search](https://510kwatch.com/tools/510k-search) | Recent records by 3-letter product code, K/PMA number, or applicant with source dates |
| Post-Market Adverse Events | [FDA MAUDE Database Analyzer](https://510kwatch.com/tools/maude-analysis) | IMDRF device problems (`product_problems.exact`), Death/Injury/Malfunction/Other counts, YoY trends, brand profiles, `0_Search_Strategy` audit tab, and Excel/CSV export |
| Predicate Lineage | [510(k) Predicate Device Tree](https://510kwatch.com/predicate-evidence) | Source-linked predicate chains (strictly separating *predicate devices* from *reference devices*) |
| Batch Enforcement Screening | [Batch K / PMA Recall Check](https://510kwatch.com/tools/recall-check) | Screen up to 20 unique K or base PMA numbers against historical recall records |
| Category Benchmarks | [Competitive Landscape by Product Code](https://510kwatch.com/product-code) | Eight-year decision activity, applicant concentration, recall overlays, and FY 2027 FDA user fee context |

---

## OpenFDA Endpoints & Query Recipes

All endpoints below are public, read-only, and maintained by the U.S. FDA. No API key is required for light browser queries.

### 1. 510(k) Clearances
```text
https://api.fda.gov/device/510k.json?search=product_code:KGN&limit=10
```
- Key fields: `k_number`, `decision_date`, `device_name`, `applicant`, `product_code`, `statement_or_summary`.
- Note: openFDA does not include a native predicate foreign key; predicate relationships appear inside the FDA 510(k) Summary PDF.

### 2. Device Adverse Events (MAUDE)
```text
https://api.fda.gov/device/event.json?search=(device.device_report_product_code:"KGN")+AND+date_received:[20220101+TO+20261231]&count=product_problems.exact
```
- Use **`product_problems.exact`** for IMDRF-aligned device problem terms (not legacy code fields).
- Use `event_type.exact` to separate `Death`, `Injury`, `Malfunction`, and `Other` / `No answer provided`.
- For compound brand-filtered queries, lock the product code first and `OR` uppercase commercial brand keywords:
  ```text
  (device.device_report_product_code:"IYN") AND (device.brand_name:"EPIQ" OR device.brand_name:"AFFINITI") AND date_received:[20220101 TO 20261231]
  ```

### 3. Device Recalls
```text
https://api.fda.gov/device/recall.json?search=product_code:FRO&limit=10
```
- Check `meta.last_updated` alongside every export.
- Match exact `k_numbers` / recall numbers rather than assuming every device sharing a product code is affected.

---

## Practical Regulatory Guides

- [What Is the FDA MAUDE Database?](https://510kwatch.com/blog/what-is-the-fda-maude-database)
- [How to Search the FDA MAUDE Database by Product Code](https://510kwatch.com/blog/how-to-search-fda-maude-database-by-product-code)
- [How to Find 510(k)s Citing a Predicate](https://510kwatch.com/blog/how-to-find-510k-citing-a-predicate)
- [How to Verify 510(k) Predicate Links](https://510kwatch.com/blog/how-to-verify-510k-predicate-links)
- [Batch Check FDA K & PMA Recalls Online](https://510kwatch.com/blog/batch-check-510k-pma-recalls)
- [FDA 510(k) & Early Alert Email Alerts by Product Code](https://510kwatch.com/blog/fda-510k-recall-email-alerts-by-product-code)

---

## Data Limitations & Disclaimer

- **No sales denominator in MAUDE:** Adverse event counts reflect market share, device age, and reporting compliance—not true clinical failure rates.
- **Public records only:** Always verify decisions, recall scopes, and adverse event narratives directly against official FDA records (`https://open.fda.gov/` and `https://www.accessdata.fda.gov/`).
- **Independence:** 510k Watch is independent of and not affiliated with or endorsed by the U.S. Food and Drug Administration. This repository provides public-record research guidance, not legal or regulatory advice.

## License

MIT License — see [LICENSE](LICENSE).
