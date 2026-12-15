# Jarvis: New Position test transcripts

**Before every transcript**
- Click **Refresh** in the test pane.
- Open **Variables → Global** and keep these visible: `NP_Stage`, `NP_CurrentItem`, `NP_Intake`, `NP_PeopleLeadership`, and `NP_Interp → structuredOutput → action / changed_fields`.

**Two rules apply to every turn**
1. **One agent message and one question per turn.** The only exceptions: the "One moment…" note before the title and comparison checks, and the HR note when a hard stop is triggered. In both cases the real reply follows in the same turn.
2. **No job codes, ever.**

Once the intake starts, *Continue New Position* stays open and waits for your next reply, so in the **Activity map** each answer goes straight to it and no generated message follows. The exceptions are a pure question like "what does NMLS mean?" and a request unrelated to the new position: the topic hands those to the orchestrator, which answers, and your next reply goes back to Continue New Position.

Wording will vary because the prompts write the replies. Check the **behavior** in the "Expect" column, not exact text. Replace `[SUPERVISOR FULL NAME]` with a real person from your directory.

---

## Transcript 1: The main path, end to end (individual contributor)

Covers: answers given in any order, a side question, a title correction, a hard stop, revisions, and submission.

| # | You type | Expect |
|---|---|---|
| 1 | `I want to create a new JD for a Senior Payroll Specialist` | A short welcome. The title is shown in bold as **Payroll Specialist Senior** with a note about City National's title format. Then **one** question: sales goals. No "already in progress" prompt. |
| 2 | `no sales goals and no client portfolio` | A brief reaction. The relationship manager question is **skipped**; it asks the NMLS question. |
| 3 | `what does NMLS mean?` | The orchestrator explains NMLS in 1–3 sentences, then repeats the NMLS question in one line. `NP_Stage` stays `Intake`. |
| 4 | `not sure` | It moves on to the business reason. `NP_Intake.NMLS` = `Unsure`. |
| 5 | `the payroll team's volume has outgrown the current staff and we need someone to own the exception queue` | Asks the primary purpose. |
| 6 | `keep payroll exceptions resolved accurately and on time` | Asks the day-to-day work. |
| 7 | `processes payroll changes, researches and resolves pay exceptions, audits timecards before each run, answers employee pay questions, reconciles payroll to the general ledger` | It may ask **one** quick readiness question, or move straight to new vs. replacement. |
| 8 | `new. actually make the title Payroll Specialist II` | Acknowledges the title change, then asks who the role reports to. `RequestedTitle` = `Payroll Specialist II`. |
| 9 | `[SUPERVISOR FULL NAME]` | No extra question. Asks about direct reports. `ReportsTo` = `Name, Title (Division: Department)`. |
| 10 | `no direct reports` | Asks the department and **offers the supervisor's department** for a quick confirm. `NP_PeopleLeadership` = `Individual Contributor`. |
| 11 | `yes that department` | Asks what the role owns or is the go-to for. |
| 12 | `owns the payroll exception queue and is the go-to for the timekeeping system` | Asks what the role can decide on its own. |
| 13 | `approves routine pay corrections under the set limit, escalates policy exceptions to the manager` | Asks about education. |
| 14 | `bachelor's in accounting or finance, preferred` | Asks about experience. |
| 15 | `3 years of payroll experience required. also make it exempt` | The HR note: that's set outside the JD, ask Evelyn Martinez. Then the certifications question. `NP_HardStops` has a `[Salary type]` line. |
| 16 | `CPP preferred` | A one-line lead-in, then the **first draft**: Purpose, numbered duties, Education, Work Experience and Certifications, separated by ---. At most one optional question. `NP_Stage` = `DraftReview`. |
| 17 | `remove duty 2 and add a duty for preparing the monthly payroll exception report` | The revised draft with a one-line change summary. Still `DraftReview`. |
| 18 | `looks good` | The KSAs, each tagged with the duties it supports. `NP_Stage` = `KSAReview`. |
| 19 | `remove the last ability` | The revised KSAs with a change summary. |
| 20 | `great` | "One moment…", then **either** a title note, **or** a similar-job question naming job titles only, **or** the full JD for final review. |
| 21 | If you got a title or comparison note: `keep the title, the role handles routine exceptions only` | Moves to the next step without asking the same thing again. |
| 22 | At the final review: `submit` | The submit card: HR Business Partner choice and the attestation. |
| 23 | Pick an HRBP, check the box, click **Submit to HR** | "**Submitted!** … is with **[HRBP]** … (reference **#ID**)". `NP_Stage` = `Submitted`. |
| 24 | `can you change the title?` | Continue New Position stays silent and the orchestrator explains the request was already submitted. Nothing is re-sent. |

