# DigiDarts Test Plan

**Team:** Evan Heidenreich, Nicholas Rigg, Jacob Curtis
**Advisor:** Dr. William Hawkins III

Requirement IDs are those of the [Requirements Document](Requirements_Document.md) v0.2. Sections 1 to 5 group the Must requirements by quality category; [Section 6](#6-test-cases) lists a test case for every requirement (Must, Should and Could), and the [README traceability matrix](../../README.md#traceability-matrix) links each one to its design component.

# Must Requirements by Category

## 1. Functionality

  -----------------------------------------------------------------------
  Requirement ID                      Requirement
  ----------------------------------- -----------------------------------
  REQ-03                              The system shall score 501 and 301
                                      Games for 1 to 4 Players, applying
                                      Bust and double-out Checkout rules,
                                      and shall let a user advance the
                                      Turn manually.

  REQ-06                              The system shall let a user create,
                                      select, and delete Player profiles
                                      and shall support Guest play
                                      without a profile.

  REQ-08                              The system shall let a user correct
                                      or undo the most recent Throw in no
                                      more than 3 taps, with the Game
                                      state recalculated correctly.

  REQ-10                              The system shall provide a guided
                                      Calibration that a Host can
                                      complete in 5 minutes or less and
                                      that yields a pass/fail result.

  NFR-03                              The API Server shall require a
                                      valid session token on every
                                      state-changing request and shall
                                      reject unauthenticated requests
                                      with HTTP 401.
  -----------------------------------------------------------------------

**Metric:** 100% of Must requirements pass their assigned tests.

**Target Threshold:** All required functions work correctly.

**How It Is Measured:** Run test cases and compare results with expected
results.

## 2. Performance

  -----------------------------------------------------------------------
  Requirement ID                      Requirement
  ----------------------------------- -----------------------------------
  REQ-01                              The system shall detect each dart
                                      that lands on the Board and report
                                      its Segment within 2.0 seconds of
                                      the dart coming to rest.

  REQ-07                              The system shall update the
                                      on-screen scoreboard within 1.0
                                      second of a Throw being scored, on
                                      every connected client.

  NFR-01                              The system shall show a scored
                                      Throw on the scoreboard within 2.0
                                      seconds of the dart coming to rest,
                                      at the 95th percentile, with 4
                                      clients connected.
  -----------------------------------------------------------------------

**Metric:** Main operations complete within the required time limits.

**Target Threshold:** 1.0--2.0 seconds, depending on the operation.

**How It Is Measured:** Measure the time required to complete
operations.

## 3. Reliability

  -----------------------------------------------------------------------
  Requirement ID                      Requirement
  ----------------------------------- -----------------------------------
  NFR-05                              The system shall complete a 3-hour
                                      Session with no crash and no
                                      unrecoverable fault in at least 9
                                      of 10 test Sessions.

  -----------------------------------------------------------------------

**Metric:** No critical crashes during testing.

**Target Threshold:** At least 9 out of 10 successful 3-hour test
sessions.

**How It Is Measured:** Run repeated tests and record errors or crashes.

## 4. Usability

  -----------------------------------------------------------------------
  Requirement ID                      Requirement
  ----------------------------------- -----------------------------------
  REQ-06                              The system shall let a user create,
                                      select, and delete Player profiles
                                      and shall support Guest play
                                      without a profile.

  REQ-08                              The system shall let a user correct
                                      or undo the most recent Throw in no
                                      more than 3 taps, with the Game
                                      state recalculated correctly.

  REQ-10                              The system shall provide a guided
                                      Calibration that a Host can
                                      complete in 5 minutes or less and
                                      that yields a pass/fail result.
  -----------------------------------------------------------------------

**Metric:** At least 80% of test users can complete assigned tasks.

**Target Threshold:** At least 80% task completion.

**How It Is Measured:** Observe users completing tasks and collect
feedback.

## 5. Accuracy

  -----------------------------------------------------------------------
  Requirement ID                      Requirement
  ----------------------------------- -----------------------------------
  REQ-02                              The system shall report the correct
                                      Segment for at least 95% of Throws
                                      in a 200-Throw test set covering
                                      all 20 numbers and all multipliers
                                      under standard lighting.

  -----------------------------------------------------------------------

**Metric:** At least 95% correct results.

**Target Threshold:** 95% accuracy across 200 throws.

**How It Is Measured:** Compare system results against known correct
results.

------------------------------------------------------------------------

**Note:** REQ-06, REQ-08, and REQ-10 appear in both Functionality and
Usability because they involve both system capabilities and how users
interact with the system. NFR-03 is categorized under Functionality
because it describes required system behavior, although it is
specifically a security requirement.

------------------------------------------------------------------------

## 6. Test Cases

Levels: **Unit** (automated pytest, no hardware), **Integration** (two or more components, may use recorded frames), **System** (full rig on the Board), **Usability** (observed users), **Inspection** (review of code, config or screen). Status is as of 2026-12-01.

| Test ID | Requirement | Level | Procedure | Pass criterion | Status |
| ------- | ----------- | ----- | --------- | -------------- | ------ |
| TC-01 | REQ-01 | System | Throw 50 darts across the Board; timestamp the moment each dart comes to rest (from video) and the moment the Dart Detector emits its DartDetection. | Every dart detected exactly once, each within 2.0 s. | Planned |
| TC-02 | REQ-02 | System | Throw the 200-Throw set covering all 20 numbers, singles, doubles, triples and both bulls under the LED ring; compare reported Segment with the hand-recorded truth. | At least 190 of 200 (95%) correct. | Planned |
| TC-03 | REQ-02 | Unit | `computer_vision/tests/test_scoring.py`: every segment and ring, segment boundary sides, bulls, labels, calibration round trip. | All tests pass. | Automated, passing |
| TC-04 | REQ-01, REQ-10 | Unit | `computer_vision/tests/test_detector.py`: tip found at the steel point on synthetic frames, flight direction, camera pose, calibration resize and round trip. | All tests pass. | Automated, passing |
| TC-05 | REQ-03 | Unit | Feed scripted ScoredDarts to Game Logic for 501 and 301 with 1 to 4 Players: AC-1.1, AC-1.2, AC-1.3 (bust), double-out Checkout, and manual Turn advance. | Remaining scores, Bust and winner match the expected values in every script. | Planned |
| TC-06 | REQ-04 | Unit | Scripted Cricket Games for 2 to 4 Players: marks on 15-20 and bull, closing at three marks, scoring on closed numbers. | Marks, points and winner match expected values. | Planned |
| TC-07 | REQ-05 | Unit | Scripted Around the World Games for 1 to 4 Players, including misses and hits on the wrong number. | A Player advances only on a hit of the current number. | Planned |
| TC-08 | REQ-06 | Integration | Through the User Interface, create, select and delete a Player; start a Game as a Guest; submit a blank name. | Profile operations persist in Supabase; Guest Game stores no stats; blank name returns 400. | Planned |
| TC-09 | REQ-07 | Integration | With 4 browser clients on `/ws`, inject 50 ScoredDarts and log the receipt time of each state snapshot on each client. | Every client receives every update within 1.0 s. | Planned |
| TC-10 | REQ-08 | Integration | Mid-Turn, correct the last Throw and separately undo it; count taps. | At most 3 taps; Game state equals a replay of the corrected Throws. | Planned |
| TC-11 | REQ-09 | Integration | Play 3 scripted Games; compare three-dart average, win count and Checkout percentage on the stats page with hand calculations; resend one `throw_id`. | Stats match; the resent Throw is stored once. | Planned |
| TC-12 | REQ-10 | System | Three Hosts each run guided Calibration from a cold start using the four-landmark procedure. | Each finishes in 5 minutes or less and sees a pass/fail result. | Planned |
| TC-13 | REQ-11 | System | After 20 Turns, remove the darts and time the advance to the next Player. | Advance within 3 s in all 20 trials; no advance while a dart remains. | Planned |
| TC-14 | REQ-12 | System | Cut power to the Board Controller after Turn N of a Game; restart. | Game restores with all N completed Turns. | Planned |
| TC-15 | REQ-13 | System | Start a Game, then leave the system idle. | LEDs turn on at Game start and off after 10 minutes idle. | Planned |
| TC-16 | REQ-14 | Integration | Unplug one camera, delete the Calibration file, and block network access in turn. | Matching warning shown within 5 s and reported by `GET /api/status`. | Planned |
| TC-17 | REQ-15 | Integration | Inject a DartDetection with Confidence 0.85 and one with camera disagreement; confirm one and correct the other. | No points applied until confirmed; `retrain/<throw_id>.png` and `.json` written for both. | Planned |
| TC-18 | NFR-01 | System | 100 Throws with 4 clients connected; measure rest-to-display time. | 95th percentile at or below 2.0 s. | Planned |
| TC-19 | NFR-02 | Integration | Load-test the Local API non-vision endpoints with 4 concurrent clients for 10 minutes. | 95th percentile response at or below 200 ms. | Planned |
| TC-20 | NFR-03 | Integration | Call every state-changing endpoint with no token, an expired token and a valid token. | 401 without a valid token; success with one. | Planned |
| TC-21 | NFR-04 | Inspection | Review the Dart Detector frame handling and capture network traffic during a 30-minute Game. | No frame data leaves the local network; no frame file older than 60 s with debug off. | Planned |
| TC-22 | NFR-05 | System | Run ten 3-hour Sessions of mixed Games. | At least 9 of 10 complete with no crash or unrecoverable fault. | Planned |
| TC-23 | NFR-06 | System | Unplug and replug one camera mid-Game, 10 times. | Detection resumes within 10 s each time without restarting the Game. | Planned |
| TC-24 | NFR-07 | Usability | Five first-time users are asked to start a two-Player 501 Game without help. | At least 4 of 5 succeed in 90 s or less. | Planned |
| TC-25 | NFR-08 | Inspection | Measure on a 1080p display: current-score font size and touch-target size. | Score text at least 48 px; every touch target at least 44 px. | Planned |

