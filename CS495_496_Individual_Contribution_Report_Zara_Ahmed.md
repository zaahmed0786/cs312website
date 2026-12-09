# CS 495/496 — Individual Contribution and Professional Practice Report

> **Individual submission.** Complete this file yourself. Replace every bracketed prompt with your response and delete instructions in *italics* only after you have answered them. Use direct links to GitHub **issues, commits, pull requests, and reviews** (not just the repository homepage). Do not change or reconstruct historical stand-up text.

**Student:** Zara Ahmed

**Team / project:** Multi-User Physological Gaming/Computing  

**Repository:** [CS495-MultiUserPhysioGaming](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming)

**Report submitted:** 12/9/2026

**Evaluation period for Section 1:** October 6–22, 2026 (plus the next follow-up meeting if required to verify the final commitment)

## Instructions

This report helps the instructor evaluate **your individual contribution**, not merely the team's activity. Explain what **you** did, what happened to your commitments, why your technical work mattered, and how accurately your records reflect that work.

- **Evidence:** Include a direct URL or GitHub reference for every supported claim. Link the exact commit, PR, issue, code review, or meeting. For work performed outside GitHub, identify the artifact and explain why it is not in the repository.
- **Original records:** In Section 1A, **paste the exact text of your own entry from each stand-up template**, including its planned work, reported completed work, blockers, and evidence. Do **not** polish, backfill, or retroactively edit the original wording. If a required stand-up or your entry is absent, say **Missing** and explain in Section 1C.
- **Scope:** Section 1 covers the October 6–22 stand-up review window; Sections 2–5 may draw on relevant work across the semester.
- **Brevity:** Use tables for evidence and **2–4 sentences per short answer**. Give concrete details rather than vague statements.
- **Individual responsibility:** Distinguish your work from shared implementation, inherited code, and AI-assisted work. A PR or issue assigned to you is not proof you personally completed all of it.
- **Technical contributions:** The three contributions in Section 2 must be substantive software engineering work. Documentation-only changes and predominantly HTML/CSS styling do **not** qualify.
- **Integrity:** Cite only real evidence. State plainly where evidence is absent or work was incomplete. The instructor will compare the report with repository records and other assessments.

### Stand-up scheduling note

The expected rhythm is **Tuesday, Thursday, and one additional team-selected meeting between Thursday and the following Tuesday**. October 6–22 includes **three Tuesdays (Oct 6, 13, 20), three Thursdays (Oct 8, 15, 22), and two intervening additional meetings**—**eight meetings within those dates**. The third additional meeting falls **after October 22 and before October 27**. Include that ninth meeting **if required by your course schedule**, and use it to verify commitments from October 22. Do not invent dates or entries to reach a count.

---

## 1. Stand-Up Consistency and Follow-Through (25%)

### 1A. Original stand-up records

*Complete one record for each actual meeting in the review window. Duplicate or remove the optional ninth record only as directed. Paste the **full, verbatim text of your individual contribution** to the stand-up template, including any original links and statements such as “none.” If your template uses different field names, retain its exact text and formatting.*

#### Meeting 1 — Tuesday, October 6
- **Meeting issue URL:** [STANDUP 15](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/67)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:**   Get approval & merge previous PR; Read up & begin training with Phaser\
**Outcome:** Completed.\
**Evidence:** Merged PR & Downloaded Phaser\
**Since the last stand-up:** Merged PR & Read up on some Phaser documentation; Discussed character sprites and level mechanics with team\
**Next commitment:** Continue reading up on Phaser; Documentation on game resolution & similar planning specs; Talk with Crawford & updates; Look into Player Naming System Issue\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:** N/A]

- **Supporting URLs referenced or available:** [Closed Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/62), [Closed PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/63), [New Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68)

#### Meeting 2 — Thursday, October 8
- **Meeting issue URL:** [STANDUP 16](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/76)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:**   Continue reading up on Phaser; Documentation on game resolution & similar planning specs; Talk with Crawford & updates; Look into Player Naming System Issue\
**Outcome:** Completed.\
**Evidence:** Merged docs PR #74 & Crawford's approval \
**Since the last stand-up:** Worked on game resolution docs, Got Crawford's approval on our progress so far, and skimmed Player Naming Issue to work on over the weekend\
**Next commitment:** Work on Player Naming Issue\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:** N/A]

