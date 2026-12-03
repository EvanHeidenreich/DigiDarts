# Design Notebook: Jacob Curtis

CS5001 Senior Design | Project: DigiDarts | Team: Evan Heidenreich, Nicholas Rigg, Jacob Curtis | Advisor: Dr. William Hawkins III

## Weekly Entries

### Week 1 (week of Aug 31)
- **Worked on:** Assignment 1, Professional Biography (due Sep 2): contact information, my co-op experience (Crown Equipment, Midmark) and the University of Cincinnati game engine project, and a "Project Sought" section.
- **Decisions:** Named video shader techniques, user interface work, and Linux as the areas I wanted a capstone project to cover.
- **Hours:** 2.5
- **Blocked by:** Nothing.

### Week 2 (week of Sep 7)
- **Worked on:** Assignment 2, Team Formation and Project Description (due Sep 9). The team is Evan Heidenreich, Nicholas Rigg, and me, with Dr. William Hawkins III as advisor. Wrote up the DigiDarts project description: an automated dartboard that uses computer vision to track darts and relays scores to an app/website for 501, 301, Cricket, and Around the World, with player stats. Also worked on the team contract.
- **Decisions:** Chose the DigiDarts project. Team contract terms: meet with the advisor weekly on Mondays 2:30-3:00 PM via Office or Teams, meet as a group at least one hour a week, and test computer vision accuracy in phases (zone by zone, then scoring, then each added game).
- **Hours:** 2
- **Blocked by:** Nothing.

### Week 3 (week of Sep 14)
- **Worked on:** Assignment 3, Advisor Selection and Design Constraints Essay (due Sep 18). The constraints essay covers economic limits (camera and computer-vision hardware cost, roughly $500 in extra purchases), security (wireless camera eavesdropping, and a web app being open to score manipulation), and social constraints (the project is only useful if it works and is fun).
- **Decisions:** Dr. William Hawkins III as advisor. From the essay: wired USB cameras and a locally run app reduce the security risks.
- **Hours:** 2
- **Blocked by:** Nothing.

### Week 4 (week of Sep 21)
- **Worked on:** Assignment 4, User Stories and Use Cases (due Sep 28): a stakeholder map (casual players, competitive players, board owner, the database, and model retraining), an INVEST check, user stories US-1 to US-5, use cases UC-1 (Score a Turn Automatically) and UC-2 (Computer Vision Detects Darts) with bust, checkout, close-darts, and undetermined-position flows, and acceptance criteria AC-1.1 to AC-2.3.
- **Decisions:** Treated the database and model retraining as "hidden" stakeholders so corrected or low-confidence darts get saved for retraining. A dart with confidence below 0.90 is shown as unconfirmed and scores nothing until the player confirms it. Target of 2 seconds from dart landing to score on screen.
- **Hours:** 3
- **Blocked by:** Nothing.

### Week 5 (week of Sep 28)
- **Worked on:** Assignment 5, High-Level System Design, Design D0 (due Oct 2): goal statement, block diagram (two cameras, Dart Detector, Score Mapper, Game Logic, User Interface, Database, display, interfaces I1 to I7), component responsibility table (I own Game Logic; Evan owns Dart Detector and Database; Nick owns Score Mapper and User Interface), interface specification table with a sample I5 payload, data-flow diagram, architecture pattern comparison, and a decision log.
- **Decisions:** Pipeline architecture over client-server. Two cameras over one or three. Ubuntu Linux on the mini PC. Supabase as a hosted database over a local one. Arducam cameras over standard webcams.
- **Hours:** 2.5
- **Blocked by:** Nothing.

### Week 6 (week of Oct 5)
- **Worked on:** Assignment 6, Detailed System Design Part 1, Design D1 (due Oct 8). D1 details the Dart Detector (Evan), Score Mapper (Nick), and Database (Evan): data model, two core algorithms (dart detection and score mapping), build-versus-reuse table, API contract, and technology choices.
- **Decisions:** Throws get their own table, player-game links go through a game_players table, and stats are a computed SQL view. FastAPI over Flask for the local API. A local SQLite queue so scoring never waits on the internet. A web page in Chromium over a desktop toolkit for the front end, with the framework left to D2.
- **Hours:** 3
- **Blocked by:** Wanted to begin the camera Python script but had to wait for the cameras to be delivered.

