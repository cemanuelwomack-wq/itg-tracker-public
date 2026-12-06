# ITG Deadline Tracker (public demo)

A single-file web app for tracking Individual Training Grant (ITG) candidates through the voucher pipeline:
assessment, document gate, school proposal, interview, SBS submission and voucher issued.
It flags who is closest to a deadline and writes paste-ready case notes and emails.

> **This is a public demo copy.**
> - The **Alchemer access codes are placeholders** (`XXXXX-SEC`, `XXXXX-PT`, …), not real codes. The app shows the same notice.
> - **Everyone in the sample data is fictional.** Their emails use the reserved `example.com` domain.
> - This is an independent tool. It is not an official NYC, SBS or Workforce1 product.

## Try it

1. Download `index.html` and open it in any browser. It works offline because the spreadsheet library is built in.
2. Click **Load sample data** to see the demo people.
3. Or click **Load .xlsx** and open `ITG_Tracker_SAMPLE.xlsx`, a workbook the app exported from the same sample data.

## How it works

- **Two clocks:** the assessment expires 6 months after the assessment date, and the voucher must be submitted 14 days before training starts.
  The tracker counts down to whichever clock applies to each person.
- **The gate:** Photo ID, Resume, Education, Work Auth (I-9), Income and Terms of Service, plus a passing score (70+).
  Next steps unlock only when every item is in.
- **Stages 0–7:** from "Must complete assessment" through "Voucher issued".
- **Excel is the system of record:** the app never saves by itself. **Save to .xlsx** rebuilds a complete, formatted workbook
  with working formulas, dropdowns and conditional formatting.

## Using it for real

Replace the placeholder codes in two places in `index.html`. Search for `XXXXX-`:
the `SECTORS` table near the top of the app script, and the `code` formula in `F()`.
