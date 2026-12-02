# DigiDarts Requirements Document

**Team:** Evan Heidenreich, Nicholas Rigg, Jacob Curtis
**Advisor:** Dr. William Hawkins III
---

## 1. Version and Change Log

| Version | Date | Change | Author |
| ------- | ---- | ------ | ------ |
| 0.1 | 2026-10-28 | Initial consolidation of User Stories, D0, D1, D2 and Week 8 plan into one requirements baseline | Evan Heidenreich, Nicholas Rigg, Jacob Curtis |
| 0.2 | 2026-12-01 | Final-report reconciliation: Source column mapped to the real stories US-1 to US-5; glossary component names aligned with D0 and the Technical Specification; added REQ-14 (system status for the Host, from US-3) and REQ-15 (unconfirmed darts and retraining samples, from US-5) so every design element traces to a requirement; Won't list and CON-06 reconciled with D0 Decision 3 (Supabase free tier) | Evan Heidenreich |

## 2. Purpose and Scope

**Purpose.** This document states what DigiDarts must do and for whom. It is the baseline that the [Technical Specification](Technical_Specification.md) traces to and that the [Test Plan](Test_Plan.md) verifies. Requirement IDs in this document are authoritative; the traceability matrix in the [README](../../README.md#traceability-matrix) is rebuilt from them.

**Product.** DigiDarts is an automated dartboard. Two cameras watch a standard dartboard, computer vision detects where each dart lands, a game engine scores it, and a web app shows the live scoreboard and saves player statistics.

**In scope for this release:**
- Dart detection and segment scoring from two cameras
- Games: 501, 301, Cricket, Around the World (priority differs by mode, see Section 7)
- Player profiles, live scoreboard, manual score correction
- Match history and per-player statistics
- Calibration and lighting control

**Out of scope:** see the Won't list in Section 7.

**Related documents:** [User Stories](DigiDarts_User_Stories.md), [Design Diagrams](../../Design_Diagrams/) (D0 architecture, D1 data model and API contract, D2 detailed design), [Technical Specification](Technical_Specification.md), [Test Plan](Test_Plan.md), [README](../../README.md).

## 3. Stakeholders and User Goals

| Stakeholder | Role | Goal (from Week 4 stories) |
| ----------- | ---- | -------------------------- |
| Player | Throws darts, views score | Play without keeping score by hand; trust the score shown |
| Guest | Plays once, no profile | Start a game in under two minutes with no setup |
| Host / Owner | Sets up and maintains the board | Calibrate quickly, fix misreads, keep the system running |
| Team (developers) | Builds and maintains the system | Clear, testable requirements; modular design |
| Advisor / Instructor | Evaluates the project | Evidence of requirements, design, and testing rigor |

## 4. Glossary

Each term is defined once and used with exactly this meaning in both documents.

| Term | Definition |
| ---- | ---------- |
| Board | The physical Viper dartboard and its mount. |
| Dart | One physical dart thrown at the Board. |
| Throw | One Dart landing on the Board and being detected. |
| Turn | One player's set of up to three Throws before play passes on. |
| Game | One play of a game mode (501, 301, Cricket, Around the World) from start to finish. |
| Segment | One scoring region of the Board, identified by number (1-20, bull) and multiplier (single, double, triple). |
| Bust | A Turn in 501/301 that would take the score below zero (or to one) and is therefore voided. |
| Checkout | Finishing a 501/301 Game by reaching exactly zero with a double. |
| Player | A person with a saved profile. |
| Guest | A person playing without a saved profile; statistics are not stored. |
| Host | The person who operates and configures the system. |
| Calibration | The procedure that maps camera pixels to Board Segments. |
| Detection | The vision step that finds a Dart tip in camera frames. |
| Confidence | A 0-1 score the vision service attaches to a Detection. |
| Correction | A manual change by a user to the Segment of a detected Throw. |
| Board Controller | The Dell mini PC that runs all DigiDarts software at the Board ("Mini Form PC" in D0). |
| Dart Detector | D0 component that captures camera frames, performs Detection, and outputs a DartDetection (I1 to I2). Includes Calibration. |
| Score Mapper | D0 component that converts a Board position in mm to a Segment, multiplier and points (I2 to I3). |
| Game Logic | D0 component that applies game rules to ScoredDarts, maintains Game state, and owns the Local API and offline write queue (I3 to I4, I5). |
| Local API | The FastAPI HTTP and WebSocket interface of Game Logic that the User Interface talks to (I4; Technical Specification 3.5). |
| User Interface | D0 component: the browser page, shown in Chromium kiosk mode, that displays the scoreboard and accepts commands (I4, I6 to I7). |
| Database | D0 component: Supabase (hosted PostgreSQL, free tier) that stores Players, Games, Throws and stats (I5 to I6). |
| Session | A continuous period of use from system start to shutdown. |

## 5. Functional Requirements

Source IDs refer to [DigiDarts_User_Stories.md](DigiDarts_User_Stories.md) (US-1 to US-5) and its acceptance criteria (AC-x.y).

| ID | Requirement | Priority | Source | Verification |
| -- | ----------- | -------- | ------ | ------------ |
| REQ-01 | The system shall detect each dart that lands on the Board and report its Segment within 2.0 s of the dart coming to rest. | Must | US-1, AC-1.1, AC-2.1 | Test |
| REQ-02 | The system shall report the correct Segment for at least 95% of Throws in a 200-Throw test set covering all 20 numbers and all multipliers under standard lighting. | Must | US-1, AC-2.2 | Test |
| REQ-03 | The system shall score 501 and 301 Games for 1 to 4 Players, applying Bust and double-out Checkout rules, and shall let a user advance the Turn manually. | Must | US-1, AC-1.2, AC-1.3 | Test |
| REQ-04 | The system shall score Cricket Games (numbers 15-20 and bull, three marks to close) for 2 to 4 Players. | Should | US-1 | Test |
| REQ-05 | The system shall score Around the World Games for 1 to 4 Players, advancing a Player to the next number only on a hit of the current number. | Could | US-1 | Test |
| REQ-06 | The system shall let a user create, select, and delete Player profiles and shall support Guest play without a profile. | Must | US-2 | Test, Demonstration |
| REQ-07 | The system shall update the on-screen scoreboard within 1.0 s of a Throw being scored, on every connected client. | Must | US-1 | Test |
| REQ-08 | The system shall let a user correct or undo the most recent Throw in no more than 3 taps, with the Game state recalculated correctly. | Must | US-1, AC-2.3 | Test |
| REQ-09 | The system shall store completed Game results and show each Player their three-dart average, win count, and Checkout percentage. | Should | US-2, US-4 | Test, Demonstration |
| REQ-10 | The system shall provide a guided Calibration that a Host can complete in 5 minutes or less and that yields a pass/fail result. | Must | US-3 | Demonstration |
| REQ-11 | The system shall detect dart removal after a Turn and advance to the next Player automatically within 3 s of the last Dart being removed. | Should | US-1, AC-1.2 | Test |
| REQ-12 | The system shall restore an interrupted Game, losing no completed Turn, after the Board Controller restarts. | Should | US-4 | Test |
| REQ-13 | The system shall switch the LED lighting on at Game start and off after 10 minutes of inactivity. | Should | US-3 | Demonstration |
| REQ-14 | The system shall show the Host the status of each camera, Calibration, and Database sync, and shall display a warning within 5 s of a camera being lost, Calibration missing, or Database writes failing. | Should | US-3 | Test |
| REQ-15 | The system shall hold any Throw with Confidence below 0.90, or on which the two cameras disagree, as unconfirmed (no points applied) until a user confirms or enters it, and shall save each confirmed or corrected such Throw with its image crop and confirmed Segment for model retraining. | Should | US-5, AC-1.4, AC-2.3 | Test |

## 6. Non-Functional Requirements

| ID | Category | Requirement | Priority | Source | Verification |
| -- | -------- | ----------- | -------- | ------ | ------------ |
| NFR-01 | Performance | The system shall show a scored Throw on the scoreboard within 2.0 s of the dart coming to rest, at the 95th percentile, with 4 clients connected. | Must | US-1, AC-1.1 | Test |
| NFR-02 | Performance | The Local API shall answer non-vision requests within 200 ms at the 95th percentile on the local network with 4 clients. | Should | US-1 | Test |
| NFR-03 | Security | The Local API shall require a valid session token on every state-changing request and shall reject unauthenticated requests with HTTP 401. | Must | US-4 | Test |
| NFR-04 | Security / Privacy | The system shall keep camera frames on the Board Controller, never transmit them off the local network, and delete them within 60 s unless debug mode is on. | Should | US-4 | Inspection, Test |
| NFR-05 | Reliability | The system shall complete a 3-hour Session with no crash and no unrecoverable fault in at least 9 of 10 test Sessions. | Must | US-3 | Test |
| NFR-06 | Reliability | The Dart Detector shall recover from a camera disconnect and reconnect within 10 s without restarting the Game. | Should | US-3 | Test |
| NFR-07 | Usability | At least 4 of 5 first-time users shall start a 501 Game for two Players without help in 90 s or less. | Should | US-1 | Usability test |
| NFR-08 | Usability | The scoreboard shall be legible at 3 m (current score in text at least 48 px on a 1080p display), and all touch targets shall be at least 44 px. | Could | US-1 | Inspection |

Thresholds are the team's current targets. The least certain is REQ-02 together with NFR-01 (95% accuracy inside a 2.0 s budget on a CPU-only mini PC); see Open Question Q-1 and the readiness section of the README.

## 7. MoSCoW Summary

Of 23 requirements, 10 are Must (about 43%).

**Must (MVP):** REQ-01, REQ-02, REQ-03, REQ-06, REQ-07, REQ-08, REQ-10, NFR-01, NFR-03, NFR-05

**Should:** REQ-04, REQ-09, REQ-11, REQ-12, REQ-13, REQ-14, REQ-15, NFR-02, NFR-04, NFR-06, NFR-07

**Could:** REQ-05, NFR-08

**Won't (this release):**
- Native iOS/Android apps (browser access only)
- Paid cloud services, or any hosted backend other than the Supabase free-tier Database (D0 Decision 3)
- Game modes beyond the four listed
- More than 4 Players per Game
- More than two cameras, or any change to the Board beyond the 3D-printed camera and light mounts
- Outdoor use or use in uncontrolled lighting
- Tournament brackets and leagues
- Voice control and audio commentary

## 8. Inherited Constraints

| ID | Constraint | Origin |
| -- | ---------- | ------ |
| CON-01 | Software shall run on Dell mini form-factor 760 PCs; no discrete GPU can be assumed. | Hardware on hand |
| CON-02 | Imaging shall use two Arducam AR0234 USB 3.0 cameras (SKU B0495C). | Hardware on hand |
| CON-03 | The Board is a standard Viper dartboard with a 3D-printed camera and light ring; the Board itself is not modified. | Hardware on hand |
| CON-04 | Total project budget shall not exceed $350. | Week 3 essay |
| CON-05 | Source shall live in the team GitHub repository; requirements, priorities and traceability shall be the team's own work. | Course policy |
| CON-06 | Scoring (I1 to I4) shall run entirely on the local network; the only off-board service is the Supabase free-tier Database, and no paid cloud services are used. | Week 3 essay, D0 Decision 3 |
| CON-07 | The Board Controller shall run Ubuntu Linux. | D0 Decision 2 |
| CON-08 | The Database shall fit the Supabase free plan (500 MB; project pauses after 7 days idle). | D0 Decision 3 |
| CON-09 | No labeled dart images exist at the start of the project, so detection cannot rely on a trained model at launch. | Technical Specification 5 |

## 9. Assumptions and Open Questions

| # | Type | Item | Owner | Due |
| - | ---- | ---- | ----- | --- |
| A-1 | Assumption | Indoor lighting from the LED ring is consistent enough for the REQ-02 accuracy target. | Evan Heidenreich | 2026-11-04 |
| A-2 | Assumption | Players and clients are on the same local network as the Board Controller. | Nicholas Rigg | 2026-11-04 |
| A-3 | Assumption | Two cameras are enough to resolve the Segment of darts that overlap or sit close together. | Jacob Curtis | 2026-11-11 |
| Q-1 | Open question | Is 95% Segment accuracy achievable on the Dell 760 within the 2.0 s latency budget? | Evan Heidenreich | 2026-11-11 |
| Q-2 | Open question | How do we handle bounce-outs and darts that fall off the Board? | Jacob Curtis | 2026-11-11 |
| Q-3 | Open question | How is a session token issued to a Guest? | Nicholas Rigg | 2026-11-04 |