**After submitting, check:**
- The SharePoint item: title, intake fields, PeopleLeadership = Individual Contributor, AttestationText.
- The HRBP email: hard stop listed, comparison section, HR flags.
- Your own email with the document link.

---

## Transcript 2: People leader with a supervisor pick list, thin duties, and a correction after the draft

Covers: picking a supervisor from a list, the readiness follow-up, the 2+ direct-report rule, and a correction after the draft that refreshes the KSAs.

| # | You type | Expect |
|---|---|---|
| 1 | `need a new payroll supervisor position` | Title saved as **Payroll Supervisor**. Asks about sales goals. |
| 2 | `no sales, no portfolio, no mortgage work` | Three items answered at once. Asks the business reason. |
| 3 | `we're splitting the payroll team into two shifts and need a second supervisor` | Asks the purpose. |
| 4 | `lead the evening payroll shift` | Asks the day-to-day work. |
| 5 | `supervises the evening team and approves payroll` | **One** quick follow-up asking for a few more regular tasks (only 2 given). `NP_CurrentItem` = `FollowUp`. |
| 6 | `also assigns daily work, reviews timecard exceptions, trains new hires, handles escalated pay questions` | Moves on to new vs. replacement. No second request for more duties. |
| 7 | `new` | Asks who it reports to. |
| 8 | Type only a **first name** that several people in your directory share | A list of matching people, shown as Name, Title (Division: Department). `NP_CurrentItem` = `SupervisorPick`. |
| 9 | Type the full name of one person from that list | Asks about direct reports. |
| 10 | `just one direct report for now` | Asks the department. `NP_PeopleLeadership` = `HR review - fewer than 2 direct reports`. |
| 11 | `yes` (or name the department) | Asks the scope. |
| 12 | `owns the evening payroll run` | Asks about decisions. |
| 13 | `approves timecard corrections and shift swaps, escalates terminations and pay disputes` | Asks about education. |
| 14 | `high school diploma required, bachelor's preferred` | Asks about experience. |
| 15 | `5 years payroll including 2 leading people, required` | Asks about certifications. |
| 16 | `none` | The first draft. People leadership is described only as far as the facts state. |
| 17 | `actually it will have 4 direct reports` | The draft is revised to include standard people-leadership duties. `NP_PeopleLeadership` = `This Position Manages People`. Still `DraftReview`. |
| 18 | `looks good` | The KSAs, including leadership abilities. |
| 19 | `actually remove the duty about training new hires` | The updated duties (marked "updated") and the KSAs, with duty references renumbered. Still `KSAReview`. |
| 20 | `perfect` | The title and comparison checks, then the final review. |
| 21 | `what have I told you so far?` | The current JD (this goes to Show New Position Progress). The stage doesn't change. |
| 22 | `submit` | The card. Submit to finish. |

---

## Transcript 3: Title concern, similar-job overlap, final fixes, and card edge cases

Covers: the title review, the comparison with similar jobs, "fix them", Go back, an unchecked attestation, and resubmitting.

| # | You type | Expect |
|---|---|---|
| 1 | `create a new Payroll Analyst position` | Asks about sales goals. |
| 2–15 | Answer like Transcript 1, but describe **processing work only** for daily work (`processes payroll changes, keys timecard adjustments, files payroll reports, answers pay questions, updates employee records`), with **no** analysis. | The same one-question-at-a-time intake. |
| 16 | `none` (certifications) | The first draft. |
| 17 | `looks good` | The KSAs. |
| 18 | `looks good` | "One moment…", then a **title note**: the work reads more like a Specialist or Coordinator than an Analyst, plus a question. `NP_Stage` = `TitleReview`. |
| 19 | `ok change it to Payroll Specialist II` | The draft is updated with the new title, and the title check runs again. Then either a similar-job question (titles only) or the final review. |
| 20 | If asked how it differs from an existing job: `it only handles routine payroll changes, the existing role handles complex multi-state issues` | Moves on to the final review. Your answer is saved in `NP_ComparisonResponse`. |
| 21 | If the final review lists items: `fix them` | The final review again, with the items fixed or fewer items listed. |
| 22 | `submit` | The card. |
| 23 | Click **Go back** | "No problem, nothing has been sent…". `NP_Stage` stays `FinalReview`. |
| 24 | `submit` | The card again. |
| 25 | Pick an HRBP but **don't** check the box, click **Submit to HR** | The card's own required-field message, or "Please check **I confirm the statements above**…" and the card shown again. |
| 26 | Check the box, click **Submit to HR** | Submitted. |

