# PrepSmart

A mobile study companion for Indian engineering competitive exams. PrepSmart covers the full preparation loop: two-step sign-in, branch and exam selection, a dated daily schedule, a branch-specific syllabus with high-yield topic notes and resources, graded practice questions, timed mock tests, and streak, goal and progress tracking.

This repository currently holds the **interactive design prototype** — a single self-contained HTML file with twelve working screens and real state — plus a developer handoff document describing how to rebuild it in a production codebase.

## Main features

- **Two-step verification** — email/password or institute ID, followed by a 4-digit SMS code (demo code: `4129`)
- **Onboarding** — pick engineering branch (CSE, ECE, Mechanical, EEE, Civil, MME, Chemical) and target exam
- **Exam picker** — GATE, ESE (UPSC), BARC/ISRO/DRDO; subject lists and mock pools change with the selection, and ESE shows a branch-eligibility notice
- **Daily schedule** — timeline of study blocks with tap-to-complete
- **Study strategies** — five method cards on how to sequence the syllabus
- **Eligibility criteria** — qualification, age, attempts and stages for each exam
- **Syllabus browser** — subjects with weightage and coverage, then topic lists flagged by yield, with per-topic detail and appearance history
- **Search** — live search across subjects and topics in the current branch
- **Practice questions** — easy / medium / hard sets per subject with instant explanations
- **Timed mock test** — 10 mixed questions in 10 minutes, auto-submit, score report with per-question review
- **Resources** — books, video lectures and shared links per subject
- **Streaks** — dedicated screen with month calendar, streak freezes, milestone badges and a friends leaderboard
- **Progress** — weekly hour goal, reminders, starred topics, per-subject notes, eight-week activity chart and completed work

## Technology stack

| Layer | Choice |
| --- | --- |
| Prototype | Single-file HTML with a small component runtime (`support.js`), React under the hood |
| Styling | Inline styles only, no CSS framework |
| Type | Instrument Serif (display) and Plus Jakarta Sans (UI), via Google Fonts |
| Intended production stack | React + JavaScript + HTML/CSS |
| Build tooling | None — the prototype runs directly in a browser |

## Project structure

```
PrepSmart.dc.html                    Complete interactive prototype (all screens, all state, all content)
support.js                           Component runtime the prototype loads
design_handoff_prepsmart/
  README.md                          Full developer handoff: screens, tokens, interactions, state model
  PrepSmart.dc.html                  Snapshot of the prototype bundled with the handoff
  support.js                         Runtime for the snapshot
github.md                            Repository association and sync record
.gitignore
README.md
```

## Requirements

- Any modern browser (Chrome, Edge, Firefox or Safari) — that is all the prototype needs
- An internet connection on first load, for the Google Fonts request
- Node.js 18+ only if you serve the file over HTTP instead of opening it directly

## Installation

```bash
git clone https://github.com/sahithya0586/Prepsmart.git
cd Prepsmart
```

No dependency installation is required.

## Running the app

Open `PrepSmart.dc.html` in a browser, or serve the folder:

```bash
npx serve .
# then open the printed URL and click PrepSmart.dc.html
```

Sign in with any details; the verification code is `4129`. The left rail has jump buttons to every screen.

## Building the app

There is no build step — the prototype is already a runnable artefact. When it is rebuilt as a production React app, the usual commands would be `npm install`, `npm run dev` and `npm run build`; those scripts do not exist yet in this repository.

## Environment variables

None. The prototype holds no secrets, makes no network calls other than the Google Fonts stylesheet, and has no backend. A production build would need variables for the auth/OTP provider, content API and push notifications — add a `.env.example` at that point.

## Notes for implementers

Read `design_handoff_prepsmart/README.md` first. It documents every screen, the exact colour and type tokens, interaction and state behaviour, and the data model needed for a real implementation. The prototype is a design reference, not production code — recreate it using the target codebase's patterns rather than lifting its inline styles.

Content in the prototype is realistic but illustrative: syllabus topics, question banks, book and video references and the two shared resource links should be replaced with reviewed content before release.
