# LungLens: AI-Based Respiratory Imaging Learning Assistant (CS3014 Phase 4)

Working front end for three core tasks of the CS3014 project (NUCES, Fall 2026):

- **T1** Upload a chest X-ray and see the AI suggestion (Scan tab)
- **T2** Ask the chatbot a quick question about a finding (Learn tab)
- **T3** Do a practice quiz and read why an answer is right or wrong (Practice quiz on Home)

For learning only. LungLens gives no diagnosis and is not a medical device.

## Run it
No install or build step. It is one static file.

1. Download or clone this repository.
2. Open `index.html` in a browser (Chrome on Android or desktop works best). For a local server: `python3 -m http.server 8000` and open http://localhost:8000
3. Optional live URL: push to GitHub and turn on **Settings > Pages > Deploy from branch > main / root**.

## Test login
Email `hira@college.edu.pk` · Password `Radiology1` (mock credentials, checked in the browser only; there is no server).

## What works (and what is simulated)
| Area | Status |
|---|---|
| Login with validation, wrong-password counter, loading state | Working (mock) |
| Home, tabs, Resume, quick actions | Working |
| Upload: file picker, type and size checks, progress, offline pause, retry | Working (upload is simulated; nothing leaves the device) |
| AI-highlighted result, Original / AI overlay, explanation English / Urdu | Working UI; the AI region is a fixed illustration, no model runs |
| 2D viewer: zoom, rotate, slice number | Partly (illustration, no real 3D Slicer data) |
| Chatbot: send, thinking state, offline queue, history | Working with a small built-in answer set |
| Practice library: search and filter, empty state | Working |
| Quiz: 3 sample questions, feedback, score, progress update | Working |
| Profile, language, About, log-out dialog, toast | Partly (Edit profile, Text size, Help are not built) |
| Back end, database, admin screens | Not built |

To test the offline paths: Me tab > **Offline mode (test)**, then upload a scan or send a chatbot question. Turn it off and the queued question is sent.

## States by link
Open `index.html#S-06/error`, `#S-07/empty`, `#S-12/loading`, `#W-off` and similar to see a state directly (used for the report screenshots).

## Design
Figma design system, hi-fi screens and clickable prototype: see the links in the Phase 4 report (Section 1).
Fonts: Inter and Noto Nastaliq Urdu (Google Fonts, SIL OFL). Icons and X-ray pictures are own vector drawings; no stock photos, no icon kit.

## Who built what
| Member | Roll number | Contribution |
|---|---|---|
| Ahmar Ishfaq | 24F-0818 | (to fill in) |
| Nouf | 24F-0743 | (to fill in) |
| Abeer Ashraf | 24F-0762 | (to fill in) |

## Generative AI declaration
The code was written with Claude (Anthropic) from the group's Phase 1 to 3 documents and the Figma design, then tested in a browser. The group must be able to explain every line.

## Secrets
There are no passwords, API keys or credentials in this repository.
