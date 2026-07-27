# Radiological Facility Inspection Checklist

A single-file, offline inspection checklist for radiological facilities in
hospitals. One HTML file — no build step, no dependencies, no network calls of
any kind. It runs from a USB stick with no connectivity.

**Open it here:** https://einstein5011.github.io/rad-inspection/

## What it covers

Seven facility categories, each rendering only its own checklist:

| # | Category | Items |
|---|---|---|
| 1 | Nuclear medicine (unsealed sources) | 61 |
| 2A | External beam radiotherapy — linear accelerators | 40 |
| 2B | External beam radiotherapy — Gamma Knife / Co-60 teletherapy | 48 |
| 3 | Brachytherapy (HDR / LDR) | 54 |
| 4 | Blood irradiators (Cs-137) | 52 |
| 5 | Diagnostic radiology / imaging | 41 |
| 6 | Laboratory and ancillary sealed sources | 59 |

161 distinct items across 27 sections. Cross-cutting items are written once and
tagged to the categories they apply to.

## How it works

- **Four states per item** — compliant, non-compliant, not applicable, not
  verified. Non-compliant requires severity, finding, corrective action and due
  date; not applicable requires a justification; not verified requires a reason.
- **Measured values** are captured as numbers, not pass/fail, so results can be
  trended across inspections. Required for every state except not verified.
- **Bulk section actions** with `setMethod` logged on every response, so an
  auditor can see whether a section was worked item by item or set in one action.
- **Source inventory** with decay correction against evaluated half-life data for
  16 radionuclides.
- **PDF export** paginated to A4 with exact page numbering, a findings summary
  grouped by severity at the front, and signature blocks. Blocked until the
  record is complete.
- **JSON export** for machine-readable records.
- **Autosave** to browser storage, last 100 inspections retrievable.

## Regulator neutrality

The tool ships without naming any regulator or state. Set the authority and the
governing instrument in the `REGULATOR` block near the top of the file:

```js
const REGULATOR = {
  name:       "the regulator",
  shortName:  "the regulator",
  instrument: "national regulations"
};
```

Regulatory references on each item cite international instruments (IAEA GSR
Part 3, SSG-46, SSG-49, GSR Part 5, GSR Part 7, SSR-6, RS-G-1.7, RS-G-1.9, the
Code of Conduct on the Safety and Security of Radioactive Sources) at instrument
level. The `national` field on each item is a deliberately un-pinned string —
pin it to your own clause numbers rather than assuming any.

## Editing the checklist

All content lives in the DATA BLOCK at the top of the file: `HALF_LIVES`,
`CATEGORIES`, `HEADER_FIELDS`, `SECTIONS`, `ITEMS`. Nothing below the line
marked `END DATA BLOCK` needs touching to add or reword an item.

## Using it on iPad

Open the URL above in Safari, then Share → **Add to Home Screen**.

A service worker caches the page on first visit, so it then loads and runs with
no connection at all. Inspections autosave to browser storage and the PDF and
JSON exports both work through the iOS share sheet.

**Do not download the file and open it from the Files app.** iPadOS previews
local HTML without running JavaScript, so nothing will work — the page detects
this and says so. The download is for desktop and USB-stick use.

Browser storage is not permanent: iOS can reclaim it after long periods of
disuse. Export the JSON for anything you need to keep.

## Not a regulatory product

This is an inspection aid. It carries no endorsement from any regulatory
authority, and the inspection reference numbers it generates are produced
locally by the tool.
