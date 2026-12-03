# DigiDarts — CS5001 Final Design Report

An automated, camera-scored dartboard. Senior Design, University of Cincinnati, Fall 2026.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names and Project Abstract

| Role | Name | Program | Contact |
| ---- | ---- | ------- | ------- |
| Team member | Evan Heidenreich | Computer Science | heidenen@mail.uc.edu |
| Team member | Nicholas Rigg | Computer Science | riggns@mail.uc.edu |
| Team member | Jacob Curtis | Computer Science | jurtisdev@gmail.com |
| Faculty advisor | Dr. William Hawkins III | Asst. Professor – Educator, CEAS Computer Science | hawkinwh@ucmail.uc.edu |

### Abstract

DigiDarts is an automated dartboard. Two cameras on a mini PC watch a standard bristle board; OpenCV locates each dart tip, maps it to a segment, and game logic scores 501, 301, Cricket and Around the World in real time. A browser scoreboard shows live scores, lets players fix misreads, and Supabase stores match history and player statistics.

*(344 ASCII characters.)*

---

## 2. Project Description

Steel-tip darts is usually scored by hand: someone reads each dart, does the subtraction, and writes it on a chalkboard. That slows play, invites arithmetic errors, and leaves no record of how a player is improving. Commercial electronic boards solve this only for soft-tip darts. DigiDarts keeps a normal bristle board and adds two cameras, a mini PC and a screen, so every dart is scored automatically and every game is saved.

**What it does.** Two Arducam AR0234 global-shutter cameras, mounted in a 3D-printed ring with LED lighting, watch the board. When a dart lands, the **Dart Detector** finds its tip and converts the pixel to a board position in millimetres using a four-landmark homography; the **Score Mapper** turns that position into a segment and multiplier; **Game Logic** applies the rules of the selected game; the **User Interface** shows the live scoreboard; and the **Database** (Supabase) stores throws, games and player statistics. A dart the system is unsure of is held as *unconfirmed* until a player confirms or corrects it, and those images are kept to improve detection later.

**Where it stands (December 2026).** The Docker/FastAPI backend skeleton, the single-camera detection pipeline (calibration, frame-difference detection, tip finding, scoring, live overlay) and 50 passing unit tests are in the repository. The two-camera rig, Game Logic, User Interface and Database integration are the Spring 2027 build.

| Document | Purpose |
| -------- | ------- |
| [Project Description essay](Documents/Essays/Project-Description.md) | Original project topic overview |
| [Team Contract](Documents/Essays/Team_Contract.md) | Meeting cadence, objectives, signatures |
| [Startup Guide](STARTUP.md) | How to run the backend and the computer-vision code |
| [Computer Vision README](computer_vision/README.md) | How the current detector works |

---

## 3. User Stories and Design Diagrams

### 3.1 Design documents

| Document | Contents |
| -------- | -------- |
| [User Stories and Use Cases](Documents/Essays/DigiDarts_User_Stories.md) | Stakeholder map, US-1 to US-5, use cases UC-1 and UC-2, acceptance criteria |
| [Requirements Document](Documents/Essays/Requirements_Document.md) (v0.2) | Glossary, REQ-01 to REQ-15, NFR-01 to NFR-08, MoSCoW, constraints, open questions |
| [Technical Specification](Documents/Essays/Technical_Specification.md) (v0.2) | Architecture, interfaces I1–I7 and R1, payload formats, database schema, API, technology stack |
| [Test Plan](Documents/Essays/Test_Plan.md) | Quality categories, metrics, test cases TC-01 to TC-25 |
| [Ethics & Responsible-Use Statement](Documents/Essays/Ethics_Statement.md) | Privacy, security, licensing, attribution, AI use |

### 3.2 User stories

| ID | Stakeholder | Story (summary) |
| -- | ----------- | --------------- |
| US-1 | Casual player | Each dart is scored automatically as soon as it lands, so play never stops for arithmetic. |
| US-2 | Competitive player | Wins, losses and stats are saved across every game, so improvement is visible. |
| US-3 | Board owner | Problems (camera, lighting, network, computer) are reported, so the board stays operational. |
| US-4 | Database (hidden) | Scores and results are stored and retrievable for future games and stat review. |
| US-5 | Model retraining (hidden) | Corrected and low-confidence darts are saved with the image and confirmed location, so the detector can be retrained on real mistakes. |

### 3.3 Design diagrams

