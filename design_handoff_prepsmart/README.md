# Handoff: PrepSmart — engineering competitive exam prep app (mobile)

## Overview
PrepSmart is a mobile study companion for Indian engineering competitive exams (GATE, ESE/UPSC, BARC/ISRO/DRDO, PSU recruitment, CAT/GRE). It covers the full loop a candidate lives in: sign in with two-step verification, pick branch and target exam, follow a dated daily schedule, work through a branch-specific syllabus with high-yield topic notes and resources, practise graded questions, take timed mock tests, and track streaks, weekly hour goals and completed work.

The prototype is a single interactive HTML file with ten screens and real state — every tap, toggle, checkbox, timer and answer works.

## About the Design Files
The files in this bundle are **design references created in HTML**. They are prototypes that show intended look and behaviour — not production code to copy directly.

The task is to **recreate these designs in the target codebase's existing environment**, using its established patterns, component library, routing and state conventions. The stated stack for this project is React + JavaScript + CSS; if no app scaffold exists yet, React with a component-per-screen structure and a single store (Context + reducer, or Zustand) is a good fit. Do not lift the prototype's inline styles into production — translate them into the codebase's styling system.

## Fidelity
**High-fidelity.** Colors, typography, spacing, radii and interaction behaviour are final and should be recreated closely. Content is realistic but should be replaced by real syllabus/question data from a backend or content pipeline.

Two known placeholder areas:
- Book covers, video thumbnails and QR codes are drawn as simple geometric placeholders. Substitute real cover images, video thumbnails and generated QR codes.
- Tab bar icons are plain rounded squares. Substitute the codebase's icon set (home, calendar, book, target/quiz, person).

## Screens / Views

All screens live inside a 390 × 812 device viewport (iPhone 14-class). Status bar occupies the top 52 px; the tab bar occupies the bottom 84 px. Scrollable content areas use `padding-top: 66px` and `padding-bottom: 96px` so content clears both.

### 1. Sign in
- **Purpose**: authenticate with email + password, or institute ID.
- **Layout**: single column, 28 px horizontal padding, background `linear-gradient(180deg, #F5F2EC 0%, #EDE8DD 100%)`.
- **Components**:
  - App mark: 44 × 44, radius 14, fill `#0B5F55`, letter "P" in Instrument Serif 24 px, color `#F5F2EC`.
  - Headline "Welcome back." — Instrument Serif 40 px / 1.05, `#14130F`, letter-spacing −0.5 px.
  - Sub copy — Plus Jakarta Sans 400 14 px / 1.55, `#6B675C`.
  - Field label — 600 10 px, letter-spacing 1.3 px, uppercase, `#8A8578`.
  - Field — height 52, radius 14, background `#FFFDF8`, border 1 px `rgba(20,19,15,.12)`, padding 0 16 px, value text 500 15 px `#14130F`. Password field shows masked dots (letter-spacing 3 px) with a "Show" affordance in `#0B5F55` 600 11 px.
  - Primary button — height 54, radius 16, background `#14130F`, label `#F5F2EC` 600 15 px, hover background `#0B5F55`. Copy: "Continue →".
  - Divider row: 1 px rules either side of "or" (500 11 px `#8A8578`).
  - Secondary button — height 52, radius 16, background `#FFFDF8`, border 1 px `rgba(20,19,15,.14)`, hover border `#14130F`. Copy: "Sign in with institute ID".
  - Footer note: "Protected by two-step verification", 400 12 px `#8A8578`, centered.

### 2. Two-step verification
- **Purpose**: enter the 4-digit code sent by SMS (prototype code: `4129`).
- **Layout**: back button, headline, four code cells in a 12 px-gap row, then a 3-column numeric keypad.
- **Components**:
  - Back button — 40 × 40, radius 12, `#FFFDF8`, border 1 px `rgba(20,19,15,.12)`.
  - Headline "Two-step verification" — Instrument Serif 36 px / 1.1.
  - Masked phone in body copy is 600 weight `#14130F` inside 400 `#6B675C` text.
  - Code cell — flex 1, height 68, radius 16, `#FFFDF8`, border 1.5 px `rgba(20,19,15,.14)`, digit in Instrument Serif 30 px.
  - Error line — 500 12.5 px `#D65035`: "That code doesn't match. Try 4 1 2 9."
  - Keypad key — height 58, radius 14, `#FFFDF8`, border 1 px `rgba(20,19,15,.1)`, label 500 20 px; hover background `#E3EFEC`, border `#0B5F55`. Keys: 1–9, `←`, 0, `OK`.
  - Footer: "Resend code in 0:24 · Use authenticator app" (the second half in `#0B5F55`).
