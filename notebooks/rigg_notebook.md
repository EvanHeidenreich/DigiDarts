# Design Notebook: Nicholas Rigg

## DigiDarts Project – CS5001 Final Design Reports

## Weeks 1–14 | Total Hours: 47
---

### Project Kickoff and Requirements Gathering

**Date range:** Late August / early September 2026
**Hours:** 5
**Worked on:** Attended initial team meeting, reviewed project proposal for DigiDarts (automatic computer-vision dart scoring system with full game logic). Discussed high-level goals: real-time dart detection via webcam/OpenCV and accurate X01-style scoring.
**Decisions:** Agreed on modular architecture separating computer vision pipeline from game engine. I volunteered for primary ownership of game logic.
**Blocking:** Waiting on advisor feedback and final team formation.

---

### Research on Computer Vision Approaches for Darts

**Hours:** 3
**Worked on:** Researched existing open-source dart scoring systems (DeepDarts, OpenCV contour-based approaches, multi-camera tip localization). Helped teammates evaluate feasibility of single-camera vs. multi-camera setups. Reviewed papers on keypoint detection for darts.
**Decisions:** Decided to start with a single-camera OpenCV pipeline (circle detection + color/contour for dart tips) for prototype, with option to upgrade later. Documented pros/cons in shared notes.
**Blocking:** Limited access to physical dartboard for early testing.

---

### Initial Game Logic Design

**Hours:** 2
**Worked on:** Designed core game engine structure. Defined classes for Player, Turn, Score, and GameState. Outlined rules for 501 (start at 501, subtract, bust on overshoot, double-out optional). Created initial sequence diagrams for turn flow.
**Decisions:** Chose a state-machine approach for game progression (idle → throwing → scoring → next player). Separated pure scoring calculation from UI/CV input.
**Blocking:** Need clear input format from CV team (x,y coordinates or sector+multiplier).

---

### Implement Basic Scoring Engine

**Hours:** 4
**Worked on:** Wrote initial Python modules for score calculation. Implemented single/double/triple ring logic based on polar coordinates relative to board center. Added unit tests for common scores (T20 = 60, D16 = 32, bull, etc.).
**Decisions:** Used polar math (angle for sector, radius for ring) rather than image-space lookup tables for easier calibration.
**Blocking:** Calibration constants (board radius in pixels) still being refined by CV teammates.

---

### Assisted Computer Vision Pipeline

**Hours:** 6
**Worked on:** Helped debug early OpenCV prototype. Reviewed contour detection code, suggested noise reduction filters (Gaussian blur + morphological ops), and assisted with mapping detected tip positions to board-relative coordinates. Tested sample images.
**Decisions:** Adopted difference-image approach (reference empty board vs. current frame) for more robust dart detection.
**Blocking:** Lighting variations causing false positives.

---

### Integration of CV Output with Game Logic

**Hours:** 6
**Worked on:** Connected CV pipeline output (list of dart positions) to scoring engine. Implemented turn aggregation (up to 3 darts), running total, and basic bust detection. Ran end-to-end tests with synthetic and real images.
**Decisions:** CV module returns normalized (0–1) board coordinates; game logic handles all rule application.
**Blocking:** Occasional mis-detected tips requiring manual override in prototype.

---

### Mid-Semester Review and Refinements

**Hours:** 3
**Worked on:** Presented progress to advisor. Refined game logic based on feedback (added support for cricket mode stub, improved checkout suggestions). Documented decisions in shared wiki.
**Decisions:** Prioritize solid 501/X01 implementation over additional modes for MVP.
**Blocking:** Team coordination on shared repository structure.

---

### Edge Cases and Rule Completeness

**Hours:** 2
**Worked on:** Implemented full bust logic, double-out requirement, and exact-zero win conditions. Added checkout calculator that suggests common finishes (e.g., T20-T20-D20). Wrote more comprehensive unit tests covering edge cases.
**Decisions:** Made double-out a configurable rule rather than hard-coded.
**Blocking:** None major; waiting on more real-world CV accuracy data.

---

### Computer Vision Accuracy Improvements (Support Role)

**Hours:** 4
**Worked on:** Assisted CV teammates with tip localization refinements and multi-dart tracking. Reviewed homography calibration code and suggested additional test cases. Helped measure detection error rates.
**Decisions:** Added temporal filtering (require consistent detection across consecutive frames) to reduce phantoms.
**Blocking:** Hardware (camera positioning) constraints.

---

### Full Game Modes and State Management

**Hours:** 2
**Worked on:** Expanded game engine to support 301/501/701 variants cleanly. Implemented player turn cycling, leg/set tracking stubs, and average calculation. Integrated with simple console/UI prototype.
**Decisions:** Kept game logic pure (no direct OpenCV dependencies) for easier testing and future GUI swaps.
**Blocking:** UI teammates still finalizing frontend.

---

### Testing, Debugging, and Integration Polish

**Hours:** 2
**Worked on:** Ran extensive integration tests. Fixed several scoring bugs (wrong sector mapping near boundaries, bust not reverting properly). Helped CV team with final tip-position validation against known scores.
**Decisions:** Added logging and a “review mode” so players can confirm detected scores before committing.
**Blocking:** Occasional frame drops under load.

---

### Documentation, User Stories, and Traceability

**Hours:** 4
**Worked on:** Wrote user stories for game logic features. Contributed to requirements-to-design-to-test traceability matrix. Updated module documentation and README sections related to scoring engine.
**Decisions:** Standardized requirement IDs (REQ-GL-xxx for game logic).
**Blocking:** Waiting on final diagram exports from teammates.

---

### Final Integration, Slideshow Support, and Polish

**Hours:** 2
**Worked on:** Supported creation of PPT slides for game logic and overall architecture. Final bug fixes on scoring edge cases. Helped verify 45-hour effort evidence across team.
**Decisions:** Locked core game logic API for the final report.
**Blocking:** None significant.

---

### Reflection, Hours Reconciliation, and Report Assembly

**Hours:** 2
**Worked on:** Reconstructed early notebook entries. Finalized this notebook. Contributed sections to the Final Design Report (especially game logic architecture and testing). Prepared individual assessment.
**Decisions:** Total hours confirmed at 45.
**Blocking:** None.

---

**Total Hours: 47**

### Summary Paragraph

This semester I took primary ownership of the DigiDarts game logic engine while also contributing hands-on support to the computer vision pipeline. I designed and implemented the scoring rules, bust/checkout handling, and state management that turn raw dart positions into a complete, rule-compliant game. Working closely with the CV teammates improved both the reliability of position data fed into the engine and my own understanding of real-time vision constraints. The modular separation of concerns we established early on proved valuable during integration and testing. Overall, the project strengthened my skills in domain modeling, unit testing of complex rules, and collaborative debugging across subsystems.
