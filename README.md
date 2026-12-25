# QuickBooks Web Connect (.QBO) & OL-221 Reference Samples

CC0-licensed test fixtures and reference tables for developers and bookkeepers working with QuickBooks Web Connect (OFX 1.02 SGML `.qbo`) files.

## What is included

- `intu-bid-codes.csv` — 35 US and Canadian financial institution `INTU.BID` and `FID` codes (Chase `2430`, Bank of America `10898`, Wells Fargo / generic US fallback `3000`, Amex `3101`, RBC `00003`, TD Canada `00004`, etc.).
- `samples/chase_checking_sample.csv` — Synthetic single-amount US checking export.
- `samples/amex_business_card_sample.csv` — Synthetic credit card export with inverted charge signs.
- `samples/mercury_split_columns_sample.csv` — Synthetic split `Debit` / `Credit` column export.
- `samples/broken_ol221_example.qbo` — Synthetic broken `.qbo` file demonstrating the four classic QuickBooks Desktop `OL-221` / `OL-222` defects (missing `OFXHEADER:100`, missing `<INTU.BID>`, unescaped `&` in `<NAME>`, over-32-char payee names, and duplicate `<FITID>`).

## Browser-local tools

If you want to convert bank CSV files or diagnose/repair `OL-221` errors directly in your browser with zero server uploads:

- **CSV to QBO Converter (local, no upload)**: https://csvtoqbo.online/
- **QuickBooks OL-221 / OL-222 File Fixer**: https://csvtoqbo.online/ol-221-fixer.html
- **Searchable INTU.BID Bank Code Table**: https://csvtoqbo.online/intu-bid-codes.html

## License

CC0 1.0 Universal (synthetic test data only — zero real customer or bank data).
