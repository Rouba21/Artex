# ARTEX — Online Quote Request

A single-page web app, in Arabic (right-to-left), that lets customers of **ARTEX Carpets & Flooring** (Bordj Bou Arreridj, Algeria) request a free quote for carpets and flooring in a few minutes.

## Features

- **Intro screens** presenting the company and its product range (home carpets, commercial and hotel projects, mosque carpets, custom carpets)
- **6-step quote wizard** with a progress bar:
  1. Contact details (name, phone, optional email)
  2. Place: type of property, wilaya, commune, approximate area
  3. Services: carpet, wall-to-wall carpet, parquet / tiles, artificial grass, floor insulation
  4. Quality range and colours
  5. Extra services, budget and preferred date
  6. Photo of the place (with preview) and notes
- **Confirmation screen** to review the request before sending, then a success screen
- Field validation with inline error messages
- Mobile-first, RTL layout with Arabic fonts (Cairo, Almarai)
- Submissions are sent to a **Google Sheet** through a Google Apps Script web app

## Tech

HTML, CSS and vanilla JavaScript in one self-contained `index.html` (images embedded). Data is posted with `fetch()` to a Google Apps Script endpoint (`SHEETS_URL` in the script).

## Run locally

```bash
git clone https://github.com/Rouba21/Artex.git
cd Artex
# open index.html in a browser
```

To send the form to your own sheet, deploy a Google Apps Script web app that appends rows to a spreadsheet, then replace `SHEETS_URL` in `index.html` with its URL.

## Related

[`index`](https://github.com/Rouba21/index) holds an earlier, lighter version of this form.
