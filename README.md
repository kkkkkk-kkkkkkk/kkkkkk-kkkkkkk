### Jixin Tan — I turn messy exports into workbooks you can audit

Freelance data engineer. Python, Excel, Go. I write the small tools that make
spreadsheets stop lying — because "cleaned" is a claim, and a claim needs
evidence.

**[See the live demo →](https://kkkkkk-kkkkkkk.github.io/csv-cleaner/)**

| | |
|---|---|
| **28** unit tests | every rule is pinned by a test, not a promise |
| **0** silent row drops | anything uncertain goes to a `CHECK` sheet with a reason |
| **1** command | `python clean.py in.csv out.xlsx` — no service, no upload |

---

#### What I do

- **CSV/Excel cleaning with an audit trail** — dedupe, date-format rescue,
  type coercion, and a line-by-line `issues` sheet so you can see every change
  instead of trusting one.
- **Document → spreadsheet** — scanned tables, receipts and PDFs into structured
  sheets, with totals that have to agree.
- **Web data collection** — targeted scrapes and list building with de-duplication
  and source columns kept intact.
- **Report automation** — one script that rebuilds the same workbook every week,
  with the checks that catch it when the input changes shape.

#### Selected work

- [`csv-cleaner`](https://github.com/kkkkkk-kkkkkkk/csv-cleaner) — the demo above.
  Standard library + `openpyxl`, runs offline.
- [`invoice-extractor`](https://github.com/kkkkkk-kkkkkkk/invoice-extractor) — **120/120 PDF invoices parsed, four header fields 100% accurate, 28.5 ms per page**, line totals reconciled against printed subtotals with zero deviation. Ships 12 sample invoices so the number is reproducible in one command.
- [`ollama-doctor`](https://github.com/kkkkkk-kkkkkkk/ollama-doctor) — a diagnostic
  CLI that separates "the model is down" from "your config is wrong".
- [`asset-check-go`](https://github.com/kkkkkk-kkkkkkk/asset-check-go) — Go CLI that
  validates an asset inventory against a schema, with a failing exit code for CI.
- [`array-ultrasound-tfm-matlab`](https://github.com/kkkkkk-kkkkkkk/array-ultrasound-tfm-matlab) —
  total-focusing-method imaging simulation in MATLAB.

#### Working with me

Small, fixed-scope jobs preferred: a pilot on one of your real files, then we
decide. English and Chinese. Time zone UTC+8.

- PeoplePerHour: [Tea Tea — Python data scraping & data entry](https://www.peopleperhour.com/freelancer/tea-tea-python-data-scraping-data-entry-zxnnawxj)
- Freelancer: [@TEATEA2026](https://www.freelancer.com/u/TEATEA2026)
- Email: yjtjx88@gmail.com