### Week 7 (week of Oct 12)
- **Worked on:** Assignment 7, Detailed System Design Part 2, Design D2, and Peer Review Notes (due Oct 14). D2 covers Game Logic and the User Interface: Algorithm 3 (501), Algorithm 4 (Cricket), the Game Logic data model, 24 edge cases with design decisions, game/turn and UI state machines, a requirements traceability table with a reverse check, six design rationale entries, and a peer review table from the Onboard Cats team. Started getting the cameras working in Python; this was not committed.
- **Decisions:** Design rationale: Python over C++ for the OpenCV libraries, OpenCV over SimpleCV, a mini PC over a Raspberry Pi, Ubuntu over Windows, a per-dart list over a running total only, and player IDs over player names as the key. Peer review actions assigned to me: PR-01 (make the UI interface two-way), PR-02 (target the mini PC display and truncate long names), PR-05 (add a rationale for the UI state machine).
- **Hours:** 4
- **Blocked by:** Nothing.

### Week 8 (week of Oct 19)
- **Worked on:** Continued getting the cameras working in Python and wrote a basic camera program (basic_camera.py) that opens the camera feed and shows resized frames. Began working on computer vision by researching anomaly detection techniques, which led me to optical flow. Added dense (Farneback) and Lucas-Kanade optical flow experiments built on the OpenCV optical flow tutorial code (committed Oct 25), and tuned the Lucas-Kanade corner detection by testing different quality levels (0.1, 0.3, 0.6, 0.7, 0.9).
- **Decisions:** Chose to try optical flow because anomaly detection research pointed to it and I already knew optical flow algorithms and subtractive masks from earlier video shader work. Ran two basic algorithms from the OpenCV tutorial, Lucas-Kanade and dense optical flow, to compare them. Settled on a corner quality level of 0.6 after 0.9 worked poorly and 0.7 only partly worked.
- **Hours:** 6
- **Blocked by:** Nothing.

### Week 9 (week of Oct 26)
- **Worked on:** Assignment 8, Task List, Milestones, Timeline, and Effort Matrix (due Oct 28): 15 tasks, milestone lists, a timeline table with buffers, an effort matrix, a work breakdown structure, and a risk register. Assignment 9, Requirements Document (v0.1, Oct 28) and Technical Specification Document (v0.1, Oct 29) (due Oct 30). The requirements baseline has 21 requirements (10 Must) with MoSCoW priorities, constraints, and assumptions; the technical specification covers interfaces I1 to I7, data schemas, the local API and Supabase endpoints, the technology stack, constraints, and a traceability matrix. Peer review follow-up PR-05 (UI state machine rationale) was due this week.
- **Decisions:** Task ownership: I took T2 captureFrame(), T12 front-end framework, T13 UI screens, and T14 and T15 for the Social Tab; Evan took the computer vision and Cricket work, and Nick took scoring, database, and 501/301 rules. I also own milestones M1 (hardware assembled) and M5 (interface started) and risk R5 (late or defective parts). In the requirements, Cricket is Should, Around the World is Could, and 501/301 are Must. I own assumption A-3 (two cameras can resolve close darts) and open question Q-2 (bounce-outs and darts that miss the board).
- **Hours:** 5
- **Blocked by:** Nothing.

### Week 10 (week of Nov 2)
- **Worked on:** Assignment 10, Test and Validation Plan Draft (due Nov 4): scope, verification and validation strategy, success criteria, test cases TC-001 to TC-010, test environments, pass/fail criteria, schedule, and definition of done. I own testing for the Game engine and App/website components and am assigned to the Sprint 1, Sprint 2, system, and acceptance test activities. Added a background subtraction and masking experiment and a basic camera Python script (committed Nov 2). Evan added a resolution and fps setter and merged the computer-vision-experiments branch the same day. The background subtraction script (OpenCV MOG2 or KNN, built on the OpenCV tutorial) saves the foreground mask and a cutout of the frame with a transparent background when a key is pressed, and I left an OpenCV non-local means denoising call commented out as an experiment. Peer review follow-ups PR-01 and PR-02 were due this week.