| Level | Diagram | Source |
| ----- | ------- | ------ |
| D0 | High-level design: goal, block diagram, component table, interface table, architecture pattern, decision log | [D0_High_Level_Design.pdf](Design_Diagrams/D0_High_Level_Design.pdf) · [Block_Diagram.drawio](Design_Diagrams/Block_Diagram.drawio) · [Data_Flow_Pattern_Diagram.drawio](Design_Diagrams/Data_Flow_Pattern_Diagram.drawio) · [Client_Server_Pattern_Diagram.drawio](Design_Diagrams/Client_Server_Pattern_Diagram.drawio) |
| D1 | Detailed design of the Dart Detector, Score Mapper and Database: entity-relationship data model (`player`, `game_players`, `games`, `throws`) with keys and indexes; Algorithm 1 (dart detection: frame difference, tip finding, homography calibration, two-camera fusion); Algorithm 2 (score mapping by polar ring and segment math); build-vs-reuse decisions; API contract (`next_detection`, `calibrate`, `score_dart`, Supabase REST requests); payload versioning; technology choices | [D1_Design-Diagrams.pdf](Documents/Essays/D1_Design-Diagrams.pdf) |
| D2 | Detailed design of Game Logic and the User Interface: Algorithm 3 (501), Algorithm 4 (Cricket); component responsibilities including TurnManager; Game Logic data model; edge cases EC-01 to EC-24; Figure D2-1 game and turn state machine; Figure D2-2 UI state machine; design rationale 1–6; peer review PR-01 to PR-08 | [D2_Design_Diagrams.pdf](Documents/Essays/D2_Design_Diagrams.pdf) |

