# Plain-English story script — defence slides 1–17

Rule for every slide: **one question, one answer, one sentence to remember.**
Short sentences. Define each technical word the first time. Say numbers slowly.
Same claims, same numbers, same thesis sections as the deck — only the spoken
language is simpler, so a student in the room can follow the story.

Story line to repeat: **"One record. Two duties. One word decides."**

---

## Slide 1 · Cover (20 s)
"Good morning. My thesis is about one audit record.
The law says: keep this record. The law also says: delete this record.
One record, two duties. I will show that these two duties can work together."

## Slide 2 · Promise (45 s)
"First, the story in three steps.
Step one: three European rules meet on one record, and they conflict.
Step two: I find the one assumption that creates the conflict.
Step three: I show a design that removes the conflict.
My main claim is simple: the impossibility comes from one word — 'verifiable' — not from the rules themselves.
And you can check everything in my app. You do not need to trust me."

## Slide 3 · Record (50 s)
"Let me start with a real example. A patient lives in Molde. She becomes ill in Helsinki.
A Finnish doctor asks for her patient summary. Norway sends the summary.
And Norway writes one line in an audit log. This line says: who asked, when, why, and what was asked.
Please note: my thesis is about this log line. Not about the medical record.
The gold part is accountability: who acted, and when.
The rose part is personal: the link to the patient, and what was accessed.
This is record 3. We will see it again, live."

## Slide 4 · Strip (60 s)
"Now I put the rules on a timeline. I count in months.
The record is created in month 11.
Rule one, the floor: keep the record verifiable until month 131.
Rule two, erasure: the patient asks in month 115. The controller has one month. So from month 116, her data must be gone.
Now the problem is clear. From month 116 to month 131, the data must be readable, and also gone. Both at the same time. This red part is the conflict.
One honest note: ten years is an illustrative floor in my run. In the Norwegian pilot, Helsedirektoratet set six years. It is a policy decision, with no statutory basis identified, Appendix D.
The lesson is: a conflict happens when the deadline falls inside the retention window."

## Slide 5 · Research (55 s)
"The second example is stronger, because nobody asks for anything.
A researcher works in a Secure Processing Environment. This is a controlled room for approved research. Every access is logged.
This is record 100, created in month 7. The permit ends in month 10.
Article 68(12) says: delete the data within six months. So, by month 16.
But Article 73 says: keep the access log for at least one year. So, until month 19.
Months 16 to 19 conflict. And nobody asked for erasure. One regulation conflicts with itself.
This result needs the broad reading of Article 68(12), for logs kept at patient level.
The implementing acts are due 26 March 2027. The rules apply from 26 March 2029. That is why this question matters now."

## Slide 6 · Fixes (55 s)
"You may think: there is an easy fix. I tested four easy fixes. Each one breaks a rule.
Delete the record: the audit chain breaks.
Keep it whole: the erasure right is not met.
Pseudonymise it: this can be reversed, so it is still personal data, Recital 26.
Move the log to another place: this meets the ceiling, but not the erasure right, because the right follows the data. This is Proposition 4, and it rests on a legal premise. I state this openly.
Every append-only log has the same wall, also a blockchain: you cannot delete from it.
But the law gives a way out. Article 17(3)(b): retention is exempt from erasure only as far as necessary.
So my question becomes: what does the floor really need to keep?"

## Slide 7 · Model (55 s)
"To answer, I build a small model. I need only one variable.
Alpha means: in this month, can we still read the payload? Yes is 1. No is 0.
C1, the floor: the record must be verifiable in its window.
C2, erasure: after the deadline, alpha must be 0.
C3, the ceiling: six months after the permit ends, alpha must be 0, for research logs, on the broad reading.
Now, please look carefully. C1 speaks about V, verifiable. C2 and C3 speak about alpha, readable.
So everything depends on one relation: how does V relate to alpha? The law does not say."

## Slide 8 · Word (50 s)
"So the whole problem is one word: verifiable. The law never defines it.
I study two meanings.
Meaning one: verifiable means readable. No law says this. But the reference software works like this: it stores every message whole, and never deletes.
Meaning two: verifiable means accountable. Three conditions. One: who acted and when stays intact. Two: a binding commitment to the payload survives. Three: every loss of readability is logged.
The difference is simple. In meaning one, an erased payload is a broken record. In meaning two, it is the record of a lawful erasure."

## Slide 9 · Result (70 s, slow down)
[Connect: this slide answers slide 8. Point: title first.]
"Slide 8 gave us two meanings of one word. This slide tests both meanings on the same record, record 3."
[Point: Proposition 1 box. Then point: month 116.]
"First test. Meaning one: verifiable means readable.
In month 116, erasure says: alpha must be 0. The floor says: the record must stay verifiable until month 131. Under meaning one, verifiable means alpha must be 1.
So alpha must be 0 and 1 in the same month. Impossible. This is Proposition 1."
[Pause. Point: Proposition 2 box.]
"Second test. Same record. Same months. Only the meaning changes.
Meaning two: verifiable means accountable.
In month 116, we invalidate the payload. Alpha becomes 0, so erasure is met. The accessor fields, the commitment and the invalidation entry stay, so the record is still verifiable until month 131.
No contradiction. This is Proposition 2: in the model, under Reading II, every record, every request pattern and every floor is feasible."
[Point: witness formula at the bottom.]
"And the proof gives a recipe: invalidate at the earliest deadline. That recipe becomes the mechanism on the next slide."
[Point: title again. Slow.]
"So remember one sentence: the impossibility comes from one word, not from the obligations."

