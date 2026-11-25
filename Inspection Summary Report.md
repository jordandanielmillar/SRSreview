# Inspection Summary Report

## Inspection Identification

- **Project:** Grants Management System (GMS): Draft SRS of another ITEC 4040 group
- **Meeting Date:** 2026-11-23, 11:30–13:45 (Zoom, recorded, with short breaks)

## Work Product Description

- Anonymized draft SRS received through the group forum as `ITEC4040_Draft_SRS_Anonymized.zip` (34 Markdown files, dated 2026-11-17, status "drafted").
- Inspected content:
  - `Main.md` Sections 1–2 (Introduction, Overall Description)
  - Section 3 use cases: 3.1.1 Submit Grant Application, 3.1.2 Endorse Grant Application, 3.2.1 Application Validation, 3.3.1 Send Application Notifications, 3.4.1 View Application Submission Status
  - 4.3 Data Acquisition, Integrity, Retention and Disposal; 5.2 Software Interfaces; 6.1 Availability
  - Appendix B Business Rules (BR-01 to BR-15); Appendix D Domain Evidence (D01–D08)

## Inspectors

| #   | Role                               | Inspector                             | Preparation Time (hours) |
| --- | ---------------------------------- | ------------------------------------- | ------------------------ |
| 1   | Author                             | N/A (anonymized; authors not present) | N/A                      |
| 2   | Moderator + Timekeeper + Inspector | Jordan                                | 1.5                      |
| 3   | Recorder + Inspector               | Diego                                 | 2.0                      |
| 4   | Reader + Inspector                 | Nick                                  | 2.0                      |
| 5   | Inspector                          | Jonathan                              | 3.0                      |

## Inspection Data

| Metric                   | Value                             |
| ------------------------ | --------------------------------- |
| Planned for Inspection   | 18 pages                          |
| Actually Inspected       | 18 pages                          |
| Meeting Time             | 2.25 hours                        |
| Total Planning Effort    | 1.5 labour hours                  |
| Total Overview Effort    | 0.5 labour hours                  |
| Total Preparation Effort | 8.5 labour hours                  |
| Actual Rework Effort     | N/A (done by the authoring group) |

## Inspection Process Description

**Planning:**
- The meeting was planned over a Discord group chat on 2026-11-16.
- Roles were discussed and agreed upon beforehand.
- The chat history and confirmation of the meeting time were posted to Jira on 2026-11-22.
- The meeting then took place on 2026-11-23.
- Sections were assigned based on each member's work on our own SRS:
  - **A, Jonathan:** Main §1–2, 4.3, 6.1
  - **B, Diego:** 3.1.1, 3.4.1, 5.2
  - **C, Nick:** 3.1.2, 3.2.1, Appendix B
  - **D, Jordan:** 3.3.1 and Appendix D traceability

**Aids:**
- The Wiegers inspector checklist (course slides), the Wiegers moderator checklist, and the course Issue Log template.
- Every member checked their chunk against the stakeholder evidence (D01–D08) to judge validity and traceability.

**Preparation:**
- Each inspector reviewed their chunk before the meeting and skimmed the rest of the document.
- Issues were recorded beforehand with type and severity.
- Any issues that could not be pinned down were noted for discussion as a group.

**Meeting:**
- Held and recorded on Zoom.
- All four members were present and identified themselves at the start.
- The Moderator stated the goals of the meeting and confirmed everyone's preparation.
- Sections were inspected in order (A → B → C → D) using a walkthrough.
- Each section was introduced by the Moderator, then the Reader read and summarized it.
- Chunk owners raised their issues first, and the other members then added issues in turn.
- The Recorder logged each issue live in the Issue Log and read it back so the group could agree on wording, type, and severity.
- The Recorder kept the log for the whole meeting, including during their own chunk.
- The Moderator kept time so the meeting stayed within its limit.
- Zoom closes meetings automatically at the 40-minute mark, so the Moderator tracked the time and arranged for another member to re-host when the meeting closed.
- Discussions of fixes were stopped and redirected to logging.

**Closing:**
- The group reviewed all Major issues, confirmed severities, and agreed on the recommendation by consensus.

## Summary of Issues

**Total: 45 issues (11 Major, 34 Minor)**, plus a typo list. By type: 17 Incomplete, 10 Inconsistent, 7 Untraceable, 6 Ambiguous, 3 Invalid, 2 Unverifiable. Issue numbers refer to the Issue Log.

### Major themes

