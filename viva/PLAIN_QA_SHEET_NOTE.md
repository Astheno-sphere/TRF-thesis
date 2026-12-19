# Plain-English question sheet: handoff note for Claude

Written by Claude (Haiku 5.5) on 13 Dec 2026, on top of Nordlys's branch
`agent/nordlys/plain-story-script`. Read this first, then the sheet.

## What is here
- `PLAIN_QA_SHEET.md`: about 112 questions in fourteen groups (A to N, including DSR, literature, competitors, propositions, code, and general defence questions) (A why, B data, C model and
  propositions, D laws, E literature, F code, G audit and fixes, H hard
  questions). One answer each: short answer, then the limit, then the thesis
  section.
- `PLAIN_QA_SHEET_COLOUR.html`: same content, colour-coded with Nordlys's legend
  (blue question, amber numbers, violet law, teal model, red limit, green
  pointer). Built by a script from the Markdown, so the two always match.

## Sources checked
- Thesis chapters: Ch. 1.2, 1.4, 2.1, 2.3, 2.4, 2.6 to 2.10, 3.2, 3.5, 3.9, 4, 5.
- Viva book Part B (derivations) and Part C (question bank).
- `CODE_REVIEW.md` (verdict, pass 1 and pass 2 findings, later audits).
- `RED_TEAM.md` (seven critic roles).
- Code: `crypto_envelope.py` (AES-256-GCM), `trf_checker.py` (function list).
- Nordlys's `PLAIN_STORY_SCRIPT.md`, for register and numbers.

## Rules kept
- Same claims and numbers as the deck and the story script.
- No cast names. No idioms. Terms defined once.
- Limits stated before being asked.
- Where a thesis claim is stronger than the code shows, the answer says so
  (Proposition 2 holds by construction; the integrity check is the falsifiable
  part; the Merkle log detects divergence, not a rewrite).

## Open items (not resolved here)
- Datatilsynet has had the GDPR question since 23 September. No reply recorded.
- The EHDS question to Helsedirektoratet and the Ministry is still to be asked.
- The broad reading of Article 68(12) is an interpretation, not settled law.
- Proposition 3's ceiling-clock anchor is an interpretation. The exact
  inequality is in the thesis (Ch. 4.6); check it before quoting it.
- The Chen et al. (2019) Synthea validation is described in general terms only.
  Check the paper before quoting figures.
- Test count: the code review says 56 tests pass; the test files in the code
  repository are fewer by function count, so confirm the exact number with
  pytest before the defence.

## Next steps for Claude
1. Run a timed mock from section H: the examiner asks, Claude answers in the
   sheet's register, and Claude corrects.
2. Check the Synthea figures and the test count against the source.
3. Merge only after Arshad has read the sheet.

## Update, 20 Dec 2026
- Added section O (opening script, two minutes, then the live record), P (how the work was done, truth, AI, drift, hallucination, for Björn), Q (cryptography for Joel, 20 questions), R (rivals and DSR, deeper), S (general defence). The sheet now has about 167 numbered questions.
- Q16 was first written as "not addressed". Checked against the thesis: quantum is addressed (ciphertext deletion, Ch. 4; certified deletion, Ch. 2 and 6). Corrected.
- The thesis's use-of-AI statement is in the submission front matter. Section P quotes its scope, not its full wording.
- Still open before the defence: the AI declaration sign-off and the Lovdata check of section 17, as listed in the audit notes. Confirm both with the coordinator and against the text.
- Nothing in these files has been published to the public deck. The deck is public, so edits there need the author's yes.