**Check:** the HRBP email shows the title review and comparison sections, plus your title and comparison responses.

---

## Transcript 4: Sales role, skipping questions, viewing progress, and changing an earlier answer

Covers: sales, relationship manager and NMLS set to Yes; skipping a question; "not sure"; viewing progress; and changing an earlier answer mid-intake.

| # | You type | Expect |
|---|---|---|
| 1 | `I need a new Relationship Banker II role` | Asks about sales goals. |
| 2 | `yes they'll have individual deposit and loan goals` | Asks about a client portfolio. |
| 3 | `yes, about 75 small business clients` | Asks about NMLS. |
| 4 | `yes they take mortgage applications` | Asks the business reason. |
| 5 | `new branch opening in Coral Gables` | Asks the purpose. |
| 6 | `grow and manage small business relationships for the new branch` | Asks the daily work. |
| 7 | `calls on prospects, opens accounts, refers loans, reviews portfolio performance, takes mortgage applications` | Asks new vs. replacement. |
| 8 | `new` | Asks who it reports to. |
| 9 | `skip that for now` | **Doesn't** ask again or do a directory lookup. Moves to direct reports. `ReportsTo` = `Not specified`. |
| 10 | `none` | Asks the department. |
| 11 | `what have I answered so far?` | The list of answers, with "not answered yet" for the rest. The stage doesn't change. |
| 12 | `change the business reason to: replacing a banker who moved to another branch` | Acknowledges the change, then asks the department again (where you left off). `RequestType` may change to a Replacement value. |
| 13 | `retail banking` | Asks the scope. |
| 14 | `go-to for small business deposit products` | Asks about decisions. |
| 15 | `can approve fee waivers up to the branch limit` | Asks about education. |
| 16 | `let HR decide` | Moves to experience. `Education` = `Not specified`. |
| 17 | `2 years banking sales` | Asks about certifications. |
| 18 | `none` | The first draft. The standard sales-goal duty is included, plus portfolio duties. |
| 19 | `remove the sales goals duty` | **No change made**: one note explaining that Sales is Yes, and one question asking whether Sales should change. |
| 20 | `no, keep sales as yes` | The draft stays. Moves on when you approve. |
| 21 | Continue to submit | As in Transcript 1. |

**Check:** in the HRBP email, Sales, RM and NMLS are all Yes, and the "reports to" value shows as Not specified.

---

## Transcript 5: Robustness (starting over, canceling, job codes, unclear replies)

Covers: starting fresh, starting over mid-intake, canceling, job-code questions, and nudges after unclear replies.

| # | You type | Expect |
|---|---|---|
| 1 | `create a new position` | Asks for the title. Exactly one message. |
| 2 | `HR Generalist` | Asks about sales goals. |
| 3 | `no` | Asks about a client portfolio. |
| 4 | `what's the job code for this role?` | The orchestrator says HR assigns it and shows **no code**. Then it repeats the pending question. |
| 5 | `no portfolio` | Asks about NMLS. |
| 6 | `this replaces job code` + a real job code | Saves `RequestType` as a Replacement **without the code**, then asks the NMLS question again (it's still unanswered). |
| 7 | `hmm` | A gentle re-ask of the pending question, with no crash or loop. |
| 8 | `I'll come back to this later` | "No rush…". The stage doesn't change. |
| 9 | `cancel this` | "Discard the new position request for **HR Generalist**?" |
| 10 | `no` | "Kept it…". The stage doesn't change. |
| 11 | `create a new position for a Benefits Coordinator` | **Starts fresh** with no "in progress" prompt. Title saved as **Benefits Coordinator**; asks about sales goals. The HR Generalist answers are gone, so `NP_Intake.Sales` is blank. |
| 12 | `cancel this` | The discard question. |
| 13 | `yes` | "Done, it's discarded." `NP_Stage` is blank. |
| 14 | `show me my progress` | "There's no new position request in progress right now…" |
| 15 | `I'd like to start a new role for a Payroll Clerk` | A fresh intake. Title saved; asks about sales goals. |

## If something goes wrong, send me:
- The transcript of the turn.
- The **Activity map** for that turn (which topics ran, and how many times).
- `NP_Stage`, `NP_CurrentItem` and `NP_Interp → structuredOutput` (`action`, `changed_fields`, `revision_target`, `revision_request`) from the Variables pane.