- **Behaviour**: digits append; on the 4th digit the code is validated automatically. Correct → onboarding. Incorrect → clear cells and show the error. `←` deletes, `OK` validates.

### 3. Onboarding (branch + exam)
- **Purpose**: capture graduating branch and target exam; generates the plan.
- **Layout**: two labelled steps in one scroll.
- **Components**:
  - Step label — 600 10 px, letter-spacing 1.4 px, uppercase, `#0B5F55` ("Step 1 of 2").
  - Question — Instrument Serif 32 px / 1.15.
  - Branch chip — padding 11/15, radius 12, `#FFFDF8`, border 1 px `rgba(20,19,15,.12)`, label 600 13 px `#3D3A33`; selected prefixes a `✓` in `#0B5F55`. Options: CSE, ECE, Mechanical, EEE, Civil, MME, Chemical.
  - Exam card — radius 16, padding 15/16, name 600 14.5 px, meta 400 12 px `#6B675C`; selected shows a 24 px `#0B5F55` circle with white `✓`. Options and meta copy:
    - GATE 2027 — IISc/IIT admissions + PSU recruitment
    - ESE (UPSC Engineering Services) — CE, ME, EE, EC branches only
    - BARC / ISRO / DRDO — Research and scientist entry
    - PSU direct (SAIL, NTPC, ONGC) — Via GATE score or own test
    - CAT / GRE — Management or MS abroad
  - Primary CTA "Build my plan" — as the sign-in primary button.

### 4. Home
- **Purpose**: daily orientation — streak, coverage, today's blocks, one resume action.
- **Layout**: header row, streak card, two stat cards side by side, schedule list, continue card.
- **Components**:
  - Header: date 500 12.5 px `#8A8578`; greeting Instrument Serif 30 px; avatar 42 px circle `#0B5F55` with initials 600 14 px.
  - **Streak card** — radius 22, background `#14130F`, padding 20, white text. A 140 px circle of `rgba(214,80,53,.28)` bleeds off the top-right corner. Streak number in Instrument Serif 62 px / 0.85 beside "day streak" (600 13 px) and "Best: 31 days" (400 11.5 px, `rgba(245,242,236,.6)`). Below: 14 day columns, each a 26 px-tall bar radius 6 — completed `#E8B44A`, missed `rgba(245,242,236,.14)` — with a weekday initial in 500 8.5 px.
  - **Stat cards** — radius 18, `#FFFDF8`, border 1 px `rgba(20,19,15,.09)`, padding 15. Big number Instrument Serif 26 px, label 500 11.5 px `#6B675C`. Card 1 has a 6 px progress bar (track `#EDE9E1`, fill `#0B5F55`); card 2 shows accuracy in `#0B5F55`.
  - **Today's schedule** — section title 600 15 px with a "Full plan →" link (600 12 px `#0B5F55`). Rows: radius 16 card, 22 px check circle (filled `#0B5F55` + white `✓` when done, else 1.6 px border `rgba(20,19,15,.2)`), title 600 13.5 px, sub 400 11.5 px `#6B675C`, time 500 11 px `#8A8578`. Tapping a row toggles completion.
  - **Continue card** — radius 20, background `linear-gradient(135deg,#E3EFEC 0%,#FFFDF8 70%)`, eyebrow 600 10 px uppercase `#0B5F55`, title Instrument Serif 22 px, meta 400 12 px. Navigates into Practice for Operating Systems, medium.