- **Missing and contradictory core use cases.**
  - There is no use case for the Research Officer's work (opening calls, setting requirements and deadlines, tracking submissions), although 3.1.1 and 3.1.2 depend on it (#44).
  - Section 3 has no use case diagram (#45).
  - 3.1.1 and 3.2.1 validate the application at different times with different results: 3.1.1 blocks an incomplete submission, while 3.2.1 accepts it and flags it afterwards. Main.md also describes 3.2.1 as an eligibility check, but the use case only checks completeness (#10, #24, #27).
- **Chair endorsement doesn't match the evidence.**
  - The SRS makes endorsement optional ("if an endorsement is required"), but the evidence says Chairs sign every application (#11), and it never says which applications need one (#22).
  - Nothing happens if the Chair sends the application back or never responds, so the main bottleneck the system should fix is left in place (#12, #23).
- **Notification triggers and statuses are never defined.**
  - 3.3.1 starts from "a relevant application event" and sends "appropriate information", with quality requirements written as "should", so it can't be tested (#37).
  - Status-change notifications depend on statuses and configuration that are never defined (#40, #42). Different sections use different status names: Draft and Submitted in 3.4.1; Complete, Incomplete, pending and returned elsewhere (#15).
  - 3.1.2 relies on four notifications that 3.3.1 doesn't define (#35).

### Minor themes

- **Traceability gaps.**
  - Sections 2.2–2.4, 4.3 and 6.1 cite no evidence (#2, #7, #8).
  - BR-07 and BR-12 have no evidence (#34).
  - The glossary that §1.2 points to is empty (#1).
  - There are broken or leftover links: the D07-03 anchor in 5.2, and template links in the 3.2.1 header (#21, #26).
  - D03-05 is missing from the evidence numbering (#43).
- **Vague or unverifiable requirements.**
  - "Critical periods" in 6.1 is never defined (#9).
  - "Clearly confirm" in 3.1.1 can't be tested (#14).
  - 3.2.1's quality requirement is a single word (#28).
  - 5.2 doesn't say which data or which system is involved, and the interfaces have no quality requirements (#17, #20).
  - It's unclear how eligibility is checked, who counts as an "authorized user", and when each recipient is notified (#25, #33, #36).
- **Business rules (Appendix B).**
  - No rule has a type (#29).
  - Eligibility, Dean sign-off and the BR-06 deadline rules are missing (#30).
  - The evidence conflict over how many CoR members vote (D05 vs D03) is unresolved (#31).
  - BR-09 cites Kwame's email for open grading, but the Dean (the sponsor) says members want to grade confidentially (#32).
- **Inconsistencies between files.**
  - 3.3.1 records notifications only "if logging is implemented", while FR-3.3.6 makes it mandatory (#38).
  - 5.2.5 lists as an open question something 3.1.1 already specifies (#18).
  - The 5.2.4 sequence diagram doesn't match 3.1.1 (#19).
  - 3.4.1 contradicts its own precondition (#16).
  - "Will" and "shall" are mixed in 2.4 (#6).
- **Completeness.**
  - The Save Draft button has no flow (#13).
  - The most common notification is hidden in an alternative flow (#39).
  - Frequency of use isn't estimated, although the evidence gives the volumes (#41).
  - IT staff have no user class (#4).
  - There is a missing heading and some misplaced content in Section 2 (#3, #5).

## Product Appraisal

**RECOMMENDATION**
- [ ] accepted as is
- [ ] conditionally accepted upon verification
- [x] reinspect following rework
- [ ] inspection not completed

**OTHER COMMENTS**

- The group agreed by consensus to recommend **reinspection following rework**, for three reasons:
  - **Number of Major issues.** Several core requirements can't be verified yet: the notification triggers, the submission statuses, the recipients for each event, and the quality requirements, which have no measurable targets.
  - **Inconsistencies spread across the document.** Many Minor issues are inconsistencies between files: notifications in 3.1.2 that are missing from 3.3.1, optional logging in the flows against a mandatory FR-3.3.6, different application ID formats, broken or leftover links, and business rules without evidence. Fixing one file will change others, so a check of individual fixes isn't enough. The whole set needs to be read again together to confirm it is consistent.
  - **Rework depends on stakeholder input.** Several fixes need decisions from stakeholders (which events trigger notifications, the status list, whether student representatives vote), which could change the requirements substantially.
- **Strengths:** the draft is well organized and consistently formatted, the use cases follow the template with clear exception flows, and open questions are recorded honestly in each file.
- We recommend prioritizing a Department Chair reminder or escalation feature, since Chair delay is the bottleneck stakeholders mentioned most often (D04-01, D06-01, D04-02, D06-02).

----
*Copyright © 2001 by Karl E. Wiegers. Permission is granted to use, modify, and distribute this document.*
