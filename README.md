# Instivera for the Gulf: interactive demo

A single-file HTML demo of Instivera EduSuite sold as modules or as a full ERP to Gulf schools and coaching centres.

- Switch between a **School** (Al Noor Indian School, Dubai, CBSE, KHDA) and a **Coaching Centre** (Bright Minds Academy, Sharjah).
- **Build your plan**: turn modules on or off; the price in AED updates live, with Starter and Growth packs, a full-ERP bundle, and a flat monthly option for coaching centres.
- Clickable flows: WhatsApp admissions bot, fee reminders with VAT and pay-by-link, attendance alerts, AI report-card remarks, AI timetable, KHDA/CBSE report packs, batches and rank lists, WPS payroll, and an Arabic (RTL) parent app.
- A **Demo guide** panel in the bottom corner walks the presenter through the pitch step by step.

All data is sample data. Pricing is indicative.

Run locally: open `index.html` in a browser. There is no build step.

## Personalised demo links

Open `/d/<slug>` (or `/?s=<slug>`). The page loads that entry from `demos.json`, then shows the institution's name, city, board, regulator, student count and type, greets the contact by name, and adds a "Prepared for …" banner with a WhatsApp button. An unknown slug, a bad entry or a missing `demos.json` falls back to the default sample demo. The page never breaks.

`vercel.json` rewrites `/d/:slug` to `index.html` and sends `noindex` for personalised pages and `demos.json`.

### demos.json entry

```json
"palm-crest-dubai-x7k2": {
  "institution": "Palm Crest Indian School",   // required
  "type": "school",                            // school | coaching
  "country": "AE",                             // AE SA QA OM BH KW IN
  "emirate": "Dubai",                          // UAE only, picks KHDA / ADEK / SPEA / MoE
  "state": "Maharashtra",                      // India only
  "city": "Dubai", "area": "Al Barsha",
  "board": "CBSE",
  "students": 1180,
  "avgFee": 18000,                             // per student per year, local currency (optional)
  "contact": "Rekha Menon", "greetName": "Mrs. Menon",
  "regulator": "KHDA",                         // optional override
  "areas": ["Al Barsha 1", "Al Sufouh", "Umm Suqeim", "Jumeirah Village"],  // optional bus routes
  "sample": true                               // shows a SAMPLE tag; leave out for real leads
}
```

Use slugs with a short random suffix so links can't be guessed.

### Country rules

| Country | Currency | Rate on Instivera price | Tax on school fees | Regulator | Payroll |
|---|---|---|---|---|---|
| UAE | AED | VAT 5% | 0% (zero-rated); coaching 5% | Dubai KHDA, Abu Dhabi ADEK, Sharjah SPEA, others MoE | WPS |
| Saudi Arabia | SAR | VAT 15% | 15% | MoE | Mudad / WPS |
| Qatar | QAR | none | none | MOEHE | WPS |
| Oman | OMR | VAT 5% | exempt | MoE | WPS |
| Bahrain | BHD | VAT 10% | 0% (zero-rated); coaching 10% | MoE | WPS |
| Kuwait | KWD | none | none | MoE | salary transfer |
| India | INR | GST 18% | exempt; coaching 18% | UDISE+ (CBSE / ICSE / state boards) | PF / ESI |

Gulf prices are the AED list converted at the pegged rate. India uses its own indicative INR price list (`PRICES.IN`), still to be confirmed.