### 5. Plan (three tabs: Day / Strategy / Eligibility)
- **Purpose**: the dated plan, the method behind it, and exam eligibility reference.
- **Tabs**: 3 equal buttons, radius 11, `#FFFDF8`, border 1 px `rgba(20,19,15,.1)`, label 600 12 px — active label `#0B5F55`, inactive `#6B675C`.
- **Day**: vertical timeline. Left gutter 52 px right-aligned (start time 600 12 px, duration 400 10.5 px `#8A8578`), a 1 px `rgba(20,19,15,.1)` rail with an 8 px `#0B5F55` dot per entry, then a card (radius 16) with kind eyebrow (600 10 px uppercase `#0B5F55`), title 600 13.5 px, note 400 11.5 px. Six blocks per day: warm up, revision, new topic, practice, break, weak area.
- **Strategy**: five numbered cards. Number in Instrument Serif 24 px `#D65035`, title 600 14.5 px, body 400 12.5 px / 1.6 `#5F5B51`.
- **Eligibility**: one card per exam. Header row with exam name 600 15 px and a status pill (600 10 px uppercase `#0B5F55` on `#E3EFEC`, radius 999). Body is a key/value list — key column 88 px, 500 10.5 px uppercase `#8A8578`; value 400 12.5 px `#3D3A33`. Covers qualification, age, attempts, stages, score validity.

### 6. Syllabus (Learn)
- **Purpose**: browse subjects for the selected branch and exam.
- **Components**:
  - Header row: title Instrument Serif 30 px, current exam name below, and a 40 px search button (radius 13, `⌕`).
  - Exam segmented row: three equal buttons — GATE, ESE, BARC / ISRO — active label `#0B5F55`.
  - Branch chip row: horizontally scrollable pills, radius 999, padding 9/13, active shows `● Name` in `#0B5F55`.
  - **ESE ineligibility notice** (shown when exam is ESE and branch is not Civil, Mechanical, EEE or ECE): radius 16, background `rgba(214,80,53,.08)`, border 1 px `rgba(214,80,53,.24)`, title 600 12.5 px `#D65035`, body 400 11.5 px `#7A4234`.
  - Subject card — radius 18, `#FFFDF8`, border 1 px `rgba(20,19,15,.09)`, padding 16. Name 600 14.5 px, weight 500 11 px `#8A8578` right-aligned, meta 400 11.5 px, then a 6 px progress bar (`#EDE9E1` track, `#0B5F55` fill).

### 7. Search
- **Purpose**: find a subject or topic within the current branch.
- **Components**: back button + text input (height 46, radius 14, `#FFFDF8`, border 1 px `rgba(20,19,15,.14)`, placeholder "Search subjects and topics"). Result card: kind eyebrow 600 10 px uppercase `#0B5F55` (either "Subject" or the parent subject name), name 600 13.5 px, sub 400 11.5 px. Idle state (fewer than 2 characters) and empty state both show guidance copy in 400 12.5 px `#8A8578`.
- **Behaviour**: matches subject names, topic names and topic detail text, case-insensitive. Tapping a result opens that subject and clears the query.

### 8. Subject detail
- **Purpose**: high-yield topic list, progress ticking, starring, personal notes.
- **Components**:
  - Back button, subject name Instrument Serif 30 px / 1.12, blurb 400 12.5 px.
  - Two actions side by side: "Practice questions" (filled `#14130F`) and "Resources" (outlined), both height 46, radius 14.
  - Section label "Important topics" — 600 10 px uppercase `#8A8578`.
  - Topic card — radius 16, padding 14, flex row. Left: 22 px checkbox, radius 7 (filled `#0B5F55` + `✓` when done). Right column: name 600 13.5 px; a "High yield" pill for flagged topics (600 9 px uppercase `#D65035` on `rgba(214,80,53,.1)`); a star toggle (`★` `#E8B44A` when saved, `☆` `rgba(20,19,15,.22)` when not); detail 400 11.5 px / 1.55 `#6B675C`; stat line 500 10.5 px `#8A8578` (e.g. "Appeared 9 of last 10 years").
  - Notes: section label "My notes", then a textarea (min-height 96, radius 16, border 1 px `rgba(20,19,15,.12)`, `#FFFDF8`, 400 12.5 px / 1.6) with placeholder "Formulae to remember, mistakes to avoid, pages to revisit…". Notes are keyed by subject and surface on the Progress screen.