- **Supporting URLs:** [Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68), [Game Res. Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/74), [Game res. PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/75)

#### Meeting 3 — Team-selected meeting between October 8 and 13
- **Actual date:** October 12
- **Meeting issue URL:** [STANDUP 17](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/78)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Work on Player Naming Issue\
**Outcome:** Got majority of the work done; still working on some bugs.\
**Evidence:** \
<img width="356" height="187" alt="Image" src="https://github.com/user-attachments/assets/a873dfcc-13fb-4e70-869b-664c42570d65" />\
**Since the last stand-up:** Worked on player naming issue to include namePrompt container & keeping in mind sessionStorage\
**Next commitment:** Continue working on the player naming issue; be mindful of upcoming merge conflicts\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:** AI Helped with planning and debugging the code.]

- **Supporting URLs:** [Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68)

#### Meeting 4 — Tuesday, October 13
- **Meeting issue URL:** [STANDUP 18](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/83)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Be mindful of upcoming merge conflicts\
**Outcome:** In the upcoming PRs, I noted down which files would have merge conflicts with mine (mainly index.ts) and decided to wait on making my PR to update it in accordance with the new features\
**Evidence:** Created an "old" folder with my previous work, waiting for PRs to be approved to make sure I handle the merges properly\
**Since the last stand-up:** Discussed soft upcoming deadlines/where we want to be in the upcoming weeks, checked potential conflicts, noted to add default name feature (Player 1-8), discussed with Cyber about rate limiting for private rooms\
**Next commitment:** Continue working on the player naming issue to include default names\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:**  AI Helped with planning and debugging the code.]

- **Supporting URLs:** [Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68)
  
#### Meeting 5 — Thursday, October 15
- **Meeting issue URL:** [STANDUP 19](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/91)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Continue working on the player naming issue to include default names\
**Outcome:** First attempt at default names\
**Evidence:** Got default names for players 1-8 working.\
**Since the last stand-up:** Got default names working, discussed resolution, necessary game sprites (key, flag), level completion potential issue, discussed sponsor meeting time \
**Next commitment:** Create PR for approval by fixing bugs with my player naming codes; Look through the current level demo more thoroughly for future implementations\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:**  AI Helped with planning and debugging the code.]

- **Supporting URLs:** [Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68), [Naming PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95)

#### Meeting 6 — Team-selected meeting between October 15 and 20
- **Actual date:** [October 19]
- **Meeting issue URL:** [STANDUP 20](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/96)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Create PR for approval by fixing bugs with my player naming codes; Look through the current level demo more thoroughly for future implementations\
**Outcome:** PR #95\
**Evidence:** PR #95\
**Since the last stand-up:** Got the name system working on localhost on my end.\
**Next commitment:** Finish #68 \
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:**  AI Helped with planning and very much debugging the code.]

- **Supporting URLs:** [Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68), [Naming PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95)

#### Meeting 7 — Tuesday, October 20
- **Meeting issue URL:** [STANDUP 21](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/102)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Finish #68 \
**Outcome:** PR #95\
**Evidence:** PR #95 Merged\
**Since the last stand-up:** Merged PR, Sent email out to Simeon (future project contact) as Crawford requested\
**Next commitment:** Start working on Level Editor issue\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:**  AI Helped with planning and debugging the code.]