## Slide 10 · Mechanism (70 s)
"The proof also tells me what to build. There are three parts: write, invalidate, log. Follow the green line."
[Point: left side — write.]
"Part one, write. We split the record: accessor fields here, patient link here.
We encrypt the payload with its own key.
A salted commitment binds it. It proves which payload belonged to the record, without revealing it.
The accessor fields and the commitment go into a Merkle log. This is the same idea as Certificate Transparency on the web."
[Point: triggers, centre.]
"Part two, invalidate. A trigger arrives: an erasure request, the end of a permit, or the controller's own period. Whichever comes first.
Then we destroy the key, and delete the ciphertext and the salt. The key is important, because backups cannot all be deleted at once. Without the key, they are unreadable."
[Point: registry and log, right side.]
"Part three, log. Finally, we write the invalidation entry into the registry and the log.
The key idea: the log never holds what erasure must reach. So the log never needs rewriting."

## Slide 11 · Audit (55 s)
"Now imagine an auditor. She arrives after the erasure. What can she check?
Four things. The accessor fields are intact. The commitment is present. The invalidation entry is there, with month, legal ground, and who authorised it. And the inclusion proofs check against the root.
One thing needs trust: that the key is really gone. This is attested, not proved. For example, by a hardware security module.
Also, to catch a rewrite of the whole log, roots must be published outside the operator's control, with consistency proofs. This is specified, not built.
So, verifiable means: we can verify the record of the erasure. Not the erasure itself."

## Slide 12 · Evidence (65 s)
"Now the evidence. Records 3 and 100 are two of 200 records.
100 cross-border records, ten-year floor. 100 research logs, one-year floor.
Under meaning one: 90 records violate. 95 violations in total. And 39 of 78 research logs with no request still collide, on the broad reading.
Under meaning two: 138 invalidations, and zero violations.
Please note: these counts come from my generator. They are not real frequencies in Norway.
I also checked the checker, in three separate ways: exhaustive search, a Z3 solver, 9 of 9 checks, and Synthea payloads. Synthea changed every commitment, and no count.
In short: this shows my code implements my model. It is not independent proof."

## Slide 13 · Demo (75 s)
"Let me show you, in two steps.
First, record 3, month 116. Under meaning one, the conflict. Under meaning two, the invalidation.
Second, the claim ledger. It recomputes every number now: 90, 95, 39, 138, 0. Each number matches the thesis."

## Slide 14 · Limits (50 s)
"Now the limits. I state them before you ask.
No deployment. Synthetic data. Informal proofs. Key destruction is attested, not proved. What remains is pseudonymised, not anonymous.
Two questions only an authority can answer. One: does meaning two hold in law? Two: does Article 68(12) reach the environment's own logs?
The second question decides Corollary 1.2 and the conditional branch of Corollary 2.3.
Datatilsynet has had my GDPR question since 23 September. The EHDS question to Helsedirektoratet and the Ministry is still to ask."

## Slide 15 · Forward (55 s)
"Now imagine the rules in force.
A patient asks for erasure. Within one month, her payload is gone. But she can still see who looked at her record. And an auditor can still check who deleted what, when, and why.
Three bodies can make this the default. The Commission, in the implementing acts. The Health Data Access Bodies, in Norway Helsedataservice. And TEHDAS2, using my Table 4.1.
None of this has been done yet, except the one enquiry to Datatilsynet."

## Slide 16 · Close (50 s)
"To close, four contributions. Each one is bounded. Each one you can check.
One: a formal model, where the meaning of verifiable decides feasibility.
Two: Propositions 1 to 3, proved informally and checked in code. Proposition 4, argued on a stated premise.
Three: a mechanism specification, with an analysis of what remains.
Four: an integration analysis for Norwegian infrastructure.
Back to the first record: the payload is gone, as the patient asked. Who looked, when, and the deletion itself stay on record.
The impossibility comes from one word, not from the obligations.
Delete the payload. Keep the accountability. Log the deletion. Thank you."

## Slide 17 · Backup index
Do not present. Type the slide number when a question needs it.
Every answer: limit first, then what survives, then the thesis section.

---

### Delivery notes for a Portuguese-speaking panel and students
- Speak 10–15% slower than normal. Pause after each number.
- Avoid idioms: no "near miss", "gold line", "sharper", "pull a thread".
- Define first, then use: floor = minimum keep time; ceiling = latest delete time;
  payload = the personal content; commitment = a seal that binds without revealing.
- Repeat the story line at slides 2, 9 and 16. Repetition is clarity, not weakness.
- Point at the slide when you say a number. Eyes help ears.
