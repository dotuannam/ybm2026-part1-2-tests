# Feature Specification: YBM 2026 TOEIC Part 1 & Part 2 (Test 1 – Test 10)

## 1. Scope
- **10 Tests** (`Test 1` – `Test 10` from **YBM 2026**), each with **31 questions**:
  - **Part 1 (Questions 1–6)**: Cleanly cropped photographs + `(A)(B)(C)(D)` + click-to-zoom lightbox.
  - **Part 2 (Questions 7–31)**: Question numbers + `(A)(B)(C)` ONLY (zero transcript).

## 2. Functional Requirements
1. **Student Flow**:
   - Name entry modal (`>= 2` characters) before test access.
   - Sequential test selector (`Test 1` unlocked by default; `Test 2 – Test 10` unlocked sequentially by Admin).
   - Start Gate (`▶ Bắt đầu làm bài`) with hidden duration timer.
   - Anti-reload protection (`overscroll-behavior-y: contain`, `beforeunload`, instant `localStorage` draft auto-save).
2. **Per-Test Configurable Post-Submit Grading Modes (Admin Controlled)**:
   - Admin can configure each test (`Test 1` .. `Test 10`) individually or in bulk via `_AppConfig` (`ybm2026_part12_grading_modes`):
     - `show_answers`: Full answer-key reveal (green/red + exact correct option).
     - `right_wrong_only`: Right/Wrong-only per question (hides correct option).
     - `score_only`: Summary score (`X / 31` + Part 1/Part 2 sub-scores) only.
3. **Admin Suite**:
   - Server-authenticated passcode (`Code.gs` v4.3), Scoreboard + CSV export, Sequential Unlock & Per-Test Grading Manager, Email Notification ON/OFF toggle, and Teacher Review & 5-Color Highlighter (`#adminReviewPane`).