- **Supporting URLs:** [[Naming Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68), [Naming PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95), [Level Editor Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101)

#### Meeting 8 — Thursday, October 22
- **Meeting issue URL:** [STANDUP 22](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/109)
- **Original stand-up entry (verbatim):**

  > [## Stand-Up Update — Zara\
**Previous commitment:** Start working on Level Editor issue\
**Outcome:** Recreated Level 1 in LDTK\
**Evidence:** \
<img width="472" height="283" alt="Image" src="https://github.com/user-attachments/assets/88b4187c-6179-4db7-aa1f-836a30e58aaf" />\
<img width="576" height="233" alt="Image" src="https://github.com/user-attachments/assets/432c49b9-9f77-441d-92de-ff73f46e3c71" />\
**Since the last stand-up:** Recreated Level 1, Setup meeting with Simeon, Spoke with Crawford (said it looks good so far, offered the suggestion of making it an auto-runner)\
**Next commitment:** Work on LDTK Issue, Finish PPT section & some basic formatting; Make Tile Textures\
**Blockers / dependencies:** N/A\
**Collaboration / help:** N/A  \
**Material AI use:**  AI Helped with planning and debugging the code.]

- **Supporting URLs:** [Level Editor Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101)

#### Meeting 9 — Team-selected meeting between October 22 and 27 (if required)
- **Actual date:** [Not required]
- **Meeting issue URL:** [Not required]
- **Original stand-up entry (verbatim):**

  > [Not required]

- **Supporting URLs:** [Not required]

### 1B. Commitment-to-outcome tracking

*Create **one row per specific commitment**, not merely one per meeting. Compare the **planned work stated at one meeting** against the work accomplished **by the next meeting**. Quote or closely identify the original commitment without changing its meaning. If you made no specific commitment, write that explicitly. For October 22 commitments, use the next scheduled meeting or mark “Not yet verifiable” and explain.*

| Date promised | Planned work / commitment (from stand-up) | Next meeting date | Outcome | Evidence of actual work (direct links) | Explanation if partial, late, replanned, or unverified |
|---|---|---|---|---|---|
| [Oct 6] | [Reading up on Phaser] | [Oct 8] | [Completed] | [No direct documentation, but relevance in [#65](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/65)] | [Reading up on a framework didn't require explicit documentation, but the relevance was for our future use of the framework in the example issue] |
| [Oct 6] | [Documentation on game resolution & similar planning specs] | [Oct 8] | [Completed] | [[Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/74), [PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/75)] | [Completed on Oct 8, Merged on Oct 12 after review] |
| [Oct 6] | [Talk with Crawford & Updates] | [Oct 8] | [Completed] | [N/A] | [We just talked to him after class. No major critiques, and he otherwise said it looked good so far and just to keep going and finish. Appreciated pivot from Unity.] |
| [Oct 6] | [Look into player naming issue] | [Oct 8] | [Completed] | [[Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68)] | [Assigned to Issue, looked over requirements] |
| [Oct 8] | [Work on Player Naming Issue] | [Oct 12] | [Completed] | [[Eventual PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95) <img width="356" height="187" alt="Image" src="https://github.com/user-attachments/assets/a873dfcc-13fb-4e70-869b-664c42570d65" /> ] | [At this point, I eventually switched to a new branch. But, the evidence is instead visible in the screenshot.] |
| [Oct 12] | [Continue working on player naming issue] | [Oct 13] | [Completed] | [[Eventual PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95)] | [Once again, my work was on a depricated branch up to this point.] |
| [Oct 12] | [Be mindful of upcoming merge conflicts] | [Oct 13] | [Completed] | [N/A] | [Personal Notes on which files would have conflicts (index.ts), Mistakenly didn't note the blocker in the blocker section] |
| [Oct 13] | [Continue working on the player naming issue to include default names] | [Oct 15] | [Completed] | [N/A] | [Got default names working for 1-8 players, no evidence plainly visible except in the final PR (unpublished commit a this point I believe)] |
| [Oct 15] | [Create PR for approval by fixing bugs with my player naming codes] | [Oct 19] | [Completed] | [[PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95)] | [N/A] |
| [Oct 15] | [Look through the current level demo more thoroughly for future implementations] | [Oct 19] | [Completed] | [N/A] | [Just reviewed the current level code more thoroughly for understanding] |
| [Oct 19] | [Finish #68] | [Oct 20] | [Completed] | [[PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95), [Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68)] | [Didn't include blocker for approval by mistake in standup entry] |
| [Oct 20] | [Start working on Level Editor issue] | [Oct 22] | [Completed] | [[Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101), <img width="472" height="283" alt="Image" src="https://github.com/user-attachments/assets/88b4187c-6179-4db7-aa1f-836a30e58aaf" />, <img width="576" height="233" alt="Image" src="https://github.com/user-attachments/assets/432c49b9-9f77-441d-92de-ff73f46e3c71" />] | [N/A] |
| [Oct 22] | [Work on LDTK Issue] | [Oct 26] | [Completed/Not Yet Verifiable] | [N/A] | [Outside the review window] |
| [Oct 22] | [Finish PPT section & some basic formatting] | [Oct 26] | [Completed/Not Yet Verifiable] | [N/A] | [Outside the review window] |
| [Oct 22] | [Make Tile Textures] | [Oct 26] | [Completed/Not Yet Verifiable] | [N/A] | [Outside the review window] |

**Totals for the review window** (count commitments, not meetings):

| Measure | Number |
|---|---:|
| Commitments made | [15] |
| Completed by the next stand-up | [12] |
| Partially completed | [0] |
| Not completed | [0] |
| Replanned | [0] |
| Not yet verifiable (end of window) | [3] |
| Required stand-ups with your entry | [8] of [8, or 9 if ninth required] |

### 1C. Reflection (2–4 sentences per question)

1. **Consistency:** How regularly did you make meaningful progress between meetings? Describe any gaps and why they occurred.  
   I would say I regularly made meaningful progress between meetings as I consistently kept up with my commitments. There were some that were a bit vague, but I completed them as reasonable with my team's approval.
2. **Follow-through:** What pattern do your outcomes show? Did you consistently meet what you committed to do?  
   I do think I consistently meet what I committed to, but since I was unfamiliar with GitHub at this point, my commits and branches were unpublished up to the point of creating a PR for the most part. The pattern for a bit was a bit vaguer than I'd prefer in hindsight, but the goal was accomplished overall.
3. **Missed or delayed commitment:** Identify your most significant unmet or delayed promise. How did you tell the team and what happened next?  
   There is no major delayed commitment during this period for me, but if it were to happen, then I would have told the team my sincerest apologies, why the delay occurred, and what my new estimated time line was. I would ensure I have a better estimate if possible to focus on the issue.
4. **Adequacy of contribution:** Given your assigned work and the project's needs, did you accomplish enough during this period? Support your answer with particular evidence, and identify any work your stand-ups did not adequately document.  
   Yes, I believe I did accomplish enough during this period. I completed the player naming issue, pieces of documentation, and began work on the level editor that we would pivot to. Some administrative work was left out of the commitments as they ended up happening in the moment such as meeting with Simeon and/or Crawford again (who essentially said it looked good for the most part so far).

---

## 2. Three Significant Technical Contributions (35%)

*Complete **three records**. Each must involve substantive technical work, **not documentation-only or primarily HTML/CSS**. You may refer to the same work in later sections without repeating all details. Explicitly identify any use of AI-generated code and what you independently understood, changed, and tested.*

### Contribution 1 — [Technical title]

| Evidence / description | Your response |
|---|---|
| Product backlog item / issue | [Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/68) |
| Your commit(s) | [Majority Commit](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95/changes/ce33d6887514fda1ff6e87a3f14137fba1fd95f0) |
| Pull request(s) | [PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/95) |
| Code location(s) | [physio-park.ts, pong.ts, index.ts, lobby.ts, LobbyState.ts, LobbyRoom.ts, PhysioParkRoom.ts, PonRoom.ts, displayName.ts] |
| Current status | [Deployed] |
| Work ownership | [Primarily mine & AI-assisted; Ansel helped with a bug fix] |
| Technical category | [Substantive UI Logic] |

1. **Purpose and ownership:** What problem did this solve, and what did you personally implement?  
   We needed a player naming system that would help identify players within the lobby. I implemented the name prompt, storing the name for the session, their visibility in the lobbies, and the default names when no name is manually entered. 
2. **Technical understanding:** How does your implementation work? Name important code components.  
   I did display name validation fucntion for the correct length and whtiespace qualifiers, a modal overlay for the name prompt, the sessionStorage.(etc) for saving the display name, and making sure it was visible in the rest of the lobby UI. I was new to typescript, so there was bit of a learning curve, but it did end up working on my localhost at the end. 
4. **Engineering judgment:** What challenge, tradeoff, or decision mattered most?  
   Typescript itself was a challenge for me, but I would say the session storage and integration with the existing UI mattered quite a bit as well. Another important part was the shared validation and association with the sessionID for host/ready status.
5. **Verification and significance:** How did you check it worked, and why did it matter to the project?  
   I checked that it worked in my local host with manual testing. It mattered to the project because the game itself was collaborative & multiplayer, so having player name distinction is important.

### Contribution 2 — [Level Loader Terrain & Collision]

| Evidence / description | Your response |
|---|---|
| Product backlog item / issue | [Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101) |
| Your commit(s) | [Commit 1](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/98f5f9618793927b6600d1bc9e108d6930730ffa), [Commit 2](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/599d4c546ff4fb5dfe8c10e5c3aad59a317e403e), [Commit 3](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/80ef1021f83253374b5fc49207714fa9cef4d0db), [Commit 4](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/a13b418266eeca61065bac921459882412bd6868) |
| Pull request(s) | [PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes) |
| Code location(s) | [ldtkloader.ts, types.ts, physioParkLevel.ts] |
| Current status | [Deployed] |
| Work ownership | [Mine & AI-assisted] |
| Technical category | [Parser] |

1. **Purpose and ownership:** e. This loader involved parsing all three layers withing the level editor, but I worked on them in sections which results in the split of the contribution for the Terrain & Collision. Largely, it converts the JSON export from LDTK to a ResolvedPhysioParkLevel object for the game, and these layers are parsed for rendered graphics and level hitboxes.
2. **Technical understanding:** For the collision, the code loops over the the IntGridCSv to populate the boolean grids for each int type while also dealing with merging vertical rects and horizontal rects. This is its own layer in LDTK, while the Terrain Layer maps each tile entry to a LevelTile object. This coordinates the source tileset image and the end placements.
3. **Engineering judgment:** The decision was made to have the layers parsed separately to the entities layer for clarity. Also, the decision to merge the rects was to aid in optimizing the loading so there's less waitime in the gameplay.
4. **Verification and significance:** This was verified through manual testing and making sure npm tests work fine for integration. This is significant because it was necessary for parsing the level cleanly with suitable graphics editing as well.

### Contribution 3 — [Technical title]

| Evidence / description | Your response |
|---|---|
| Product backlog item / issue | [Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101) |
| Your commit(s) | [Commit 1](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/98f5f9618793927b6600d1bc9e108d6930730ffa), [Commit 3](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/80ef1021f83253374b5fc49207714fa9cef4d0db), [Commit 4](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes/a13b418266eeca61065bac921459882412bd6868)|
| Pull request(s) | [PR](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/149/changes), [Commit 5](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/commit/cb4c347b44be9624e0711b57db6ecda18d3eb8aa#diff-bbeb003a86fccb72fe0395fd9abef941adaadf1b1792b885f1320f8642f01a53) |
| Code location(s) | [ldtkloader.ts, physioParkLevel.ts]] |
| Current status | [Deployed] |
| Work ownership | [Mine & AI-assisted] |
| Technical category | [Parser] |

1. **Purpose and ownership:** I wrote the loader and edited the types.ts and physioParklevel.ts as necessary with AI assistance in debugging and organizing the code. This part of the loader is the entity lookup & parsing alongside its intended functionality. It's purpose is to support the entities placed within the level with their functionality for smooth gameplay.  
2. **Technical understanding:** The ent.__identifier types supports all available entities (and there pixel positions/coordinates) within the LDTK JSON with added conditions for the entities of which there can only be one of (the goal flag, the button, etc.). This also takes care of the linked entities to capture target destination or target entity IDs. The spawn point is parsed to let the players load in the intended area and the isComplete() helps to have the level completion conditions ensure they are met.
3. **Engineering judgment:** The level completion conditions for the goalArea entity must involve all players for teamwork. Entities must also be mapped to the appropriate animations if relevant (the goalFlag). 
4. **Verification and significance:** This was manually tested through gameplay tests and automated npm test for integration. This is significant because it allows the gameplay to feel more robust having entity actions and proper puzzle mechanics.

---

## 3. Technical Review and Software Quality (15%)

### 3A. One substantive review of a teammate's technical contribution

| Prompt | Response |
|---|---|
| Teammate's contribution | [Trenton Ottman : Join Codes & Lobby Browser] |
| PR / code review URL | [PBI 10](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/pull/73) |
| What you inspected | [index.ts, lobby.ts, lobbyBrowser.ts, publicLobbyListing.ts, LobbyRoom.ts, app.config.ts, LobbyRoom.test.ts, index.html, joinCodeGenerator.ts, JoinCodeIndex.ts] |
| Review focus | [Correctness & Integration] |
| Specific feedback you gave | [In comment: "Lgtm, nice!" In meeting: I checked the branch on my local host and viewed its functionality. Relayed the correctness to my teammate and my approval of the overall UI and usability of the setup.] |
| Result | [No changes needed: The code needed to be reviewed for correctness and integration with the existing website. In my review process, it accomplished these necessary tasks successfully] |

**How did this review demonstrate technical understanding beyond simply approving the PR?**  
[I had to understand the new lobby UI to properly review and test it on my own. I had to check the join codes functionality and make sure they were still easily usable for our target audience of school children. This was still when I was getting used to typescript, so the syntax was also a learning curve alongside understanding the new Lobby Room tests.]

### 3B. One testing, debugging, or software-quality example

| Prompt | Response |
|---|---|
| Functionality / defect / quality concern | [Error in conveyer movement not moving in the right direction. This is a quality concern because it affects gameplay and level building.] |
| Direct issue, commit, test, or PR link | [Commit](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/commit/cb4c347b44be9624e0711b57db6ecda18d3eb8aa#diff-bbeb003a86fccb72fe0395fd9abef941adaadf1b1792b885f1320f8642f01a53) |
| How you identified or tested the issue | [The error was found by my teammate and further verified by me] |
| Your specific action | [Fix the conveyer value to the negative equivalent.] |
| Result and verification | [Conveyer value is updated appropriately to have them each move to the left or right respectively. It was verified through manual gameplay testing (and npm tests) as well as the PR being reviewed by a team member] |

**What did you learn or change about your approach to software quality?**  
This was one instance of debugging that prompted me to pay closer attention to my code. Because I had gotten one of the conveyer sets to work right, I promptly copied and pasted that same line without double-checking to ensure I updated it to be the negative equivalent. This, alongside another bug fix regarding some npm tests failing earlier on (as seen in my later standups) in my loader commits, changed my approach to bug testing by assisting me in achieving greater software quality. I shouldn't let absent-mindeness interfere with the quality of my code in the future, despite the time-crunch.

---

## 4. Professional Practice (15%)

### 4A. One thoughtful communication example

**Situation type (check one):**
- [ ] Explained a technical limitation to a sponsor
- [x] Communicated a delay or problem (See Other)
- [ ] Disagreed constructively with a teammate
- [ ] Provided difficult feedback
- [ ] Clarified an ambiguous requirement
- [x] Other: [More specifically, a framework pivot]

**Evidence (if available):** [[Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/23)]

1. **Situation:** What happened, and why did you need to be careful in how you communicated?  
   Dr. Crawford initially just said that we should make a game with no explicit game engine in mind. As the previous project used Unity, we wanted to continue with it but were met with disapproval from Dr. Crawford. So, this resulted in a slight delay/problem in our future plans due to the technical limitations & broader scope of Unity being outweighed by the more suitable Typescript & Phaser framework.
2. **Your approach:** What did you say or do to suit the audience?  
   We carefully communicated our current progress and how it would shift our perceived timeline and scope of the game. We made sure there were no misunderstandings about or game framework moving forward.
3. **Outcome:** How did the discussion affect the work or relationship?  
   It affected the work positively. Unity was largely out of scope for the project, so this expereince helped to emphasize the scope of the game itself.

### 4B. One teamwork / accountability example

**Situation type (check one):**
- [ ] My work depended on a teammate's work
- [x] A teammate's work depended on mine
- [ ] I helped resolve a coordination problem
- [ ] I had to address a missed responsibility of my own

**Evidence (if available):** [Issue](https://github.com/TrentonOttman/CS495-MultiUserPhysioGaming/issues/101)

1. **Dependency or problem:** What needed coordination?  
   The level editor parsing needed to be completed before the rest of levels could be finalized. This took longer than expected (which I communicated with my teammates), but the end result was accomplished.
2. **Your action:** What did you personally do?  
   I made the level editor parser/loader for all the levels. This helped with parsing/loading the tiles, entity functionality, and collisisions.
3. **Outcome:** How did your action affect team progress?  
   The work helped to add polish to the game and assist in testing and level creation. I would say it was an overall positive affect.

---

## 5. Evidence-Based Self-Assessment (10%)

*Select one rating for each statement. **Consistently** means you can point to repeated evidence, not just one example. These self-ratings do not determine your grade.*

| Statement | Consistently | Usually | Sometimes | Rarely |
|---|:---:|:---:|:---:|:---:|
| I made meaningful progress between stand-ups. | [x] | [ ] | [ ] | [ ] |
| I completed commitments or clearly communicated and replanned unfinished work. | [x] | [ ] | [ ] | [ ] |
| I made substantive technical contributions appropriate for a senior capstone. | [x] | [ ] | [ ] | [ ] |
| I can explain and independently maintain or extend the code I contributed. | [x] | [ ] | [ ] | [ ] |
| I tested, reviewed, or improved software quality. | [ ] | [x] | [ ] | [ ] |
| I fulfilled my responsibilities and supported teammates. | [x] | [ ] | [ ] | [ ] |
| I communicated professionally with teammates and sponsors. | [x] | [ ] | [ ] | [ ] |
| My stand-up reports and GitHub evidence accurately reflect my work. | [x] | [ ] | [ ] | [ ] |

1. **Strongest evidence:** Identify the **two strongest pieces of evidence** for your individual contribution. Explain why each is meaningful.  
   All aspects of the level loader and the completion of 3 levels are probably my strongest pieces of evidence for my individual contributions. The first is meaningful because it was necessary for ease of testing, future level creation, and level editing. The second is important because it is a demonstration of the bulk of the gameplay mechanics necessary for gameplay progression.
2. **Area for improvement:** What did you not do as consistently or effectively as you should have? What action did you take to improve?  
   I likely should have been less vague in some of my commitments or been more robust in some of my documentation. In later commitments, I think I got better in making things more specific with more specific evidence in my documentation. Perhaps I should have been more careful in my tests to catch some more bugs earlier than they were actually caught, but I put my utmost effort into fixing everything to function as it should when they were actually caught.
3. **Grade justification:** What individual contribution/participation grade do you believe your performance warrants, and why? Address accomplishments **and** shortcomings.  
   I believe (and hope for) and A because I believe met all the course requirements to do warrant this grade in my technical and administrative contributions. I substantially contributed to delivering the intended end goal as Dr. Crawford requested, and while I was primarily responsible for team meetings, discussing internal deadlines, and general polish of the deliverable, I was also very communicative of my own personal delays and ETAs and bug fixes to my team to ensure clarity. We have already discussed the technical requirements, and I believe without my contributions, there would be a noticeable deficit in the quality of our presentations and game. I would also like say I went beyond in the quality of our slide decks, graphics, and general QoL in of our game's levels.

---

## Final submission checklist

- [x] My report is an **individual** submission and uses my own words for all reflections.
- [x] I included each actual required stand-up within the review dates (and the ninth follow-up if required).
- [x] My original stand-up text is **verbatim**, including its original evidence and missing/empty fields.
- [x] I compared **each specific promise** with the outcome by the **next meeting**.
- [x] My commitment totals agree with the rows in my tracking table.
- [x] My three technical contributions are substantive and are not documentation-only or mostly HTML/CSS.
- [x] My evidence links point to specific issues, commits, PRs, or reviews.
- [x] I distinguished my work from others' work and disclosed relevant AI assistance.
- [x] I provided one technical peer-review example and one software-quality example.
- [x] I completed the communication, teamwork, and self-assessment prompts.
- [x] I accurately identified missing evidence, incomplete work, and limitations.
