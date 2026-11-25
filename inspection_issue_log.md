# Inspection Issue Log

**Project:** Anonymous SRS Draft – Grant Management System (GMS)
**Meeting Date:** 11:30am, Monday November 23, 2026
**Recorder:** Diego Gomez


- **Type:** 
	- For individual requirements: **Incomplete** (missing parts), **Invalid** (does not follow from stakeholder needs), **Infeasible**, **Ambiguous**, **Unverifiable**, **Untraceable**. 
	- For sets (e.g. the entire feature): **Incomplete**, **Inconsistent**, **Untraceable**
- **Severity:** **Major**, **Minor** 
- **Location:** Offer section and page number.

## Issues

| #   | Type | Severity | Location | Description |     |
| --- | ---- | -------- | -------- | ----------- | --- |
| 1   | Untraceable | Minor | 1.2 | 1.2 says terms and abbreviations are in the Glossary (Appendix A), but glossary.md is empty. The glossary is not required, so the issue is that it references something that doesn't exist. |     |
| 2   | Untraceable | Minor | 2.2, 2.3, 2.4 | No references to evidence anywhere in these sections. Details like the number of faculty members can't be verified. |     |
| 3   | Incomplete | Minor | 2.2.3 | Missing heading. 2.2.3 shows up as plain text, unlike the other subsections. |     |
| 4   | Incomplete | Minor | 2.2 | IT staff don't have their own user class, even though they will maintain the system. The IT Representative is listed as a user class but is more of a stakeholder. |     |
| 5   | Invalid | Minor | 2.4 (Infrastructure and architecture) | Content under infrastructure and architecture does not belong in this section. It was already mentioned in 2.3. |     |
| 6   | Inconsistent | Minor | 2.4 | First bullet uses "will" while the rest use "shall". Doesn't follow the requirement language set in 1.2. |     |
| 7   | Untraceable | Minor | 4.3 | No references to evidence in this section. Same issue as section 2. |     |
| 8   | Untraceable | Minor | 6.1 | No evidence referenced for any of the availability requirements. |     |
| 9   | Unverifiable | Minor | 6.1 (QR-AVAIL-1 to QR-AVAIL-5) | All five requirements are based on one vague comment from the Dean. "Critical periods" is never defined, so the targets can't be checked. |     |
| 10  | Inconsistent | Major | 3.1.1 Steps 4–6; 3.2.1 Step 2 | 3.1.1 and 3.2.1 disagree on when validation happens. 3.1.1 checks completeness before submitting, 3.2.1 validates after it's submitted. Same check at two different times with two different results, and they don't link to each other. |     |
| 11  | Invalid | Major | 3.1.1 Alternative Flow 2, Actors; 3.1.2 Precondition 2; BR-06 | Chair endorsement is only needed "if an endorsement is required", but the evidence says Chairs sign all applications (D02-03, D03-03, D04-01). No assumption explains why it would be optional. |     |
| 12  | Incomplete | Major | 3.1.1 Alternative Flow 2, Step 4 | Nothing happens if the Chair sends the application back or never answers. The deadline isn't checked again when the flow continues at step 6, so someone could submit late. |     |
| 13  | Incomplete | Minor | 3.1.1 Mock-up; 3.4.1 Mock-up | Mock-up has a Save Draft button and 3.4.1 shows a Draft status, but no flow explains saving, editing or withdrawing a draft. |     |
| 14  | Unverifiable | Minor | 3.1.1 Quality Requirements | Says the system must "clearly confirm" the submission. No way to test that. |     |
| 15  | Incomplete | Minor | 3.4.1 | Statuses aren't defined in this use case. It uses Draft and Submitted, while other sections use Complete, Incomplete, pending and returned. |     |
| 16  | Inconsistent | Minor | 3.4.1 Precondition 2; Alternative Flow 1 | Precondition 2 says an application exists, but alternative flow 1 handles none existing. |     |
| 17  | Incomplete | Minor | 5.2.1–5.2.3 | Data exchanged is only described loosely ("relevant applicant identity, affiliation, or status information"). No quality requirements for the interfaces, like response time for the real-time HR/SIS check. |     |
| 18  | Inconsistent | Minor | 5.2.5; 3.1.1 Exception 1 | 5.2.5 lists what happens when the verification system is unavailable as an open question, but 3.1.1 exception 1 already specifies it. |     |
| 19  | Inconsistent | Minor | 5.2.4 | Sequence diagram doesn't match 3.1.1. No review or confirm step, no chair endorsement, and it only verifies after "Submit grant application". |     |
| 20  | Ambiguous | Minor | 5.2.2 | Says information must be verified against "the appropriate university system" but doesn't say which information or which system. |     |
| 21  | Untraceable | Minor | 5.2 (Stakeholder Evidence) | Broken anchor on the D07-03 link. The link says "hr-sis" but the heading anchor is "hrsis". |     |
| 22  | Ambiguous | Minor | 3.1.2 Precondition 2; Assumption 2 | Never says which applications need an endorsement. The authors list it as an open question, but the whole use case depends on it. |     |
| 23  | Incomplete | Major | 3.1.2 Flows | Nothing happens if the Chair never responds. This keeps the same bottleneck the system is supposed to fix. |     |
| 24  | Inconsistent | Major | Main.md 3.2; 3.2.1 | Main.md says validation checks applicant eligibility, but the use case is titled "Validate Application Completeness" and says it only checks completeness. |     |
| 25  | Ambiguous | Minor | 3.2.1 | Doesn't say how or where eligibility is checked. |     |
| 26  | Untraceable | Minor | 3.2.1 YAML header | Links in the header don't go anywhere. The related BR and "stakeholder2interview" are left over from the template and don't exist in the repo. RACI fields are blank. |     |
| 27  | Inconsistent | Minor | 3.2.1 Steps 1–2; 3.1.1 | Here an incomplete application gets submitted first and then flagged. In 3.1.1 an incomplete application doesn't get submitted at all. |     |
| 28  | Incomplete | Minor | 3.2.1 Quality Requirements | Only says "Availbility". Nothing to measure and no link to 6.1. |     |
| 29  | Incomplete | Minor | Appendix B (Type column) | Every rule's type is still "To classify". None are labeled as fact, constraint, action enabler, inference or computation. |     |
| 30  | Incomplete | Minor | Appendix B | Missing rules: who is eligible for which program, what the Dean has to sign off on, and the submission deadline BR-06 refers to. BR-04 doesn't say if student reps vote. |     |
| 31  | Inconsistent | Minor | Appendix B BR-04 | Conflicting info on CoR voting members isn't resolved. Kwame says 11 voting members plus him (D05), the Dean says nine (D03). |     |
| 32  | Invalid | Minor | Appendix B BR-09 | Open grading as the default is based on Kwame's email (D05), but the Dean, who is the sponsor, says CoR members want to grade confidentially (D01-02, D02-06). Wrong reference. |     |
| 33  | Ambiguous | Minor | Appendix B BR-09 | Says grades are "restricted to authorized users" but authorized users are never defined. |     |
| 34  | Untraceable | Minor | Appendix B BR-07, BR-12 | No evidence referenced. The evidence column just says "Further validation required". |     |
| 35  | Inconsistent | Major | 3.3.1 Short Description; 3.1.2 | 3.3.1 lists three notification triggers, but 3.1.2 uses four more (chair told endorsement is needed, applicant told it's done, application sent back, deadline passed). The system relies on notifications it doesn't define. |     |
| 36  | Ambiguous | Minor | 3.3.1 Actors | "Department Chair or Research Officer, where applicable". Doesn't say when each one gets notified. |     |
| 37  | Ambiguous | Major | 3.3.1 Precondition 1, Success Scenario Steps 1 and 4, Quality Requirements, Exception 2 | Vague wording across the whole section, like "a relevant application event", "appropriate information", and quality requirements using "should". Can't tell what actually triggers a notification or what gets sent. |     |
| 38  | Inconsistent | Minor | 3.3.1 Postconditions, Step 7; FR-3.3.6 | Records notifications only "if logging is implemented/supported", but FR-3.3.6 says it shall record every time. Both can't be true. |     |
| 39  | Incomplete | Minor | 3.3.1 Alternative Flow 2 | The most common case (submission confirmation) is hidden in an alternative flow. The main success scenario is too generic. |     |
| 40  | Incomplete | Major | 3.3.1 Alternative Flow 3 | Sends emails when the status changes, but statuses are never defined. No way to test which changes send an email. |     |
| 41  | Incomplete | Minor | 3.3.1 Frequency of Use | Says the expected number of notifications isn't confirmed, but they have data for it (30–40 applications per program, D04-03 / BR-14). |     |
| 42  | Incomplete | Major | 3.3.1 FR-3.3.3 | Notifications go out for status changes "configured to require notification", but the configuration and the statuses are never defined. |     |
| 43  | Incomplete | Minor | Appendix D (D03) | Numbering jumps from D03-04 to D03-06. D03-05 is missing. |     |
| 44  | Incomplete | Major | Section 3 | Missing a use case for the Research Officer's submission work (opening calls, setting requirements and deadlines, tracking submissions). 3.1.1, 3.1.2 and other section 3 files assume it exists. |     |
| 45  | Incomplete | Major | Main.md Section 3 | No use case diagram, which the template requires. |     |



## Parking lot

- Confirm issue 44 after the call. Checked, it stands.

## Typo list

- 3.2.1 Postconditions: "missiing", "saved with the applicant" (should be application), "shown to the applicant authorized staff" (missing "and").
- 3.2.1 Steps 1, 4, 6: "documnets", "retries" (should be retrieves), "documenst", "documents/ endorsement is are submitted".
- 3.2.1 Quality Requirements and Frequency of Use: "Availbility", "applicantion/".
- 3.4.1 Mock-up: columns run together, and IDs (APP-001) don't match 3.3.1 (GMS-2027-001).
- Appendix B BR-14: missing the closing table pipe.
- 2.5 D-04: "he GMS depends" (should be The).


---
*Copyright © 2001 by Karl E. Wiegers. Permission is granted to use, modify, and distribute this document.*
