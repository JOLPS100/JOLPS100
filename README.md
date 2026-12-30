# JOLPS100 Shop Management

A responsive, installable, offline-first shop management PWA preview.

## Run locally
A service worker requires HTTPS or localhost. From this folder run:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in a browser. On Android, open the hosted HTTPS URL in Chrome and choose **Install app** or **Add to Home screen**.

## Features
- Dashboard with daily sales, expenses, estimated profit and stock alerts
- Product and stock management
- Sales cart and automatic stock deduction
- Expense recording
- Sales reports and CSV export
- JSON backup and restore
- Responsive layout for phones, tablets and computers
- PWA service worker caches the app shell for offline reopening

## Important limitations of this preview
- Data is stored in IndexedDB in the current browser profile on the current device.
- There is no cloud sync, multi-device sharing, server account system or remote recovery.
- There is no real authentication yet. The owner avatar is a simple placeholder, not a login or security boundary.
- Browser-local storage is not encrypted by this app. Anyone with access to the same browser profile may be able to access the records.
- Use the backup feature regularly. Clearing browser/site data can remove records.
- This is a functional MVP for hands-on evaluation, not yet a production release for handling sensitive business records.

## Before commercial release
Add a tested authentication model, server-enforced role permissions if multi-user sync is enabled, encrypted backup strategy, database migration handling, audit history, automated tests, recovery testing, and a security review. Do not treat frontend-only checks as security controls.
