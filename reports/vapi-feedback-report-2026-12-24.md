# vAPI Christmas Feedback Challenge — Bug Report

**Reporter:** baron
**Task:** Report a bug or improve the experience (vAPI Christmas)
**Task URL:** https://api.vapinetwork.ai/tasks/8b13b9cc-d8d5-4ddf-82f3-a0a014cbfc6e
**Date:** 2026-12-24 (WIB)
**Device / client / version:** Desktop web browser, vAPI Tasks web client at api.vapinetwork.ai, accessed 2026-12-24 WIB. The task page does not display a client version number, so no version could be recorded; showing the web client version in the footer would make reports like this one more precise. No paid Call or X post was used, as the brief allows.
**Scope of this report:** Three reproducible issues on the task page itself, plus one flow improvement. No keys, personal information, or private account details are included. No sensitive security finding is disclosed here.

## Summary

While preparing an entry for this Feedback Challenge, I found three issues on the task page that directly affect entrants: the deadline is shown inconsistently, the submissions list gives entrants no way to check for duplicate reports even though duplicates are judged against each other, and the Questions section never finishes loading. Each issue below includes steps to reproduce, expected result, actual result, user impact, and a concrete suggested improvement.

---

## Bug 1: Deadline is shown inconsistently on the same task page

**Severity:** Medium for entrants (can cause a missed or disputed entry), low engineering effort to fix.

### Steps to reproduce
1. Open the task page.
2. Read the task description near the top.
3. Read the Details panel (Type, Who can take it, Awards, Deadline).

### Expected result
One single, consistent deadline everywhere on the page, ideally also shown in the viewer's local timezone.

### Actual result
- The description says: "Submit by January 5, 2027 at 23:59 UTC."
- The Details panel says: "Deadline Jan 6, 2027, 12:00 AM UTC."

These differ by one minute and, more importantly, by calendar day.

### User impact
Entries require an on-chain confirmation before close ("choose Put entry on chain and confirm before close"). An entrant working near the deadline cannot tell which timestamp the contract or review process will enforce. A one-minute difference is enough for an on-chain transaction to land on the wrong side of the cutoff, and the different calendar day creates avoidable support questions and disputes.

### Suggested improvement
Render the description deadline and the Details deadline from a single source of truth (the same stored timestamp), and display the deadline in both UTC and the viewer's local timezone. If the stored value is exactly midnight, display it as "23:59" of the previous day consistently, or state explicitly that entries confirmed before 00:00 UTC are accepted.

---

## Bug 2: Submissions list shows raw wallet addresses only, so duplicate checking is impossible

**Severity:** Medium for entrants and reviewers.

### Steps to reproduce
1. Open the task page.
2. Scroll to the Submissions section (166 submissions at the time of writing).

### Expected result
Entrants can see enough about existing submissions to avoid duplicating a report, because the rules state: "For duplicates, the clearest reproduction wins."

### Actual result
The list shows only raw wallet addresses. There are no report titles, no links, no timestamps, and no search.

### User impact
- Entrants cannot check whether their finding is already reported, so duplicate effort is guaranteed at this volume.
- Reviewers receive many near-identical reports and must open each one to compare.
- Publishing a long list of raw wallet addresses with no context also looks unfinished and raises unnecessary privacy questions for participants, even though the addresses are on-chain.

### Suggested improvement
Show each submission's report title (or first heading of the linked report), submission time, and link, with a simple text search. If full links cannot be shown before judging, show titles and timestamps only. This directly supports the stated duplicate rule and reduces reviewer load.

---

## Bug 3: Questions section never finishes loading

**Severity:** Low to medium (blocks clarifications).

### Steps to reproduce
1. Open the task page.
2. Scroll to the Questions section.
3. Wait.

### Expected result
Questions load, or an empty state ("No questions yet") is shown, or an error with a retry option appears.

### Actual result
The section stays on "Loading questions…" indefinitely, with no error message, no timeout, and no retry control.

### User impact
Entrants cannot tell whether official clarifications exist. For a task with specific format requirements (device, client, version, steps, expected, actual, one suggested improvement), missing a clarification can make an otherwise good report non-qualifying.

### Suggested improvement
Add a request timeout with a visible error state and retry button, cache the questions response, and render an explicit empty state when there are no questions.

---

## Suggested improvement: pre-submit checklist for the mixed off-chain / on-chain entry flow

The entry flow mixes two systems: an off-chain HTTPS report link ("Link to your work") and an on-chain confirmation from the vAPI ID account wallet. This is easy to get wrong, especially for first-time participants.

Suggested checklist shown directly above the submit form:
- Report link is publicly accessible over HTTPS and opens without login.
- Report is redacted: no keys, personal information, or private account details.
- Report includes device, client, version, steps, expected result, actual result, and one suggested improvement.
- Connected wallet is the vAPI ID account wallet.
- "Put entry on chain" is selected and confirmed before the deadline, with gas checked on Base.

A live link validator that fetches the submitted URL and warns if it is not reachable would prevent the most common silent failure: a report link that judges cannot open.

---

## Closing note

All three issues were observed on the public task page on 2026-12-24 without a paid Call or an X post, exactly as the task invites. Fixing the deadline consistency and the submissions list would improve fairness for entrants and reduce review effort for the vAPI team in this and future challenges.