D1 and D2 are consolidated, with later corrections, in the [Technical Specification](Documents/Essays/Technical_Specification.md) sections 2–3. Where they differ, the Technical Specification v0.2 and the [Traceability Matrix](#traceability-matrix) win. In particular, D2's own "Requirements Traceability Table" uses the Week 9 working IDs (FR-1 to FR-10, NFR-1 to NFR-10) with a 1 s latency target and up to 8 players; these were superseded by Requirements Document v0.2 (REQ-01 to REQ-15, NFR-01 to NFR-08, 2.0 s, 1 to 4 players).

### 3.4 Conventions

- **Component names** are the five D0 blocks: **Dart Detector, Score Mapper, Game Logic, User Interface, Database**. The Requirements Document glossary, Technical Specification and this report use exactly these names. The **Local API** is the FastAPI interface inside Game Logic; the **Board Controller** is the Dell mini PC that hosts everything except the Database.
- **IDs:** user stories `US-n`; acceptance criteria `AC-x.y`; functional requirements `REQ-nn`; non-functional `NFR-nn`; constraints `CON-nn`; interfaces `I1`–`I7` plus the retraining store `R1`; test cases `TC-nn`. Requirement IDs are owned by the Requirements Document.
- **Diagram legend (D0):** yellow blocks are external hardware, grey blocks are software inside the mini PC; arrows are labelled with interface IDs.
- **Units and coordinates:** board positions in millimetres from the bull centre, +x right, +y up; times in seconds; confidence 0–1.
- **Data-flow note:** the Part 5 data-flow sketch in D0 was drawn before the block diagram and shows "Game Application" ahead of "Computer-Vision Processing". The authoritative order is the block diagram and Technical Specification section 2: Cameras → Dart Detector → Score Mapper → Game Logic → User Interface / Database.

### 3.5 Components

| Component | Purpose | Interfaces (in → out) | Code / spec | Owner |
| --------- | ------- | --------------------- | ----------- | ----- |
| Dart Detector | Capture frames from both cameras, calibrate pixel → board mm, detect each new dart and locate its tip with a confidence | I1 → I2 | [detector.py](computer_vision/src/detector.py), [calibration.py](computer_vision/src/calibration.py); Tech Spec 3.1–3.2 | Evan |
| Score Mapper | Convert a board position to segment, multiplier and points; flag boundary darts | I2 → I3 | [scoring.py](computer_vision/src/scoring.py); Tech Spec 3.2 | Nick |
| Game Logic | Apply 501/301/Cricket/Around the World rules, manage turns, hold unconfirmed darts, serve the Local API, queue writes offline, write retraining samples | I3 → I4, I5, R1 | [backend/app](backend/app); Tech Spec 3.3, 3.5, 3.7 | Jacob |
| User Interface | Show live scoreboard, status and stats; accept commands (start, confirm, correct, undo, next) | I4, I6 → I7 | Tech Spec 3.3; UI framework open (OQ-05) | Nick |
| Database | Store players, games, throws; compute player statistics | I5 → I6 | Tech Spec 3.4, 3.6 | Evan |

### Traceability Matrix

Rebuilt on 2026-12-01 from Requirements Document v0.2, Technical Specification v0.2 and Test Plan section 6. Every requirement maps to a D0 component and at least one test case; every D0 component, interface and Local API endpoint maps back to at least one requirement (table below the matrix); every test case maps to a requirement.

| Req ID | Requirement (short) | Priority | D0 component(s) | Design element (Tech Spec / code) | Test case(s) | Status |
| ------ | ------------------- | -------- | --------------- | --------------------------------- | ------------ | ------ |
| REQ-01 | Detect each dart, report Segment ≤ 2.0 s | Must | Dart Detector | I1, I2; DartDetection (3.2); `detector.py` | TC-01, TC-04 | Prototype (1 camera) |
| REQ-02 | ≥ 95% correct Segment, 200-Throw set | Must | Dart Detector, Score Mapper | Ring radii and angle rule (3.2); `scoring.py`, `calibration.py` | TC-02, TC-03 | Prototype |
| REQ-03 | 501/301 for 1–4 Players, Bust, double-out, manual Turn advance | Must | Game Logic | Game state snapshot (3.3); `POST /api/game`, `/api/next` (3.5) | TC-05 | Designed |
| REQ-04 | Cricket for 2–4 Players | Should | Game Logic | Cricket marks rules (D2 Algorithm 4) | TC-06 | Designed |
| REQ-05 | Around the World for 1–4 Players | Could | Game Logic | `game_type = around_the_world` (3.4); rules not yet designed | TC-07 | Planned |
| REQ-06 | Create/select/delete Players; Guest play | Must | Database, User Interface | `player` table (3.4); `POST /api/players` (3.5); `POST /player` (3.6) | TC-08 | Designed |
| REQ-07 | Scoreboard update ≤ 1.0 s on every client | Must | Game Logic, User Interface | I4 snapshot pushed over `GET /ws` (3.3, 3.5) | TC-09 | Designed |
| REQ-08 | Correct or undo last Throw in ≤ 3 taps | Must | Game Logic, User Interface | `POST /api/undo`, `/api/manual` (3.5) | TC-10 | Designed |
| REQ-09 | Store results; show 3-dart avg, wins, Checkout % | Should | Database | I5, I6; `throws`, `games`, `player_stats` view (3.4); `POST /throws` idempotent on `throw_id` (3.6) | TC-11 | Designed |
| REQ-10 | Guided Calibration ≤ 5 min with pass/fail | Must | Dart Detector | Four-landmark homography, `calibration.json`; `E_NOT_CALIBRATED` (3.1) | TC-12, TC-04 | Prototype |
| REQ-11 | Detect dart removal, advance ≤ 3 s | Should | Dart Detector, Game Logic | Detector "Cleared" state; `REMOVE DARTS` message (3.3) | TC-13 | Prototype (detector side) |
| REQ-12 | Restore interrupted Game after restart | Should | Game Logic | Local SQLite write queue (2); snapshot reload (I4) | TC-14 | Designed |
| REQ-13 | LEDs on at Game start, off after 10 min idle | Should | Game Logic | Lighting control output — interface not yet in D0 | TC-15 | Planned |
| REQ-14 | Status and fault warnings for the Host ≤ 5 s | Should | Game Logic, User Interface | `status_flags` (3.3); `GET /api/status` (3.5); `E_CAMERA_LOST`, `E_NOT_CALIBRATED` (3.1) | TC-16 | Designed |
| REQ-15 | Hold unconfirmed darts; save retraining samples | Should | Game Logic, Score Mapper | `pending` ScoredDart (3.3); `POST /api/confirm`, `/api/manual` (3.5); retraining store R1 (3.7) | TC-17 | Designed |
| NFR-01 | Scored Throw on screen ≤ 2.0 s p95, 4 clients | Must | Dart Detector, Score Mapper, Game Logic, User Interface | Scoring path I1–I4 never waits on the network (2) | TC-18 | Designed |
| NFR-02 | Local API ≤ 200 ms p95 | Should | Game Logic | FastAPI Local API (3.5) | TC-19 | Designed |
| NFR-03 | Session token on every state-changing request; else 401 | Must | Game Logic, Database | Supabase Auth JWT checked by FastAPI; row-level security (4) | TC-20 | Designed |
| NFR-04 | Frames stay local, deleted ≤ 60 s | Should | Dart Detector | Frames held in memory only over local USB (I1); Ethics Statement privacy table | TC-21 | Designed |
| NFR-05 | 3-hour Session, ≥ 9 of 10 without crash | Must | All | Error behaviour per interface (3.1) | TC-22 | Designed |
| NFR-06 | Recover from camera disconnect ≤ 10 s | Should | Dart Detector | Single-camera mode, confidence cap 0.6, `E_CAMERA_LOST` (3.1) | TC-23 | Designed |
| NFR-07 | 4 of 5 new users start 501 in ≤ 90 s | Should | User Interface | Setup screen (D2 Figure D2-2) | TC-24 | Planned |
| NFR-08 | Score text ≥ 48 px, touch targets ≥ 44 px | Could | User Interface | Scoreboard screen (D2 Figure D2-2); I7 | TC-25 | Planned |

**Reverse check — design element → requirements**

| Design element | Requirements |
| -------------- | ------------ |
| Dart Detector | REQ-01, REQ-02, REQ-10, REQ-11, NFR-01, NFR-04, NFR-06 |
| Score Mapper | REQ-02, REQ-15, NFR-01 |
| Game Logic | REQ-03, REQ-04, REQ-05, REQ-07, REQ-08, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, NFR-01, NFR-02, NFR-03 |
| User Interface | REQ-06, REQ-07, REQ-08, REQ-14, NFR-01, NFR-07, NFR-08 |
| Database | REQ-06, REQ-09, NFR-03 |
| I1 Cameras → Dart Detector | REQ-01, NFR-04, NFR-06 |
| I2 Dart Detector → Score Mapper | REQ-01, REQ-02 |
| I3 Score Mapper → Game Logic | REQ-02, REQ-15 |
| I4 Game Logic ↔ User Interface | REQ-07, REQ-08, REQ-12, REQ-14 |
| I5 Game Logic → Database | REQ-09, REQ-12 |
| I6 Database → User Interface | REQ-09 |
| I7 User Interface → Display | NFR-08 |
| R1 Retraining store | REQ-15 |
| `/ws`, `/api/game`, `/api/next`, `/api/undo`, `/api/manual`, `/api/confirm`, `/api/players`, `/api/status` | REQ-07, REQ-03, REQ-03, REQ-08, REQ-08 and REQ-15, REQ-15, REQ-06, REQ-14 |

Constraints CON-01 to CON-09 are listed with what they rule out in the [Requirements Document](Documents/Essays/Requirements_Document.md#8-inherited-constraints) and [Technical Specification](Documents/Essays/Technical_Specification.md#5-known-constraints).

### 3.6 Design readiness

**Least certain design element: two-camera detection accuracy within the latency budget (REQ-02 with NFR-01; open question Q-1).** The detector so far has only been exercised with one unmounted camera. We do not yet know whether frame differencing plus homography reaches 95% segment accuracy on a CPU-only Dell 760 inside 2.0 s once both 1920 × 1200 streams run together, or how often close or overlapping darts defeat both views (assumption A-3).

**Plan to resolve, January 2027:**
1. Mount both cameras and the LED ring in the 3D-printed fixture; calibrate each camera with the four-landmark procedure (week 1–2).
2. Record a labelled 200-throw data set once, so TC-02 and TC-18 can be re-run on every detector change without re-throwing (week 2–3).
3. Measure accuracy and p95 latency per camera and fused. If latency misses, drop to the 960 × 600 working resolution (CON-01); if accuracy misses, tighten the 8 mm camera-agreement rule and lean on REQ-15 manual confirmation while retraining samples accumulate (week 3–4).
4. Decision point by 2027-01-31: keep, adjust, or re-scope REQ-02's threshold in the Requirements Document, recorded in its change log.

---

## 4. Project Tasks and Timeline

### Fall 2026 (completed)

| Week of | Milestone | Evidence |
| ------- | --------- | -------- |
| 2026-09-03 | Repository created; professional biographies | [team/](team/) |
| 2026-09-08 | Project topic, team contract with advisor | [Project Description](Documents/Essays/Project-Description.md), [Team Contract](Documents/Essays/Team_Contract.md) |
| 2026-09-21 | Docker + FastAPI + OpenCV backend environment; dev container | [STARTUP.md](STARTUP.md), [backend/](backend/) |
| 2026-09-28 | User stories, use cases, acceptance criteria | [User Stories](Documents/Essays/DigiDarts_User_Stories.md) |
| 2026-10-02 | D0 high-level design and diagrams | [Design_Diagrams/](Design_Diagrams/) |
| 2026-10-26 | Single-camera detection pipeline, scoring, calibration, unit tests | [computer_vision/](computer_vision/) |
| 2026-10-30 | Requirements Document and Technical Specification | [Requirements](Documents/Essays/Requirements_Document.md), [Tech Spec](Documents/Essays/Technical_Specification.md) |
| 2026-11-03 | Test Plan | [Test Plan](Documents/Essays/Test_Plan.md) |
| 2026-11-11 | Ethics & Responsible-Use Statement; gitleaks scan | [Ethics Statement](Documents/Essays/Ethics_Statement.md) |
| 2026-11-13 | Advisor deck review | [Advisor Feedback](Documents/Advisor_Feedback.md) |
| 2026-11-16 | Burst MOG2 background-subtraction experiment | `computer-vision-experiments` branch |
| 2026-12-01 | Final design report; documents reconciled | This README |

### Spring 2027 (planned)

| Month | Task | Requirements | Owner |
| ----- | ---- | ------------ | ----- |
| January | Mount two-camera rig; resolve the readiness item (3.6); two-camera fusion | REQ-01, REQ-02, NFR-01, NFR-06 | Evan |
| January | Game Logic: 501/301 rules, TurnManager, unconfirmed-dart flow | REQ-03, REQ-08, REQ-15 | Jacob |
| February | Supabase schema, Auth, offline queue, stats view | REQ-06, REQ-09, REQ-12, NFR-03 | Evan |
| February | User Interface: setup, scoreboard, correction, status screens | REQ-06, REQ-07, REQ-08, REQ-14, NFR-07, NFR-08 | Nick |
| March | Cricket, dart-removal advance, LED control, Around the World | REQ-04, REQ-11, REQ-13, REQ-05 | Jacob, Nick |
| March | System tests TC-01 to TC-25; 3-hour reliability runs | All | Team |
| April | Usability sessions, fixes, expo demo | NFR-07 | Team |

---

## 5. ABET Concerns Essay

The [Design Constraints Essay](Documents/Essays/Assignment%203%20-%20Design%20Constraints%20Essay.pdf) analyses three constraint areas:

- **Economic.** Camera quality trades directly against cost; the camera, mounts and lighting were estimated at about $500, significant for a self-funded project. This drove the decision to seek funding for the Arducam cameras (D0 Decision 4) and the no-paid-services constraint (CON-06).
- **Security.** Wireless camera links could be eavesdropped, so the cameras are wired USB (I1); a hosted web app invites tampering with scores, so scoring runs locally and every state-changing request needs a token (NFR-03). See also the [Ethics Statement](Documents/Essays/Ethics_Statement.md) security and privacy sections.
- **Social.** The product exists for social play; if detection is unreliable or the games are not fun, it has no other use. This is why accuracy (REQ-02) and the ease of starting a game (NFR-07) are tracked as requirements.

---

## 6. PPT Slideshow

**Slides:** [DigiDarts_Presentation.pdf](Documents/Essays/DigiDarts_Presentation.pdf) (Version 2, 12 slides)

| Slide | Content |
| ----- | ------- |
| 1 | Title: purpose and goal |
| 2 | Team and advisor |
| 3 | Project Abstract (high level) |
| 4 | Project Abstract – Low Level: capture, detection (reference-frame differencing, Huber line fitting), scoring, FastAPI back end, Supabase, app |
| 5 | User stories and system overview |
| 6 | Full D0 block diagram |
| 7 | Constraints: accuracy, latency, environment, budget |
| 8 | Progress so far: done, in progress, next |
| 9 | End-of-term goals |
| 10 | Division of work |
| 11 | Expected demo and fallback plan |
| 12 | Q&A |

Version 2 splits the original abstract slide into the high-level (slide 3) and low-level (slide 4) slides that Dr. Hawkins asked for when he reviewed Version 1 on 2026-11-13. See the [Advisor Feedback](Documents/Advisor_Feedback.md) record.

---

## 7. Self-Assessment Essays

Each member's self-assessment essay is submitted individually through Canvas and is deliberately not committed to this repository, because it discusses and rates classmates.

---

## 8. Professional Biographies

- [Evan Heidenreich](team/Evan-Heidenreich-Biography.md)
- [Nicholas Rigg](team/Nicholas-Rigg-Biography.md)
- [Jacob Curtis](team/Jacob-Curtis-Biography.md)

---

## 9. Budget

Project budget cap: $350 from team funds (CON-04).

### Expenses to date

| Item | Qty | Cost | Paid by |
| ---- | --- | ---- | ------- |
| Arducam 2.3MP AR0234 global-shutter USB 3.0 camera (SKU B0495C) | 2 | $150 each ($300) | CEAS |
| Viper bristle dartboard | 1 | $50 | Nick's parents |
| **Total** | | **$350** | |

### Donated or funded items

| Item | Qty | Value (USD) | Source |
| ---- | --- | ----------- | ------ |
| Dell mini form-factor 760 PC | 2 | Donated | Evan's Dad Donated |
| LED light strips | WIP | WIP | WIP |
| 3D-printed camera and light ring | 1 | WIP | WIP |
| Supabase free tier | — | $0 | Supabase |

---

## 10. Appendix

### 10.1 References

- OpenCV — https://github.com/opencv/opencv-python (Apache-2.0)
- NumPy — https://github.com/numpy/numpy
- FastAPI — https://github.com/fastapi/fastapi (MIT)
- Supabase and supabase-py — https://supabase.com/ , https://github.com/supabase/supabase-py (Apache-2.0)
- Vite — https://github.com/vitejs/vite (MIT)
- Arducam AR0234 camera module (SKU B0495C) — https://www.arducam.com/
- World Darts Federation playing rules (board dimensions used in `scoring.py`) — https://www.dartswdf.com/

Full licensing and AI-use disclosure: [Ethics Statement](Documents/Essays/Ethics_Statement.md).

### 10.2 Repository links

- Repository: https://github.com/EvanHeidenreich/DigiDarts
- Final report tag: [`cs5001-final`](https://github.com/EvanHeidenreich/DigiDarts/tree/cs5001-final)
- Commit history: https://github.com/EvanHeidenreich/DigiDarts/commits/main
- Pull requests: https://github.com/EvanHeidenreich/DigiDarts/pulls?q=is%3Apr

### 10.3 Meeting notes

- Weekly advisor meeting, Mondays 2:30–3:00 PM, and weekly team meeting of at least 1 hour — see [Team Contract](Documents/Essays/Team_Contract.md).
- [Meeting Minutes (PDF)](Documents/Essays/Meeting_Minutes.pdf): attendees, tasks, decisions and action items for each recorded meeting.
- [Advisor deck review, 2026-11-13](Documents/Advisor_Feedback.md)

| Date | Week | Attendees | Key decisions |
| ---- | ---- | --------- | ------------- |
| 2026-09-21 | 4 | Team | Keep Docker for development; continue Ubuntu setup on the mini PC |
| 2026-09-23 | 4 | Team | Identified stakeholders (Assignment 4); assigned team roles |
| 2026-09-28 | 5 | Team + Dr. Hawkins | Test several camera angles, distances and mount positions before choosing one |
| 2026-10-04 | 5 | Team | Keep dart-coordinate detection separate from scoring logic; use adjustable mounts for first calibration |
| 2026-10-26 | 9 | Team | Worked on CV code and Assignment 8; choose between a tripod and a wall-mounted 3D-printed arm |
| 2026-11-02 | 10 | Evan + Dr. Hawkins | Detection 100% on 10 throws; mounts clamp to the board sides; 3D print lab will help with the design |
| 2026-11-09 | 11 | Team | Confirmed mount geometry: about 36°, 12–13 in out, 23 in to the board centre |
| 2026-12-01 | 14 | Team + Dr. Hawkins | Spring priority is Game Logic ↔ CV integration, with the database built in parallel; UI design deferred |

### 10.4 Evidence of effort (45 hours per member)


| Member | Design notebook | Hours (Weeks 1–14) | Commits | Main contributions in the repository |
| ------ | --------------- | ------------------ | ------- | ------------------------------------ |
| Evan Heidenreich | [heidenreich_notebook.md](notebooks/heidenreich_notebook.md) | 49 | 19 | Repository setup, Docker/FastAPI backend, dev container, uv environment, computer-vision pipeline, advisor feedback record, final report |
| Nicholas Rigg | [rigg_notebook.md](notebooks/rigg_notebook.md) | 47 | 4 | User stories and use cases, test plan, biographies |
| Jacob Curtis | [curtis_notebook.md](notebooks/curtis_notebook.md) | 56.5 | 7 | D0 diagrams, Requirements Document, Technical Specification, Ethics Statement, optical-flow and background-subtraction experiments |