- **Decisions:** Four test layers (unit, integration, system, acceptance). Success criteria include at least 80% of test users completing assigned tasks and a 3-hour session without unrecoverable faults in 9 of 10 runs. Every Must requirement gets at least three test cases. Computer vision: Evan had basic dart detection working and I looked for ways to improve it. I moved away from optical flow and anomaly detection to strict background subtraction using OpenCV, which made it easier to single out darts.
- **Hours:** 8
- **Blocked by:** Nothing.

### Week 11 (week of Nov 9)
- **Worked on:** Assignment 11, Ethics and Responsible-Use Statement (due Nov 11): privacy summary, security summary (including a gitleaks scan on 11/10/2026 over 24 commits that found no leaks), licensing summary (OpenCV, Supabase, FastAPI, Vite), attribution list, and AI-use disclosure. Open items A-3 and Q-2 from the requirements document were due Nov 11. Met with Dr. Hawkins in person on Nov 13 for a 30-minute review of Version 1 of the presentation deck, with Evan and Nick.
- **Decisions:** Supabase Auth with JWT checks on API routes, and a device API key for the vision service; frames are deleted after processing; .env stays out of git. Accepted the advisor's single suggestion: split the Project Abstract slide into a high-level and a low-level slide.
- **Hours:** 5
- **Blocked by:** Nothing.

### Week 12 (week of Nov 16)
- **Worked on:** Assignment 12, Presentation Draft and Documented Advisor Feedback, and Assignment 13, Team Oral Presentation, Recorded Video, and Peer Reviews (both due Nov 18). The advisor feedback record covers the Nov 13 meeting (feedback log, summary of changes, open items); Evan owns finishing the two abstract slides and publishing deck Version 2. Added burst background subtraction that reduces noise in foreground detection (committed Nov 16): after a key press it captures 5 frames, freezes the MOG2 background model so the new dart is not absorbed, keeps pixels that are foreground in at least half the frames, keeps the largest changed region, and saves the averaged color frame with everything else transparent. I wrote this script with Claude's assistance, as noted in its header. Also began and finished work on white balance (bro.py): a gray-world white balance function in LAB color space, applied on a key press with before and after images saved for comparison.
- **Decisions:** Picking up noise when a dart was detected was a problem, so I chose a burst method: capture several frames when a dart is detected and average them into a cleaner final image. For white balance, I found a simple OpenCV algorithm on a Stack Overflow page (https://stackoverflow.com/questions/46390779/automatic-white-balancing-with-grayworld-assumption) and adopted it for basic white balancing of captured frames.
- **Hours:** 10
- **Blocked by:** Nothing.

### Week 13 (week of Nov 23)
- **Worked on:** Assignment 15, Project Advisor Assessments (due Nov 25).
- **Decisions:** None recorded.
- **Hours:** 0.5
- **Blocked by:** Nothing.

### Week 14 (week of Nov 30)
- **Worked on:** Assignment 14, Design Report, Design Notebook, and Team and Self Assessment (due Dec 2), and Assignment 16, ABET Teamwork Survey (due Dec 4).
- **Decisions:** None recorded.
- **Hours:** 3
- **Blocked by:** Nothing.

## Total Hours

**Total: 56.5 hours** (Weeks 1 to 14)

## Summary

Over the 14 weeks I logged 56.5 hours. Most of my time went into the team's course deliverables, where I took part in the DigiDarts design documents from the user stories through the D0, D1, and D2 designs, the task list and timeline, the requirements and technical specification, the test plan, and the ethics statement. In the design I own the Game Logic component and worked on the Game Logic and user interface design in D2. Once the cameras arrived, I got them working in Python and then started on computer vision. I tried Lucas-Kanade and dense optical flow first, then moved to strict background subtraction in OpenCV to single out darts. I added a burst method that averages several frames to reduce noise, and a simple white balance function for captured frames. The main thing that slowed me down was waiting for the cameras to be delivered in Week 6, which delayed the camera Python work until Week 7.