### 9. Resources
- **Purpose**: books, video lectures and shared links per subject.
- **Components**:
  - Books: row card with a 38 × 52 spine placeholder (radius 4, `#0B5F55`, 2 px white-alpha stripe 5 px from the left), title 600 13 px, author 400 11.5 px, note 500 10.5 px `#8A8578`.
  - Videos: 56 × 40 thumbnail placeholder (radius 8, `#EDE9E1`) with a CSS play triangle in `#14130F`; title 600 13 px, meta 400 11.5 px.
  - Shared links: 44 px QR placeholder built from a 4 × 4 grid of `#F5F2EC` cells on `#14130F`, title 600 13 px, URL 400 11 px `#8A8578`. The whole row is an `<a target="_blank">`. Two links are wired: `https://q.me-qr.com/9wso1cnw` (shared notes folder) and `https://q.me-qr.com/1y39d5b2` (question bank and past papers) — replace the placeholder QR with a real generated code for each URL.

### 10. Practice
- **Purpose**: graded question practice per subject, plus entry to the timed mock.
- **Components**:
  - Header: title Instrument Serif 30 px, subject line, then the **mock entry card** — radius 18, background `#14130F`, eyebrow 600 9.5 px uppercase `#E8B44A` ("Timed mock test"), title Instrument Serif 19 px `#F5F2EC` ("10 questions · 10 minutes"), meta `rgba(245,242,236,.6)`, trailing `→`.
  - Difficulty row: three equal buttons — label 600 12.5 px, count 500 10 px ("3 questions"); active text `#0B5F55`.
  - Meta row: "Question n of N" and "n correct", both 500 11.5 px `#8A8578`; below, a 4 px progress bar with `#D65035` fill.
  - Question card — radius 20, padding 18; tag 600 9.5 px uppercase `#D65035` (e.g. "MEDIUM · OPERATING SYSTEMS"), stem 500 15.5 px / 1.5.
  - Option row — radius 15, padding 14; 26 px letter tile (radius 8, `#EDE9E1`), text 500 13.5 px. After answering, the correct option gains a `#0B5F55` circle `✓` and a wrong pick gains a `#D65035` circle `✕`.
  - Explanation panel — radius 16, background `#E3EFEC`, border 1 px `rgba(11,95,85,.18)`; verdict 600 11 px uppercase `#0B5F55` ("Correct" / "Not quite"), body 400 12.5 px / 1.6 `#2F4B46`.
  - Advance button — height 50, radius 15, `#14130F`; label "Next question" or "Finish set" on the last item.
  - **Empty state** for subjects with no bank yet: dashed border card (1 px dashed `rgba(20,19,15,.2)`), "Questions coming soon" in Instrument Serif 20 px, explanatory body, and a "Back to syllabus" button.

### 11. Mock test + score report
- **Purpose**: 10 mixed-difficulty questions in 10 minutes, then a per-question review.
- **In-test**: eyebrow "Mock test · <exam>", "Question n of 10" in Instrument Serif 24 px, and a clock pill (padding 9/13, radius 12, `#14130F`, `#F5F2EC` 600 15 px, `m:ss`). Progress bar as in Practice. Options are selectable but never marked right or wrong during the test — the chosen letter tile turns `#0B5F55` with white text. Footer: "Previous" (outlined) plus "Next" (filled `#14130F`) or, on the last question, "Submit test" (`#D65035`). Below: "n of 10 attempted · the test submits itself when the clock runs out."
- **Report**: eyebrow "Score report", headline "n of 10 correct" in Instrument Serif 32 px, then three stat tiles (Score %, Accuracy %, Skipped). Review list: one card per question with a 22 px status circle (`✓` `#0B5F55`, `✕` `#D65035`, `–` `#EDE9E1`/`#8A8578`), the stem, "Answer: …" in 600 11.5 px `#0B5F55`, and the explanation. Footer: "Take another" (filled) and "Back to practice" (outlined).
- **Timer**: 600 s countdown, 1 s interval; at zero the test auto-submits. The interval must be cleared on submit, on restart and on unmount.

