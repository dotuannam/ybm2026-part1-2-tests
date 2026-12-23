# Project Constitution: YBM 2026 TOEIC Part 1 & Part 2 (Test 1 – Test 10)

## 1. Purpose & Principles
- Provide a static, mobile-friendly TOEIC Listening Part 1 & Part 2 practice web application (`Test 1 – Test 10`, Questions `1–31`, `31` questions per test) sourced from **YBM 2026**.
- Strictly enforce **zero transcript** anywhere in `data.js` or student UI: Part 1 shows cropped photographs + `(A)(B)(C)(D)`, Part 2 shows question numbers + `(A)(B)(C)`.
- Guarantee zero data loss via anti-reload protection (`overscroll-behavior-y: contain` + `beforeunload`) and immediate per-click `localStorage` draft persistence.
- Enforce zero frontend passcode exposure: admin authentication, sequential test unlocking (`_AppConfig`), per-test post-submit grading mode config (`_AppConfig`), score sync, and email notifications run strictly via Google Apps Script `Code.gs` v4.3.

## 2. Tech Stack & Quality Gate
- Vanilla HTML5, CSS3, ES2020 JavaScript deployed to GitHub Pages (`.nojekyll`).
- Shared modules: `exam-features.{js,css}` and `review-mode.{js,css}`.
- Must pass `verify-toeic-app.js` with exit code `0` before deployment.
