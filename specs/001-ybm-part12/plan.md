# Technical Plan: YBM 2026 TOEIC Part 1 & Part 2 (Test 1 – Test 10)

- **`config.js`**: `window.APP_CONFIG` (`SHEET_NAME: "YBM2026_Part 1-2_Tests 1-10_31Qs"`, `CONFIG_KEY: "ybm2026_part12_unlocked_tests"`, `GRADING_CONFIG_KEY: "ybm2026_part12_grading_modes"`, `DEFAULT_GRADING_MODE: "show_answers"`, zero passcode).
- **`data.js`**: `part12_multi` schema (`window.PHOTO_DIMS` + `window.ALL_TESTS` with 10 tests × 31 questions, 60 cropped JPEGs in `images/t{t}-photo-{q}.jpg`).
- **`index.html` & `styles.css`**: Multi-test selector, Part 1 2-col photo cards + lightbox, Part 2 compact 2-col A/B/C grid, Admin Unlock + Per-Test Grading Manager, Scoreboard, and `#adminReviewPane`.
- **`app.js`**: Cloud sync for both unlock state and per-test grading modes, anti-reload & instant `localStorage` draft saving, 3-mode post-submit grading renderer, and Google Sheets + Email notification payload.