### 12. Progress (You)
- **Purpose**: identity, goals, saved material, history, account settings.
- **Components**:
  - Header: 58 px avatar circle, name Instrument Serif 26 px, meta "CSE · NIT Warangal '26 · GATE 2027".
  - Stat grid: 2 × 2 cards — Day streak, Questions solved, Accuracy, Days into plan.
  - **Weekly goal** card: "18 of 28 h" in Instrument Serif 24 px, "% of this week's study target" beneath, `−` / `+` buttons (36 px, radius 11) adjusting the goal in 2 h steps between 6 and 60, and a 6 px progress bar.
  - **Streak reminder** card: title 600 13 px, "Daily at 6:30 am · change" (cycles through 5:30 am, 6:30 am, 8:00 pm, 9:30 pm), and a 44 × 26 toggle (radius 999; on `#0B5F55` with knob right, off `rgba(20,19,15,.16)` with knob left).
  - **Starred topics**: list of saved topics with `★` `#E8B44A`, topic name and parent subject; tapping opens the subject. Empty state: "Tap the star on any topic to keep it here for quick revision."
  - **Notes**: one card per subject with a note, subject name in 600 11.5 px `#0B5F55` and the body beneath. Hidden when empty.
  - **Last 8 weeks**: 120 px tall card containing eight bars (radius 5, `#0B5F55`, current week `#D65035`) with W1–W8 labels.
  - **Completed**: rows with a `#0B5F55` check circle, item name and date.
  - **Account**: two-step verification row with an on toggle and the masked phone; "Sign out" row in `#D65035` (hover border `#D65035`).

### Tab bar
Fixed at the bottom: height 84, background `rgba(245,242,236,.94)` with `backdrop-filter: blur(14px)`, top border 1 px `rgba(20,19,15,.09)`. Five items — Home, Plan, Learn, Practice, You. Each is a 22 px rounded square (radius 7) over a 10 px label; active `#0B5F55`, inactive icon `rgba(20,19,15,.14)` with label `#8A8578`. Subject, Resources and Search map to the Learn tab; the mock test maps to Practice. A 126 × 5 home indicator sits 8 px from the bottom.

## Interactions & Behavior
- **Navigation**: one `screen` value drives the view; tabs and in-screen buttons set it. Detail views (subject, resources, search, mock) keep their parent tab highlighted. Back buttons return to the logical parent, not a history stack.
- **Auth**: password/institute-ID buttons both advance to the 2-step screen. Code validates on the 4th digit; a wrong code clears the field and shows an inline error. Sign out returns to sign-in and clears the code.
- **Onboarding**: branch and exam are single-select. Changing either resets the selected subject index and any in-progress question.
- **Exam switch**: selecting ESE appends a "General Studies & Engineering Aptitude" subject (with its own questions) and, for non-eligible branches, shows the ineligibility notice while still displaying the GATE mapping.
- **Checklists**: schedule blocks and topics toggle done state on tap. Topic completion feeds subject progress in production (the prototype uses static percentages).
- **Practice**: options are inert once answered; the first pick is scored and locked, and the explanation panel appears. Advancing wraps within the current difficulty set and clears the selection.
- **Mock**: free navigation between questions with answers retained; no feedback until submission; auto-submit at 0:00.
- **Search**: live filtering, minimum 2 characters, no debounce needed at this data size.
- **Hover states**: cards and buttons move their border to `#0B5F55`; filled dark buttons move their background from `#14130F` to `#0B5F55`. No transitions are specified — 120–150 ms ease on background/border color is a reasonable production default.
- **Scrolling**: each screen scrolls independently inside the device viewport with hidden scrollbars.
- **Responsive**: the design targets a single phone width. For tablets, keep the max content column at about 480 px and centre it.

## State Management
Single store, all client-side in the prototype:

