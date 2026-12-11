# 2026 Water Collection Dashboard

Static, responsive dashboard for the supplied 2026 water collection workbook.

## Features

- Annual payment totals and monthly income chart
- Income breakdowns by group and collector
- Filters for month, group, and collector
- Searchable individual reading and payment records
- Previous/current meter readings and usage per billing cycle
- Form for upcoming readings with the latest previous reading prefilled
- Upcoming entries saved in the current browser using local storage

## Publish

This site is deployed to GitHub Pages by `.github/workflows/pages.yml` whenever changes are pushed to `main`.

The dashboard data is bundled in `data.js`. The repository and website are public, so the names, readings, and payment data in that file are visible to anyone.

Upcoming readings entered in the form are saved only in the current browser and device. They are not uploaded to the repository or shared with other users; clearing browser storage will remove them.

## Data notes

Income is calculated from numeric `PAYMENTS` values in the source workbook. Records with missing or nonnumeric payment values are excluded from income totals but remain in the individual detail table. Source readings are included for reference.
