# Design Notebook — Evan Heidenreich

**Project:** DigiDarts · **Team:** Evan Heidenreich, Nicholas Rigg, Jacob Curtis · **Advisor:** Dr. William Hawkins III
**Course:** CS5001 Senior Design, Fall 2026



---

## Week 1 (Aug 31 – Sep 6) 
- **Worked on:** Created the GitHub repository; wrote my professional biography and added Nick's. 
- **Decisions:** Finalized team and began discussing ideas.
- **Hours:** 3
- **Blocking:** N/A

## Week 2 (Sep 7 – Sep 13) 
- **Worked on:** README layout with team biographies and advisor; project overview and team documents; team contract. 
- **Decisions:** Decided to do a Computer Vision DartBoard and began braiunstorming ideas
- **Hours:** 3
- **Blocking:** N/A

## Week 3 (Sep 14 – Sep 20)
- **Worked on:** Repository folder structure (backend, computer_vision, frontend, hardware, docs); README updates; Design Constraints Essay. 
- **Decisions:** Chose our tech stack and began brainstorming implementation and ideas for cameras
- **Hours:** 3
- **Blocking:** N/A

## Week 4 (Sep 21 – Sep 27)
- **Worked on:** Backend environment with Docker, FastAPI and OpenCV; startup guide; computer_vision package structure; VS Code dev container. 
- **Decisions:** 
- **Hours:** 5
- **Blocking:** N/A

## Week 5 (Sep 28 – Oct 4)
- **Worked on:** D0 high-level design; I own the Dart Detector and Database components. User stories review. 
- **Decisions:** Decided instead of A Local LLM to do computer vision we are going to use algorithms.
- **Hours:** 2
- **Blocking:** Figuring out which algorithms we are going to use.

## Week 6 (Oct 5 – Oct 11)
- **Worked on:** D1 data model
- **Decisions:** N/A
- **Hours:** 3
- **Blocking:** N/A

## Week 7 (Oct 12 – Oct 18)
- **Worked on:** D2 Design Model
- **Decisions:** N/A
- **Hours:** 3
- **Blocking:** N/A

## Week 8 (Oct 19 – Oct 25)
- **Worked on:** Created Task list, milestones, and Effort Matrix
- **Decisions:** N/A
- **Hours:** 3
- **Blocking:** N/A

## Week 9 (Oct 26 – Nov 1)
- **Worked on:** Single-camera detection pipeline: four-landmark homography calibration, frame-difference detector with tip finding, scoring geometry, live overlay, unit tests (merged as PR #7). Review of the Requirements Document and Technical Specification.
- **Decisions:** Classical OpenCV instead of a trained model, because no labelled images exist yet — CON-09 
- **Hours:** 6
- **Blocking:** Multi camera dart detection testing.

## Week 10 (Nov 2 – Nov 8)
- **Worked on:** Camera resolution and frame-rate setter for the Arducam; test plan review.
- **Decisions:** Decided that we were going to set manual frame-rates and camera settings. Decided we will be 3D printing camera mounts for board.
- **Hours:** 6
- **Blocking:** Need to figure out Fusion/Autocad to design camera mounts. 

## Week 11 (Nov 9 – Nov 15)
- **Worked on:** Ethics statement; advisor deck review on 2026-11-13. 
- **Decisions:** Accepted advisor feedback to split the abstract slide into high-level and low-level slides. 
- **Hours:** 5
- **Blocking:** N/A


## Week 12 (Nov 16 – Nov 22) 
- **Worked on:** Advisor feedback record MD created
- **Decisions:** N/A
- **Hours:** 2
- **Blocking:** N/A

## Week 13 (Nov 23 – Nov 29) 
- **Worked on:** Thanksgiving; Advisor Assessment
- **Decisions:** N/A
- **Hours:** 1
- **Blocking:** N/A

## Week 14 (Nov 30 – Dec 6)
- **Worked on:** Final design report: merged `main` into the report branch, reconciled requirement IDs across the Requirements Document, Technical Specification and Test Plan, added test cases TC-01 to TC-25, rebuilt the traceability matrix, assembled the README.
- **Decisions:** Made the Requirements Document the single owner of requirement IDs; added REQ-14 and REQ-15 so the status-warning and retraining design elements trace to a requirement; renumbered colliding constraints to CON-07 to CON-09. 
- **Hours:** 4
- **Blocking:** N/A

---

**Total hours (Weeks 1–14):** 49 

## Summary

This semester I contributed a lot of the computer vision design and the repo maintenance. I spent time researching and testing computer vision algorithms where we decided to use Huber Line Fitting and Reference-Frame Differencing. As a team we made design decisions to create the most optimal dart board design. I spent about 49 hours this semester working with my team and on my own time designing and coding key aspects of our project. I spent most of my time with the computer vision and will be finishing that up over winter break so we have ample time to design the 3D printed camera mounts and have enough breathing room if we have to print again. 