| State | Type | Purpose |
|---|---|---|
| `screen` | string | Active view: login, otp, onboard, home, plan, learn, search, subject, resources, practice, mock, you |
| `otp`, `otpError` | string, boolean | Verification code entry |
| `branch` | string | Selected engineering branch |
| `exam` | string | Target exam; drives subject list and mock pool |
| `planTab` | "Day" \| "Strategy" \| "Eligibility" | Plan tab |
| `subjIdx` | number | Index into the current subject list |
| `level` | "easy" \| "medium" \| "hard" | Practice difficulty |
| `qIdx`, `picked`, `score` | number, number \| null, number | Practice question position, selection, running score |
| `done` | map of `"XX-i"` → boolean | Completed topics |
| `blocks` | map of index → boolean | Completed schedule blocks |
| `query` | string | Search input |
| `marks` | map of `"XX-i"` → boolean | Starred topics |
| `notes` | map of subject name → string | Per-subject notes |
| `goalHours`, `doneHours` | number | Weekly target and hours logged |
| `remindOn`, `remindIdx` | boolean, number | Reminder toggle and time slot |
| `mockOn`, `mockDone`, `mockIdx`, `mockPicks`, `mockLeft` | boolean, boolean, number, map, number | Mock test session and countdown |

Production data needs: user profile and auth (with real OTP delivery), exam and branch catalogue, syllabus tree (subject → topic, with weight and high-yield flags), question bank keyed by subject and difficulty with explanations, resource lists, per-user progress (topics, notes, stars, streak, hours, mock attempts), and notification scheduling for reminders. Topic keys in the prototype are derived as the first two letters of the subject name plus the topic index — replace with stable server ids.

## Design Tokens

**Colors**
| Token | Value | Use |
|---|---|---|
| Paper | `#F5F2EC` | Screen background |
| Card | `#FFFDF8` | Cards, fields, buttons |
| Ink | `#14130F` | Primary text, dark buttons, streak card |
| Ink 80 | `#3D3A33` | Secondary body text |
| Muted | `#6B675C` | Body copy |
| Muted light | `#8A8578` | Labels, meta |
| Teal (primary) | `#0B5F55` | Accents, progress, active states |
| Teal soft | `#E3EFEC` | Explanation panel, status pills |
| Teal deep text | `#2F4B46` | Text on teal soft |
| Ember | `#D65035` | Alerts, high-yield, current-week bar, submit |
| Ember text | `#7A4234` | Text on ember tint |
| Gold | `#E8B44A` | Streak bars, stars |
| Track | `#EDE9E1` | Progress bar track, letter tiles |
| Line | `rgba(20,19,15,.09)` | Card border |
| Line strong | `rgba(20,19,15,.14)` | Input and outlined-button border |
| Desk | `#E8E4DA` / `radial-gradient(120% 90% at 50% 0%, #F2EEE5, #E4DFD3)` | Presentation surface outside the phone |

**Typography**
- Display: Instrument Serif 400 — 62/40/36/32/30/26/24/22/20/19 px, line-height 0.85–1.2, letter-spacing −0.5 px at large sizes.
- UI: Plus Jakarta Sans 400/500/600/700 — 15.5, 15, 14.5, 13.5, 13, 12.5, 11.5, 11, 10.5, 10, 9.5, 9, 8.5 px.
- Eyebrow/label pattern: 600 10 px, letter-spacing 1.3–1.4 px, uppercase, `#8A8578` (or `#0B5F55` when active).

**Spacing** — 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34 px. Screen gutter is 22 px (28 px on auth screens); card padding 13–20 px; list gap 8–9 px.

**Radii** — 4 (book spine), 6–8 (bars, tiles), 11–12 (small buttons), 13–16 (fields, cards), 18–22 (feature cards), 44/54 (device), 999 (pills, toggles, circles).

**Shadows** — the UI itself is shadow-free; only the device frame uses `0 42px 80px -24px rgba(20,19,15,.45)` plus a 1 px inner white-alpha ring.

## Assets
No binary assets. Everything is CSS or type:
- Fonts: Instrument Serif and Plus Jakarta Sans, both from Google Fonts.
- Book covers, video thumbnails, QR codes, tab icons and the play triangle are CSS placeholders — replace with real assets or the codebase's icon set.
- Avatar is initials on a solid circle.

## Files
- `PrepSmart.dc.html` — the complete interactive prototype (all twelve views, all state, all content). Open it directly in a browser; the left rail has jump buttons for every screen and the verification code is `4129`.

Content included in the prototype that the implementation can reuse as seed data: full topic lists for six CSE subjects and five subjects each for ECE, Mechanical, EEE, Civil, MME and Chemical, plus book and video references and easy/medium/hard questions with explanations for each.
