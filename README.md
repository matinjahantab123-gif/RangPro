# RangPro

## Demo build

Demo page: `demo.html` (GitHub Pages URL, if Pages is enabled: https://matinjahantab123-gif.github.io/RangPro/demo.html)

The demo uses fictional sample records and a separate browser-storage namespace (`rangpro_demo_`). It is for evaluation only; demo entries are not real customer data and are not synced to the production app.

**RangPro** is a Persian, right-to-left order and area-management application designed for paint and workshop businesses.

## Current features

- Customer and order registration
- Recording measurements in centimeters and calculating square meters
- Repeating a measurement row by quantity
- Color catalog and per-square-meter pricing
- Order history, editing, and deletion
- Sales summary dashboard
- Printable invoices with configurable business name, phone, address, account holder, and card number
- JSON backup export and restore
- Installable Progressive Web App (PWA) with a service-worker app shell
- Android packaging workflow using Capacitor

## Run the web app

The app is a static web application. Serve the repository over HTTPS or localhost and open `index.html`. GitHub Pages can host the web version.

## Data and security notes — read before resale

- Orders, colors, and business profile are currently stored in the browser's `localStorage` on the device. They do not automatically sync between devices and are not backed by a hosted database.
- Users must export and safely store backups. Clearing browser data or changing browser/device can make local records unavailable unless a backup exists.
- The in-app password gate is a convenience lock only. It is client-side and must not be represented as strong authentication or protection against a technically capable user.
- Measurement OCR uses Tesseract.js loaded from a CDN, so first-time OCR use requires an internet connection and OCR is not included in the offline app shell.
- OCR output must always be checked against the original paper before saving an order.
- This repository does not currently include a hosted backend, account system, multi-user roles, payment processing, or cloud backup.

## Android build

The GitHub Actions workflow `.github/workflows/android-apk.yml` builds a debug APK when run from the default branch. The artifact is temporary and intended for testing, not as a signed production release. A commercial Android release should be built and signed with a controlled release key.

## Commercial handoff checklist

Before transferring the complete product to a buyer:

1. Agree in writing on the assets and rights being transferred (source code, brand, domain if any, and any design assets).
2. Remove personal data, test customer records, private credentials, and any owner-specific payment details.
3. Replace the convenience password gate with proper authentication if the buyer requires protected accounts or shared access.
4. Decide whether local-only storage is acceptable or implement and test a secure backend and migration plan.
5. Test calculations, order editing, invoices, backup restoration, PWA installation, and Android builds on real devices.
6. Transfer repository ownership and any domain or hosting accounts only after payment and a signed transfer agreement.

## Project status

This is an actively developed prototype. The features listed above should be tested in the intended business workflow before it is advertised as production-ready.
