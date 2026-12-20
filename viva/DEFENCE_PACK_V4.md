# Opening script v3 — first 2 minutes, set the tone

Panel and students may arrive with no clue, or with an LLM summary.
Do not assume. Build the world with them, slow and clear.

## Hook (15 seconds)
"Good morning. Hold one question for fifteen minutes.
Can a record be kept, and deleted, at the same time?
By the end, we will witness one record do exactly that. Live. Here."

## Invite, no waiting (20 seconds)
"Please stop me if a word is unclear.
You do not have to wait for me.
You have my Zenodo record, my deck, my app, my GitHub,
my thesis, and my code review with you.
Open any of them, any time. We will witness it together, live."

## Tone: confluence (30 seconds)
"This thesis sits where many rivers meet.
Law. Policy. Conflict. Infrastructure.
Healthcare, and information logistics.
I know this is a very niche development.
Following it needs an intense view.
So in two minutes, we will all begin to understand
what the conflict is, and what a possible solution could be."

## Three rules, one record (35 seconds)
"Health data moves across Europe. Every access writes a log line.
Three rules touch that one line.
One: keep the log. EHDS Article 73. At least one year.
Two: erase the personal content when the patient asks. GDPR Article 17.
Three: delete the research log six months after the permit ends.
EHDS Article 68, paragraph 12.
Each rule is reasonable alone. Together, they can contradict."

## Why now, Zenodo signal (20 seconds)
"Why now? Policy is being shaped right now, in Norway and in the EHDS.
The technical rules are written by 26 March 2027.
When I published this work, many downloads came from Zenodo.
That tells me this development is arriving at the right time."

## Claim and transition (10 seconds)
"My claim is one sentence. The conflict comes from one word: verifiable.
Read it as readable, the rules cannot all hold.
Read it as accountable, they can.
In the next fifteen minutes, we will witness it here, on record three."

If lost: "Three rules. One record. One word." Then go live. No more law.
Note: say "many downloads" only. Exact Zenodo numbers only if checked live that day.


---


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


---

# Part 2 · Questions

# Plain-English question sheet: why, data, laws, literature, code, audit

Rule for every answer: **short answer first, then the limit, then the page.**
Short sentences. Define each word the first time. No idioms.
Same claims, same numbers, same thesis sections as the deck and the story script.

Story line: **"One record. Two duties. One word decides."**

Key words, defined once:
- **Payload**: the personal content of the record.
- **Accountability record**: who acted, and when. This is what the audit must keep.
- **Floor**: the minimum time the record must stay verifiable.
- **Erasure deadline**: the latest month the payload must be gone.
- **Ceiling**: the latest month the research log may still exist.
- **Commitment**: a seal that proves what the payload was, without showing it.
- **Verifiable**: the word the law never defines. The whole thesis turns on it.

---

## O. Opening script: set the understanding in two minutes, then show it

Read this slowly. About 2 minutes. Then go straight to the live record.

**Hook (10 seconds).**
"Good morning. I would like you to hold one question for the next fifteen minutes: can a record be kept and deleted at the same time? By the end, I will show you one record doing exactly that, here, on this screen."

**Invite the panel (15 seconds).**
"Please stop me if a word is unclear. There is a glossary card on your seat. Nobody is expected to know the law before we start."

**The landscape, in three boxes (40 seconds).**
"Three rules touch the same record. First, the access log must be kept for at least a year (EHDS, Article 73). Second, when the patient asks, the personal content must be erased (GDPR, Article 17). Third, the research log must be deleted six months after the permit ends (EHDS, Article 68(12)). Each rule is reasonable alone. Together, on one record, they can contradict each other."

**Why it matters (30 seconds).**
"Health data moves across borders under the European Health Data Space. From March 2029, the first priority categories must flow across the EU. Every access leaves a log. Every log has a deadline. Nobody has shown, in a formal model, how the three rules fit together."

**Why now (15 seconds).**
"The implementing acts are due on 26 March 2027. The design choices are still open. This is the moment when a design can still be chosen, rather than patched later."

**The claim, in one sentence (10 seconds).**
"The conflict does not come from the laws. It comes from one word, verifiable. Read it one way and the rules cannot all hold. Read it another way and they can. I will show both readings on one record."

**Transition (5 seconds).**
"Here is record three. In the next fifteen minutes, we will watch it, month by month, under both readings."

**If the panel looks lost:** say "Three rules, one record, one word." Then go to the live record. Do not add more law.

---

---

## A. Why this topic

**A1. What is your thesis in one sentence?**
Three European rules can meet on one audit record and conflict. The conflict comes from how we read the word "verifiable". If we read it as "accountable", a design exists that meets all three rules.
*Limit: this is shown in a model and in code, not in a live system.* Thesis: Ch. 1.2, Ch. 4.

**A2. Why Design Science Research (DSR), and not a survey or a case study?**
The problem is a gap in design. Nobody has yet built a design that meets all three rules. DSR is the method for building a design and checking it. A survey asks what people think. A case study looks at one real site. Neither can show that a design is possible.
*Limit: DSR gives a checked design, not a proof that it works in real hospitals.* Thesis: Ch. 3.2.

**A3. Why this thesis?**
Cross-border health records are growing under the European Health Data Space (EHDS). The rules for keeping and deleting records were written separately. Nobody has checked how they fit together on the same record.
*Why me: four years in cross-border logistics taught me that information must move, be kept, and be removed on time. This thesis applies that idea to audit records.* Thesis: Ch. 1.4.

**A4. Why now? The main rules do not apply until 2029.**
The priority data categories must be used across the EU from March 2029. The second group follows in March 2031. The implementing acts are due 26 March 2027. The rules are not yet set, so the choice of design is still open. That is the moment to test it.
*Limit: Norway must still bring the EHDS into the EEA Agreement.* Thesis: Ch. 1.4.

**A5. Why not the competitors? KONFIDO, ZK-EHR, blockchain, crypto-shredding?**
- KONFIDO (2019) uses special hardware, and it treats unchangeable records as a feature. It does not meet the erasure right.
- ZK-EHR (2026) checks access without showing data. It does not cover the conflict between retention and erasure.
- Blockchain keeps every entry forever. That is the opposite of erasure.
- Crypto-shredding deletes a key. Industry sources say it solves the problem, but they give no formal model.

Each one solves part of the problem. None gives a formal model of all three rules together.
*Limit: some sources are preprints, not peer-reviewed. No claim rests on them alone.* Thesis: Ch. 2.8, Table 2.1.

**A6. What is new here?**
Three things. A formal model of the three-rule conflict. A definition of "verifiable" that decides whether the conflict exists. A mechanism that meets that definition.
*Not new: the cryptography itself is standard (AES-256-GCM, commitments, Merkle logs).* Thesis: Ch. 2.8, Ch. 2.10.

---

## B. What data

**B1. What data did you use?**
No real patient data. The main run uses 200 synthetic records. Half are cross-border records (100). Half are research logs from a secure environment (100). A second check uses Synthea patient files, which are synthetic histories in standard FHIR format.
*Limit: the counts come from my generator. They are not real frequencies in Norway.* Thesis: Ch. 3.5, Ch. 5.

**B2. Why synthetic data?**
No real patient data was requested or obtained. Synthetic data let me test the rules without any privacy risk. The records are a test bench, not the object of study. The claims are about how audit records behave under the three rules.
Thesis: Ch. 3.5, Ch. 3.9.

**B3. How good is Synthea?**
Synthea's default output follows the US profile, so its patients are American. Chen et al. (2019) computed clinical quality measures over a large Synthea cohort and compared them with publicly reported state figures. That supports its use as a test bench, not as a copy of Norway.
*Limit: the Norwegian profile is not the default. The realism check does not show Norwegian behaviour.* Thesis: Ch. 3.5.

**B4. How were the 200 records set up?**
Cross-border records: a ten-year floor, which is illustrative. The Norwegian pilot uses six years. Research logs: a one-year floor. The random seed is fixed at 20260915, so anyone can rerun the same records.
Thesis: Ch. 5.

**B5. Why ten years for the floor?**
Ten years is illustrative. The Norwegian pilot sets six years, and that is a policy choice with no statutory basis I could find. I also run 60 and 72 months, and the conflict stays. The result does not depend on the exact number.
Thesis: Ch. 5, Ch. 4; Appendix D.

---

## C. The model and the propositions

**C1. Walk me through the variables.**
- **alpha**: can the payload be read this month? 1 means yes, 0 means no.
- **V**: is the record verifiable this month?
- **beta**: can the patient link be read? This matters only on the broad reading.

The model is about one variable, alpha, plus the rule that links V to alpha.
Thesis: Ch. 4.1, Table 4.1.

**C2. Why months? Why not days?**
The law counts in months for these deadlines. The model uses a monthly grid, so each rule gives one clear month. Days would add detail but not change the result.
*Limit: a monthly grid can hide a one-day overlap at the edge of a window.* Thesis: Ch. 4.6.

**C3. What are C1, C2 and C3?**
- **C1, the floor**: the record must be verifiable for the whole floor window.
- **C2, erasure**: from the deadline on, the payload must be gone (alpha = 0).
- **C3, the ceiling**: after the ceiling, the research log must be gone (alpha = 0).

C1 speaks about V. C2 and C3 speak about alpha. Everything depends on how V and alpha relate.
Thesis: Ch. 4.2 to 4.4.

**C4. What does "tri-lateral" mean?**
It means three rules on the same record: the floor, the erasure right, and the ceiling. Two-rule models are the easy case. This model holds all three together.
Thesis: Ch. 4.5.

**C5. What are the two readings of "verifiable"?**
- **Reading I (readable)**: verifiable means the payload can be read. No law says this. The reference software works this way: it keeps every message whole and never deletes.
- **Reading II (accountable)**: verifiable means three things hold. Who acted and when stays intact. A binding commitment to the payload survives. Every loss of readability is logged.

In Reading I, an erased payload is a broken record. In Reading II, it is the record of a lawful erasure.
(The thesis calls these Semantics I and Semantics II. The deck uses the same names.)
Thesis: Ch. 4.7, Ch. 4.8.

**C6. Walk me through Proposition 1.**
Under Reading I, C2 needs alpha = 0 at the deadline. C1 needs V = alpha = 1 across the floor. If the deadline falls inside the floor window, both cannot hold in the same month. So the model is infeasible.
*Limit: Proposition 1 is almost obvious once the reading is fixed. Its value is showing that the reading causes the conflict.*
Thesis: Ch. 4.7; B3.1.

**C7. Walk me through Proposition 2.**
Under Reading II, we can invalidate the payload at the deadline. Alpha becomes 0, so C2 holds. The accessor fields, the commitment, and the invalidation entry remain. So V stays 1, and C1 holds. The proof is a recipe: invalidate at the earliest deadline.
*Limit: C2 and C3 hold by construction. What can actually fail is the integrity check on the log.* Thesis: Ch. 4.9, B3.5.

**C8. Isn't Proposition 2 true by design? You built it to pass.**
Partly, yes, and the thesis says so. The falsifiable part is the integrity check: if the log or the commitment is broken, V fails. That check is tested with tamper tests, and all three are detected.
Thesis: Ch. 5.7; CODE_REVIEW M4.

**C9. Proposition 3, in plain words?**
It gives the timing condition under which the three rules can be met together for one record. In plain terms: the record's ceiling must end after its floor ends, measured from where the ceiling clock starts. If the clock starts too late, the windows can overlap again. The exact inequality is in the thesis.
*Limit: the anchor depends on the legal start of the ceiling clock, which is itself an interpretation.* Thesis: Ch. 4.6, B3.4.
Thesis: Ch. 4.6, B3.4.

**C10. Proposition 4, in plain words?**
It says that moving the log to another place can meet the ceiling, but not the erasure right, because the right follows the data. It is argued from a stated legal premise, not proved. I say so openly.
Thesis: B3.8.

**C11. What is "the collision with no request"?**
Research logs can conflict even if nobody asks for erasure. Under Reading I, on the broad reading of Article 68(12), 39 of 78 logs with no request still collide. This is a second, independent problem.
*Limit: this needs the broad reading of Article 68(12).* Thesis: Ch. 4.4, Corollary 1.2.

**C12. Walk me through record 3.**
Created in month 11. The request comes in month 115. The deadline is month 116. The floor runs to month 131. From month 116 to 131 the payload must be gone and also verifiable. Under Reading I, that is impossible. Under Reading II, it is fine: the payload is invalidated and the record stays verifiable.
Thesis: Ch. 4, B1.1.

**C13. Walk me through record 100.**
A researcher's log, created in month 7. The permit ends in month 10. The ceiling is month 16 (six months later). The floor runs to month 19. The collision is months 16 to 19. Nobody asked for erasure.
Thesis: B1.2.

---

## D. The laws

**D1. Which laws?**
- **EHDS Regulation (EU) 2025/327**: the main rules on secondary use and on audit logs. Key articles: 68(12) (six-month deletion), 73(1)(e) and 73(2) to (5) (one-year log retention), 105 (dates).
- **GDPR**: Art. 5(1)(c) (data minimisation), Art. 17 (erasure), Art. 17(3)(b) (exemption for legal obligations), Art. 19 (notice to recipients).
- **Recital 26**: pseudonymised data is still personal data.
- **EDPS v SRB, C-413/23 P (2025)**: pseudonymised data can be personal depending on who holds the key.

Thesis: Ch. 1.2, Ch. 2.3.

**D2. Why doesn't Article 17(3)(b) solve it?**
Article 17(3)(b) exempts erasure only so far as it is necessary for a legal duty. The duty to keep the audit record is real. The duty to delete on request is also real. The exemption does not say which duty wins for a given record. So the conflict stays.
Thesis: Ch. 1.2, Ch. 2.3; script slide 6.

**D3. What is the weakest legal step?**
The broad reading of Article 68(12). It says the six-month deletion covers the environment's own access logs. That reading is my interpretation, not settled law. If it is wrong, Corollary 1.2 and one branch of Corollary 2.3 fall away.
*Limit: only an authority can settle it. Datatilsynet has my GDPR question since 23 September. The EHDS question to Helsedirektoratet and the Ministry is still to be asked.* Thesis: Ch. 6, Ch. 7.

**D4. Norway is not in the EU. Does the EHDS apply?**
Not yet. The EHDS must first be brought into the EEA Agreement. The EFTA register lists it as under scrutiny (26 November 2026).
Thesis: Ch. 1.4, Ch. 2.6.

**D5. What does the Norwegian privacy notice say?**
The Helsedirektoratet privacy notice (revised 30 June 2026) says the MyHealth@EU search-and-view log keeps the health professional's name, registration number, role, institution type, place and lookup time for six years. The legal basis is GDPR Art. 6(1)(c) and the Patient Records Act §22.
*Limit: this is a notice, not a decision on the EHDS question.* Thesis: Ch. 2.6, Appendix D.

**D6. Is what remains of the patient's record anonymous?**
No. The residue is pseudonymised, so it stays personal data. The thesis states this as a limit. It does not claim anonymity.
Thesis: Ch. 4.8, Ch. 6.

**D7. Why keep the patient link at all after an erasure request?**
The auditor needs to know which patient a log entry belongs to. Deleting the link would break the audit trail. Keeping it is a residue, and the thesis says so.
Thesis: B4.8.

---

## E. The literature

**E1. What does the literature say?**
- **Crypto-erasure on ledgers**: Aikebaier (2026) is a systematisation. It is a preprint, not peer-reviewed. It names erasure under multiple retention rules as an open problem.
- **Redactable and sanitisable records**: Ateniese et al. (2005, 2017) show that records can be changed in controlled ways. That is different from deleting them.
- **Monitoring GDPR**: Arfelt, Basin and Debois (2019) check GDPR rules over logs. They do not handle the retention conflict.
- **Accumulators**: Camenisch and Lysyanskaya (2002) give the proof tools for revocation.
- **NIST SP 800-88 Rev. 2** recognises cryptographic erasure as a sanitisation method.

Thesis: Ch. 2.4, Ch. 2.5.

**E2. What is the gap?**
The main gap: no published work gives a formal model of the three-rule conflict on the same records. The primitives exist. The model does not.
Thesis: Ch. 2.9.

**E3. Is the literature review systematic?**
It follows a stated protocol, with search rounds, selection criteria, and a Boolean string for replication. Section 2.1.7 states its limits.
*Limit: it is a structured review, not a full systematic review of every database.* Thesis: Ch. 2.1.

**E4. Which sources are weakest?**
The third band of Table 2.1: preprints and industry sources. They are used only to show where the thesis sits. No claim rests on any one of them alone.
Thesis: Ch. 2.8.

---

## F. The code

**F1. What is inside the code?**
- **trf_checker.py**: the model. It checks C1, C2 and C3 month by month, under both readings. It also runs the exhaustive search.
- **crypto_envelope.py**: real AES-256-GCM encryption, with one data key per record.
- **Merkle log**: the append-only log of creation and invalidation entries.
- **z3_check.py**: an independent solver check.
- **sensitivity.py** and **sensitivity_secondary.py**: test how the results move when the floor, the response period and the ceiling change.
- **synthea_layer.py**: the realism check on Synthea payloads.
- **app.py** and **ui.py**: the Streamlit app.
- **norwegian_layer.py** and **cross_sector_check.py**: the Norwegian and cross-sector checks.

Thesis: Ch. 5, Appendix A.

**F2. How does the checker work, step by step?**
1. Create a record with its dates: creation, request, deadline, permit end.
2. For each month, compute alpha (readable) and V (verifiable).
3. Check C1 over the floor window, C2 at the deadline, and C3 at the ceiling.
4. Report any violation with its month.
5. Under Reading II, also check the integrity of the log and the commitment.
Thesis: Ch. 5.

**F3. How does the encryption work?**
Each payload gets its own random 256-bit data key. The payload is encrypted with AES-256-GCM. The key is wrapped with a second key. A salted commitment, a hash, binds the payload without showing it. Erasure means destroying the data key, and the ciphertext and the salt.
*Limit: destroying a key is attested, not proved. A hardware security module is recommended for key custody.* Thesis: Ch. 4.9, B4.1 to B4.3.

**F4. What does the code not do?**
- It does not protect against rewriting the whole log. That needs roots published outside the operator's control. The thesis specifies this and does not build it.
- It is not a deployed system.
- It uses synthetic data only.
- The dynamic accumulator is specified, not implemented.

Thesis: Ch. 5.7, Ch. 6.1.

**F5. How many tests?**
The code review reports 56 automated tests passing. The Z3 check reports 9 of 9. The exhaustive search covers 2 to the power 14 alpha patterns.
Thesis: CODE_REVIEW §1.

---

## G. How the code was audited and fixed

**G1. How was the code audited?**
Two review passes, recorded in CODE_REVIEW.md. The first pass verified every reported figure. Each finding was checked against the code, and the result was rerun from clean.
Thesis: Code review record.

**G2. What did the first pass find?**
One critical and sixteen major findings. The critical one: the reproduction README gave the wrong reference commitment for record 100. An examiner following it would think a correct reproduction had failed. It was corrected in both repositories.
Thesis: CODE_REVIEW §2.

**G3. Which major bugs matter most?**
- The 54 tests cited in the appendix were not in the repository. Now fixed: the tests are included and pass.
- The brute-force check gave a wrong answer when the horizon was too short. It now raises an error.
- The global audit log grew on every rerun of the hosted app. Each population now has its own log.
- The checker exited with code 0 even on failure. It now fails.

Thesis: CODE_REVIEW §2, §3.

**G4. What did the second pass find?**
That the first fix for the audit log was itself flawed. Two populations generated before invalidation shared one log. It is now fixed: each record is bound to its own log when created.
Thesis: CODE_REVIEW §3, P2-C1.

**G5. Did any result change after the review?**
No. A fresh run reproduces every reported figure byte for byte. The changes were to wording, paths, and the checks.
Thesis: CODE_REVIEW §1, §4.

**G6. How do you know the code matches the model?**
Three independent checks agree: the exhaustive search, the Z3 solver, and the Synthea run. The Synthea run changed every commitment, and no count changed.
*Limit: this shows the code implements the model. It is not independent proof of the law.* Thesis: Ch. 5.8.

**G7. What was the red-team review?**
Seven simulated critics, R1 to R7: a cryptographer, a formal-methods reviewer, a data-protection lawyer, a systems engineer, a logistics professor, a prior-art hunter, and a relevance sceptic. Each attack and its answer is recorded.
Thesis: RED_TEAM.md.

---

## H. Hard questions and how to answer them

**H1. "This is crypto-shredding with a new name."**
Concede the primitive is standard. The contribution is the formal model, the definition of verifiable, and the log that survives erasure.

**H2. "Why not delete the record and log the deletion?"**
That is close to the mechanism. The point is that the log must survive, and it must not hold the payload. Deleting the whole record would break the audit chain.

**H3. "Can the operator rewrite the log?"**
Concede. The Merkle log detects a mismatch between a record and its log. It does not stop a full rewrite. A rewrite needs roots published outside the operator's control. That is specified, not built.

**H4. "Is the residue anonymous?"**
No. It is pseudonymised, so it stays personal data. That is a limit.

**H5. "Who endorses Reading II?"**
No authority has yet. The question is open with Datatilsynet and not yet asked to Helsedirektoratet. The thesis says so.

**H6. "Isn't Proposition 1 trivial?"**
Yes, once the reading is fixed. Its job is to show that the reading is the cause.

**H7. "Synthetic data. What can it show?"**
It shows that the design works on realistic structure. It does not show Norwegian frequencies or costs.

**H8. "What would change your mind?"**
A regulator rejects Reading II, or a real log shows that the integrity check fails in practice.

**H9. "Why is this a logistics thesis?"**
The problem is information moving, being kept, and being removed on time. That is logistics of information.
Thesis: Ch. 1.4, Ch. 2.7.

**H10. "What is your contribution in one sentence?"**
The conflict comes from reading "verifiable" as "readable". Read it as "accountable", and the design meets all three rules.

---

---

## I. Design Science Research (DSR), in full

**I1. What is Design Science Research?**
DSR is a method for research that builds a useful designed thing (an "artefact") and checks it against a real problem. Here the artefact is a model, a mechanism, and a working demonstration. The question it answers is "can this be designed, and does it work?" rather than "what do people think?"
*Academic: DSR builds and evaluates artefacts against a problem environment (utility) and a knowledge base (rigour) (Hevner et al., 2004).* Thesis: Ch. 3.1, pp. 37 to 39.

**I2. Why DSR and not another method?**
Four reasons, in plain terms:
- A survey or interview gives opinions. Our problem is a conflict between rules. Opinions cannot show that a design is possible.
- A literature review alone gives synthesis. But the gap is that no design exists. A review cannot fill a gap that is a missing design.
- Formal methods alone give a model with no working system. That leaves the question "does it run?" open.
- DSR gives a design, a check of the design, and a clear statement of what it does not show.

*Academic: the problem is a missing artefact, so a design-oriented method is the appropriate paradigm (Hevner et al., 2004; Peffers et al., 2007).* Thesis: §3.1 and §3.2.

**I3. What are Peffers' six activities, and where are they in the thesis?**
1. Problem identification: the conflict, shown from primary sources (Ch. 1 and 2).
2. Objectives: the research question and three sub-questions (Ch. 1.3).
3. Design and development: the TRF Model, the two readings, the propositions, the mechanism (Ch. 4).
4. Demonstration: the code, on 200 synthetic records (Ch. 5).
5. Evaluation: proofs, exhaustive search, the Z3 solver, the Synthea check, and limits (Ch. 5 and 6).
6. Communication: the thesis and the app (Ch. 6 and 7).

*A formal-modelling step is added between 2 and 3, because the problem is first stated as a feasibility question.* Thesis: §3.2 and §3.3.

**I4. What kind of artefacts did you make?**
Two of Hevner's four levels, claimed honestly:
- a **model** (the TRF Model: variables, three rules, two readings, propositions);
- a **partial instance** (the checker and the viewer, over synthetic data).

No deployed system is claimed. The mechanism specification could also be read as a method. That reading is mine, and the thesis does not say it.
Thesis: §3.3, §5.2.

**I5. How was the artefact evaluated?**
Analytically, not in a live setting. Internal validity is checked by proof and by executable checks. External validity is checked against verified infrastructure, requirement by requirement (Table 4.1). Reliability is checked by a fixed seed, so anyone can rerun the same results.
*Limit: this is an artificial evaluation. Utility in real operation, and whether people accept the design, are not evaluated.* Thesis: §3.7, §6.6.

**I6. Why were interviews designed but not run?**
The instrument is in Appendix C: eight experts, a semi-structured guide, and 16 rating items. Running it means processing personal data about identifiable people. That needs Sikt notification, which takes four to six weeks. The thesis lists it as future work.
*Limit: the evaluation does not include practitioner views.* Thesis: §3.8, Appendix C, §7.5.

**I7. How does DSR fit Hevner's seven guidelines?**
The thesis does not table them. I mapped them myself, in the viva book (B5.5). Problem relevance: the 2029 deadline and the Norwegian pilot. Rigour: primary legal sources, stated proofs, a reproducible code base. Contributions: four bounded contributions.
*Limit: this mapping is my reading, not the thesis's own.* Thesis: Statement of Contribution, pp. ix to x.

---

## J. The literature review, section by section

**J1. What is the literature review for?**
It answers three questions: what does the law require, what has been built, and where is the gap. It has seven parts, 2.2 to 2.8, then the gaps (2.9) and the positioning (2.10).

**J2. Section 2.1: how was the review done?**
It states a protocol: the sources searched, the search rounds, the selection criteria, and a Boolean string so others can repeat it. Section 2.1.7 names its limits.
*Limit: it is a structured review, not an exhaustive one.* Thesis: Ch. 2.1.

**J3. Section 2.2: the cross-border landscape.**
The EHDS Regulation (EU) 2025/327 entered into force on 26 March 2025. It is phased in over several years. Cross-border exchange already runs on the NCP platform (NCPeH in Norway). The two layers are now converging.
Thesis: §2.2.

**J4. Section 2.3: the three retention regimes.**
This is the core tension. Three sources each set a duty, and none resolves the others:
- the technical audit profile (IHE ATNA), which sets audit logging;
- the EHDS Regulation, which sets the one-year log floor and the six-month deletion ceiling;
- GDPR Article 17, which sets the right to erasure.

Thesis: §2.3, §1.2.

**J5. Section 2.4: cryptographic approaches.**
Four strands: trusted hardware (KONFIDO), blockchain audit logs, zero-knowledge proofs (ZK-EHR), and crypto-shredding and erasure in integrity structures. Each addresses part of the problem.
*Limit: the cryptographic primitives are established. The contribution is not a new primitive.* Thesis: §2.4.

**J6. Section 2.5: formal approaches to compliance.**
Legal compliance can be treated as a satisfiability problem. Feng et al. (2023) do this for legal rules with temporal logic and SMT solvers. Our method follows the same tradition, so the novelty claim is bounded.
Thesis: §2.5.

**J7. Section 2.6: the Norwegian infrastructure.**
Three layers: governance through Helsedataservice, data custodians (registries), and analytical processing in secure environments. Folkehelseinstituttet has been designated the national coordinating access body. The number of access bodies is not yet settled.
Thesis: §2.6.

**J8. Section 2.7: the information logistics framing.**
The problem is framed as the flow and storage of information under rules. The framing uses the discipline's own definitions. It is why this is a logistics thesis.
Thesis: §2.7.

**J9. Section 2.8: the comparison.**
Table 2.1 compares the nearest systems on six points: cross-border scope, hardware dependency, erasure, primary or secondary use, Norwegian context, and a formal model of the conflict. Only this thesis has a formal model of the conflict and cross-border scope together.
*Limit: some rows are preprints or industry sources. They show position, not weight.* Thesis: §2.8, Table 2.1.

**J10. Section 2.9: the four gaps.**
1. Formal: no published formal model of the three rules together. This is the primary gap.
2. Application: the primitives exist, but nobody applied them to this audit trail.
3. Context: Norway's SPE criteria are still in hearing form, and the operational reality is fragmented.
4. Legal-technical: the regulatory corridor for key deletion has not been mapped onto audit trails.

Thesis: §2.9.

**J11. Section 2.10: the positioning.**
The thesis claims the formal characterisation, the reading of verifiability, and the mechanism. It does not claim the primitives, the general method, or the reconciliation idea itself.
Thesis: §2.10.

---

## K. Competitors and rival designs

**K1. Who are the closest competitors?**
- **KONFIDO (2019)**: a blockchain audit log on OpenNCP, with trusted hardware (Intel SGX). It treats unchangeable records as a feature, so it does not meet erasure.
- **ZK-EHR (Albalwy, 2026)**: zero-knowledge checks of access across institutions. It handles revocation, not the retention conflict.
- **Ledger crypto-erasure (Aikebaier, 2026)**: a systematisation of erasure on public ledgers. It excludes retention law by scope.
- **Crypto-shredding pattern (VeritasChain, 2026)**: delete a key on request. Industry source, asserted, no model.
- **SPUHiN criteria (2025)**: a Norwegian policy framework. It does not address erasure at any grade.

Thesis: Table 2.1.

**K2. What is the difference from each?**
- Against KONFIDO: our design is software only, and personal data stays off the log.
- Against ZK-EHR: we address retention, not just access.
- Against Aikebaier: we treat all three rules, not only erasure.
- Against crypto-shredding: we add the ceiling, a formal model, and a checkable record.

Thesis: Table 2.1, §2.4.

**K3. Which rival designs did you test?**
Six rivals, each with a reason it fails:
1. Do nothing and rely on Article 17(3)(b). Fails, because the exemption covers only what is necessary, and Article 68(12) has no such exemption.
2. Anonymise the record. Fails, because accountability needs identifiable logs.
3. Pseudonymise only. Fails, because pseudonymised data is still personal data (Recital 26).
4. Delete the whole entry and log the deletion. Fails the floor, because there is no commitment to show what was deleted. We concede it is close for cross-border records.
5. Keep recoverable encrypted copies (DePaul). Fails the ceiling, because keyed copies stay personal data.
6. Move the logs out at permit closure. Meets the ceiling, but not the right (Proposition 4).

Thesis: §4.10.

**K4. What is the strongest attack on novelty?**
"This is framing, not a contribution." Our answer: the framing has consequences. Proposition 1 rules out a whole class of designs. The mechanism follows from the proof.
*The second attack: "DePaul already did this."* They reach a similar engineering insight, and we credit it. The difference is direction: they keep recoverable copies, which the ceiling forbids, and they have no verifiability semantics.
Thesis: B6.3, §2.4.

---

## L. The propositions, in plain English and in academic form

**L1. What is the model, in one paragraph?**
Each record has one key variable, alpha: can the payload be read this month? A second variable, V, says whether the record is verifiable. Three rules apply: C1 (the floor: stay verifiable for the floor window), C2 (erasure: payload unreadable from the deadline), C3 (ceiling: research logs gone six months after the permit ends, on the broad reading). The result depends on how V relates to alpha.
Thesis: §4.2 to §4.5.

**L2. Proposition 1, plain.**
If "verifiable" means "readable", some records have no possible schedule. That happens when the erasure deadline falls inside the floor window. The two demands contradict each other in one month.
*Academic: under Semantics I, the constraint system {C1, C2, C3} is infeasible for any record whose erasure or ceiling deadline falls on or before the end of its floor window.* Thesis: §4.6, B3.1.
*Limit: Proposition 1 is nearly immediate once the reading is fixed. Its value is that it shows the reading is the cause.*

**L3. Corollary 1.1, plain.**
For cross-border records under the Norwegian six-year pilot floor, any erasure request arriving before the last month of the window collides.
*Academic: infeasible whenever t_r(a) ≤ t(a) + F(a) − δ, with F the national floor.* Thesis: §4.6, B3.2.

**L4. Corollary 1.2, plain.**
Research logs collide even with no erasure request, if the ceiling reaches them on the broad reading. In our run, 39 of 78 such logs collide.
*Academic: the ceiling disjunct of Proposition 1, applied to secondary records with ρ = 1, gives infeasibility without any request.* Thesis: §4.6, B3.3.
*Limit: this needs the broad reading of Article 68(12). The authority has not confirmed it.*

**L5. Proposition 2, plain.**
If "verifiable" means "accountable", every record can meet all three rules, whatever the dates and the floor.
The trick: at the deadline, we invalidate the payload (alpha becomes 0). The accessor fields, the commitment, and the invalidation entry stay, so the record stays verifiable. No rule is broken.
*Academic: under Semantics II, {C1, C2, C3} is jointly satisfiable for every record, request pattern, and floor, by constructive invalidation at t^I = min(t_r + δ, t_π + 6, t + P).* Thesis: §4.7, B3.5.
*Limit: C2 and C3 hold by construction. The part that can fail is the integrity check on the log.*

**L6. Corollaries 2.1 and 2.2, plain.**
- 2.1: the system does not need to predict the future. It reacts when a request or a permit expiry happens.
- 2.2: the same mechanism works whatever floor the law or the controller sets.

*Academic: t^I is a minimum of event times, each known when its event occurs; F enters C1 only as the window's end.* Thesis: §4.7, B3.6.

**L7. Corollary 2.3, plain.**
If an auditor needs part of the logged data, keep that part with the accessor fields. This works everywhere, except where the kept part is health data in a research environment. There the old collision comes back for that part.
*Academic: partition the payload into needed and rest parts, and retain the needed part; the trajectory of Proposition 2 applies to the rest.* Thesis: §4.7, B3.7.

**L8. Proposition 3, plain.**
A ceiling clashes with a floor only if it ends on or before the floor ends. If both clocks start at the same time, the clash is visible in the statute. If the clocks start at different events, the statute can look harmless. Only each record's dates reveal the clash.
*Academic: with a floor of F months from t(a) and a ceiling of L months from e(a) ≥ t(a), joint satisfiability holds iff e(a) + L > t(a) + F.* Thesis: §4.6, B3.4.
*Limit: the anchor depends on the legal start of the ceiling clock. That start is an interpretation.*

**L9. Proposition 4, plain.**
Moving the logs to another place can meet the ceiling. It does not meet the right to erasure, because that right follows the data to whoever holds it.
*Academic: this result depends on the explicit legal premise that a controller receiving a relocated record also receives the Article 17(1) obligation.* Thesis: §4.10, B3.8.
*Limit: the premise is stated, not derived. A lawyer can reject it.*

**L10. What is "proved" and what is "argued"?**
Propositions 1 to 3 are proved, informally, and checked by code and by the Z3 solver. Proposition 4 is argued from a stated premise. The thesis keeps the two apart.
Thesis: §4.6 to §4.10, Ch. 5.

---

## M. The code: components, and how to run them

**M1. What are the main components?**
- **trf_checker.py**: the feasibility checker. It generates the 200 records, checks C1 to C3 month by month under both readings, and runs the exhaustive search. Running it reproduces 95, 90, 39, 0 and 138. This is the load-bearing component.
- **crypto_envelope.py**: an optional module with real AES-256-GCM. Each payload gets its own random 256-bit data key. Destroying the key makes the payload unrecoverable. Destruction itself is attested, not proved.
- **z3_check.py**: an optional module. It asks the Z3 solver whether any record, inside the stated bounds, contradicts Propositions 1 to 3. Each check is posed as "find a counterexample".
- **sensitivity.py** and **sensitivity_secondary.py**: test how the results move when the floor, the response period and the ceiling change.
- **synthea_layer.py**: the realism check. It replaces the synthetic byte strings with Synthea FHIR R4 records and reproduces the realism table.
- **norwegian_layer.py** and **cross_sector_check.py**: the Norwegian context and a police-register case outside health.
- **app.py** and **ui.py**: the Streamlit app. The app shows results from the checker unchanged. The interface computes nothing itself.

Thesis: Ch. 5 and Appendix A.

**M2. How does the checker decide a record?**
1. Create the record: creation, request, deadline, permit end.
2. Each month: compute alpha and V.
3. Check C1 across the floor, C2 at the deadline, C3 at the ceiling.
4. Report any violation with its month.
5. Under Semantics II, also check the log and the commitment.

Thesis: Ch. 5.

**M3. How does the encryption work, in plain words?**
A random key is made for each payload. The payload is encrypted with it. The key is wrapped with a second key. A salted commitment, a hash, proves what the payload was without showing it. Erasure means destroying the data key, and the ciphertext and salt.
*Limit: destroying a key is attested, not proved. A hardware security module is recommended.* Thesis: B4.1 to B4.3, §4.9.

**M4. What is the Merkle log?**
An append-only list of entries, built as a tree. Each entry can be proved to be in the log with a short proof, against a root hash. The construction follows Certificate Transparency.
*Limit: it detects a mismatch between a record and its log. It does not, by itself, stop someone rewriting the whole log. A root published outside the operator's control is needed for that.* Thesis: B4.3, Ch. 5.7.

**M5. How do I run it?**
From the code repository: `python3 trf_checker.py` prints the four headline numbers and the invalidation count. `python3 z3_check.py` runs the solver check if the Z3 package is installed. The Streamlit app runs the same code.
Thesis: Appendix A.

**M6. What does the code not do?**
- It does not stop a full log rewrite on its own.
- It is not deployed.
- It uses synthetic data.
- The accumulator is specified, not built.

Thesis: Ch. 5.7, Ch. 6.1.

---

## N. General master defence questions, short answers

**N1. What is your research question?**
How can a verifiable crypto-erasure mechanism reconcile the three retention rules for cross-border health data under the EHDS, while keeping audit integrity in a Norwegian setting? Thesis: §1.3.

**N2. What are your three sub-questions?**
SQ1: where exactly do the rules conflict, and under what conditions are they jointly satisfiable? SQ2: can an invalidation mechanism satisfy all three? SQ3: how would it fit Norway's infrastructure? Thesis: §1.3.

**N3. What is your contribution?**
Four bounded contributions: the formal model, Propositions 1 to 3 proved and checked, the mechanism specification with its residue, and the Norwegian integration analysis. Thesis: Statement of Contribution.

**N4. What is new, and what is borrowed?**
New: the formal model of the three-rule conflict, and the reading of verifiability that decides it. Borrowed: the cryptography, the Merkle log, the satisfiability method. Thesis: B6.1.

**N5. What are the limits?**
Synthetic data. No deployment. Informal proofs. Key destruction attested, not proved. The residue is pseudonymised, not anonymous. The broad reading of Article 68(12) is unconfirmed. Thesis: Ch. 6.

**N6. How valid is your evaluation?**
Internal validity: proofs and executable checks. External validity: the requirements in Table 4.1. It is artificial, not naturalistic. Thesis: §3.7.

**N7. How reliable is it?**
Deterministic, with a fixed seed (20260915), and every command has a recorded output. The results reproduce byte for byte after review. Thesis: CODE_REVIEW §1.

**N8. What about ethics?**
No real patient data was requested or obtained. Interviews were designed but not run, pending Sikt notification. Thesis: §3.9.

**N9. How does this generalise?**
The structure (floor, right, ceiling) is probably not specific to health. A Norwegian police-register case shows the same structure outside health. Thesis: §6.9, §6.10.

**N10. What future work follows?**
Run the practitioner panel after Sikt approval. Get legal answers from the authorities. Build the roots and the accumulator. Test in a real environment. Thesis: §7.5.

**N11. What would you do differently?**
Possible answer, as the candidate: earlier contact with the authority, and an interview run sooner. Be honest and specific, not defensive.

**N12. Why is this a logistics thesis?**
It is about information flow, storage, and removal under rules. The discipline's own definitions cover that. Thesis: §2.7.

**N13. What did you learn?**
Accurately: that the conflict sits in one word, not in the rules. And that a formal model can change what counts as a solution.

**N14. Why this supervisor?**
Prof. João Ferreira supervised the project. Keep this answer factual, and name what he contributed.

**N15. How much of the work is yours?**
The model, the mechanism, the code, and the analysis are mine. Use of AI tools is declared in the thesis (AI declaration), with the links. Say this plainly.

**N16. Can the law change the answer?**
Yes. If the authority rejects Reading II, the mechanism fails. If the authority confirms the broad reading, Corollary 1.2 stands. The model shows exactly which assumption each result depends on.

**N17. Why not ask a lawyer?**
We do not give a legal opinion. The thesis states its legal reading, cites its sources, and asks the authorities. That is the honest position.

---

---

## P. How the work was done: method, truth, and AI (for Björn)

**P1. How did you actually code this? What was the thought process?**
Specification first, code second. I wrote the formal model in words and symbols, then coded the checks so that each check mirrors one rule. Then I attacked the code: exhaustive search over every pattern of readable months, a separate Z3 solver check over all parameter values in the stated bounds, tamper tests on the log, and two independent review passes recorded in CODE_REVIEW.md. Each finding was verified against the code before it was accepted.
*Limit: the code shows the model is implemented. It does not show the law says what the model assumes.* Thesis: Ch. 5, CODE_REVIEW.md.

**P2. Who wrote the code?**
Claude, an AI model, drafted much of the Python under my direction. I specified the behaviour, checked each function against the model, reran every result, and I answer for the whole. The thesis declares this in its AI assistance statement.
Thesis: Use of AI assistance (submission front matter).

**P3. How do you know the AI is telling the truth?**
We do not treat the AI as a source of truth. Three rules applied:
- Every legal quotation was checked against a primary source (EUR-Lex for the Regulation, the Helsedirektoratet privacy notice for the Norwegian log), not against the AI's memory.
- Every number in the thesis is regenerated by code. If the code and the text disagree, the code is right, and the text is fixed. The code review found stale numbers and fixed them.
- Every claim that rests on a single source, or a preprint, is labelled as such in the bibliography.
*Limit: a check against a source is only as good as the source. Where a source is a preprint, or the authority has not answered, the thesis says so.*

**P4. What is hallucination, and how did you guard against it?**
A hallucination is a confident output that is not supported by any source. In this project, the risk was a made-up citation or a made-up legal reading. The guard was verification at source: each reference was checked, and the bibliography flags entries whose full source was not retrieved directly. Where I could not verify, I wrote it as unverified, not as fact.

**P5. What is drift? Did it happen here?**
Drift is when documents or code slowly stop matching each other. It happened. The code review found a README with a wrong reference value, tests cited in the thesis that were not in the repository, and a checker that exited with success on failure. Each was found by comparing artefacts, and each was fixed and recorded. The version register and the change trail exist to catch drift.

**P6. What is the difference between accuracy, validity, and reliability?**
- Accuracy: the output matches the fact or the number. Example: 95 violations reproduce on rerun.
- Validity: the measure or design captures what it claims to capture. Example: does "verifiable" mean readable, or accountable? That is a validity question, and the thesis argues it openly.
- Reliability: the result repeats under the same conditions. Example: a fixed seed, byte-identical reruns.
Thesis: Ch. 3.7.

**P7. Concepts of truth: what kind of truth is a proof?**
A proof is true relative to its assumptions. Propositions 1 to 3 are true given the stated model and the stated reading. They say nothing about whether the reading is the law. That is why Proposition 4 is argued from a stated premise, and why the thesis labels the interpretive steps as interpretive.

**P8. Is a model a description of reality, or a tool?**
Both, and the thesis is explicit about which claim is which. The model describes what follows from the rules as written and the stated reading. It is a tool for showing where the rules conflict. It is not a claim about how hospitals behave.

**P9. Correspondence, coherence, pragmatism: which one is your standard?**
Correspondence for the legal text: the quotations match the source. Coherence for the model: the propositions follow from the definitions and the checks agree. Pragmatism for the design: the mechanism does what the model says, and the code shows it. I would call the thesis mainly coherent and checked, not correspondent in every legal point. The unresolved legal points are the honest gap.

**P10. How do you make sure the work is defensible as research?**
Five habits: state the assumptions before the results; separate proofs from arguments; reproduce every number from code; list the limits before the examiner does; send the interpretive questions to the authorities. The red-team review simulated seven critics, and each attack and its answer is recorded.
Thesis: Ch. 3, RED_TEAM.md.

**P11. Why did you use AI at all, if it can be wrong?**
Because the work is large and checking is cheap when the sources are primary. The AI sped up reading, drafting, and code. The checks against sources, the reruns, and the reviews are what make the output defensible. The thesis says where AI was used, and which parts are the author's decisions.

**P12. Who is responsible for a wrong claim in the thesis?**
I am. The declaration says the author is answerable for the whole. If the panel finds an error, the right answer is: which claim, what the source says, and the fix.

**P13. What would make you change your mind about the thesis?**
A regulator rejecting Reading II, or a real log showing that the integrity check fails. The thesis names those two failure points.

**P14. What is the falsifiable part of your claim?**
The integrity check on the log and the commitment. If the log is broken or the commitment fails, the record stops being verifiable under Reading II. The tamper tests check this, and all three are detected.

**P15. What is your research method, in one sentence?**
Design Science Research: build a formal model and a mechanism, check them in code and proof, state the limits, and send the legal questions to the authorities.

---

## Q. Cryptography, in plain words (for Joel)

**Q1. What is the envelope encryption, step by step?**
Each payload gets its own random 256-bit data key. The payload is encrypted with that key using AES-256-GCM. The data key is wrapped (encrypted) with a second key. To erase, destroy the data key. The ciphertext without the key is unreadable.
Thesis: crypto_envelope.py; B4.1.

**Q2. Why AES-256-GCM?**
It is an authenticated encryption scheme: it both hides the payload and detects tampering. It is a standard, widely reviewed scheme. I used it, I did not invent it.

**Q3. What is the nonce, and what goes wrong if it repeats?**
A nonce is a number used once per encryption. With GCM, reusing a nonce under the same key is a serious failure: it can leak information and break authentication. Each encryption in the code uses a fresh random nonce.
*Limit: the code is a demonstration, not a production key-management system.*

**Q4. What is the associated data, and why bind the record ID?**
Associated data is information that is authenticated but not encrypted. The code binds the record ID to the ciphertext. So a ciphertext cannot be moved to another record without detection.

**Q5. What is a commitment, and why salt it?**
A commitment is a hash-based seal over the payload. It is hiding (it does not reveal the payload) and binding (it cannot be opened to a different payload). The salt is random data added before hashing, so that a guessable payload cannot be matched by brute force.
Thesis: B4.2.

**Q6. Is your commitment really hiding? Where do salts come from?**
Hiding relies on the salt being secret and random and on the hash being one-way. Salts come from a cryptographic random source, one per record. If the salt is destroyed with the payload, the commitment stays but reveals nothing.
*Limit: a commitment over a low-entropy payload with a known salt can still be attacked. That is why the salt is destroyed on erasure.*

**Q7. What is a Merkle tree, and what does an inclusion proof show?**
A Merkle tree hashes entries pairwise up to a single root. An inclusion proof shows that an entry is under a given root, using about log2(n) hashes. It shows membership, not the content, and it does not show that the whole log was not rewritten.
Thesis: B4.3.

**Q8. Why is a Merkle log not enough to stop a rewrite?**
Because the root must be published outside the operator's control. Without a published root, the operator can build a new tree that is internally consistent. Consistency proofs between published roots would detect this. The thesis specifies that and does not build it.
Thesis: Ch. 5.7, Ch. 6.1.

**Q9. What is the difference between a consistency proof and an inclusion proof?**
An inclusion proof: this entry is in the log under this root. A consistency proof: the log under the newer root extends the log under the older root, with no rewrite. Both are needed to detect rewriting.

**Q10. Why is this not the same as a blockchain?**
A blockchain keeps every entry forever by design and replicates it. Our log holds no personal payload and no key material. The log stores accessor fields, commitments, and invalidation entries. Nothing in it needs deleting.

**Q11. Why not redactable signatures or chameleon hashes?**
They let an editor change a record while keeping a valid signature. That weakens the binding: someone holding the trapdoor can rewrite history. The thesis keeps the log append-only and keeps erasable content out of it entirely.
Thesis: §2.4, Table 2.1.

**Q12. What is key destruction, and can you prove it?**
Key destruction means the key material is overwritten or removed. You cannot prove a key was destroyed by looking at software, because copies may exist in memory, swap, or backups. The thesis states this as attested, not proved, and recommends a hardware security module for key custody.
Thesis: §4.9, B4.7.

**Q13. What about backups? Does a backup keep the key?**
That is the hard case. A backup that contains a wrapped data key, but not the wrapping key, is unreadable. A backup that contains the wrapping key may still open the payload. The design requires that wrapping keys are not copied into backups, or are destroyed on the same trigger. This is an operational requirement, not a proved one.
Thesis: B4.7.

**Q14. What is an HSM, and what does it give you?**
A hardware security module holds keys in a tamper-resistant device and can be configured to refuse export and to log destruction events. It gives strong custody assurance. It does not, alone, give a proof that a key was destroyed.

**Q15. What is crypto-shredding, and how is your design different?**
Crypto-shredding deletes a per-subject key so the data becomes unreadable. Our design uses that idea for the payload. The difference: we add the audit log that survives the erasure, the invalidation entry with its legal ground, and a formal model that decides when the rules can be met.
Thesis: §2.4, B6.2.

**Q16. Is the design post-quantum?**
Partly, and the thesis says where. Deleting the ciphertext, not just the key, removes the exposure a retained ciphertext would carry to future cryptanalysis, quantum capability included. The thesis also cites quantum encryption with certified deletion (Broadbent and Islam, 2020) and a classical proof-of-secure-erasure line (Bursuc et al., 2024). Those are the boundary where a deletion could be proven rather than attested.
*Limit: the thesis does not analyse quantum attacks on the chosen primitives. Do not claim more.* Thesis: Ch. 4 (ciphertext step), Ch. 2 (third strand), Ch. 6.3, Ch. 7.5.

**Q17. What is your threat model?**
The adversary is an operator who wants to keep erased data or rewrite the log. The mechanism protects against reading the payload after destruction, and it detects divergence between a record and its log. It does not protect against a fully rewritten log, without published roots, and it does not protect against copies made before destruction.

**Q18. What does a zero-knowledge proof add, and why is it not used?**
A zero-knowledge proof can show a statement is true without revealing the underlying data. It would be useful for proving completeness of invalidation. The thesis found it unnecessary for the core mechanism and places it in future work.
Thesis: §3.2, §7.5.

**Q19. What is an accumulator, and why is it only specified?**
A dynamic accumulator represents a set compactly and supports proofs of membership and revocation. The thesis names it for the revocation step and does not build it. It needs a trusted manager, and building it would be a separate project.
Thesis: Ch. 2.4, Ch. 6.1.

**Q20. What is the failure mode you are most worried about?**
Someone keeping a copy of the key, or an operator rewriting the log without published roots. Both are named as limits, and both are addressed in the operational requirements.

---

## R. Rival designs and the DSR, deeper (for the panel)

**R1. Explain each rival in one sentence, then say why it fails.**
- Do nothing, rely on Article 17(3)(b): the exemption covers only what is necessary, and Article 68(12) has none.
- Anonymise: accountability needs identifiable logs.
- Pseudonymise: still personal data (Recital 26).
- Delete the entry and log the deletion: breaks the floor, because there is no commitment to show what was deleted. We concede it is close for cross-border records.
- Keep recoverable copies (DePaul): the ceiling forbids keyed copies.
- Move the logs at permit closure: meets the ceiling, not the right (Proposition 4).
Thesis: §4.10.

**R2. Why not just use KONFIDO's blockchain?**
Because it treats immutability as a feature, and our problem is that immutability conflicts with erasure. It also depends on trusted hardware. Our design is software only and keeps personal data off the log.

**R3. Why not ZK-EHR, which is a more recent paper?**
ZK-EHR checks access without revealing identity, across institutions. That addresses access control. It does not address the retention conflict, which is the question here.

**R4. Is your work just a new framing of known ideas?**
Partly, and the thesis says so. The primitives are standard. The contribution is the formal characterisation of the three-rule conflict and the reading of verifiability that decides it. Proposition 1 rules out a class of designs, so the framing has consequences.

**R5. What does a DSR evaluation prove, and what does it not?**
It shows the artefact works against the stated objectives, in the stated environment, on the stated instances. It does not show that anyone uses it, that it is cheap, or that it is accepted by authorities.
Thesis: §3.7, §6.6.

**R6. What is the artefact in DSR terms?**
The TRF model, the two readings, the propositions, the mechanism specification, and the executable checker. These are the constructs, the model, and the instantiation. The thesis claims two of Hevner's four levels.

**R7. Why was the research question built this way?**
It asks how the three rules can be reconciled, which is a design question, not a yes-or-no question. The sub-questions ask where the conflict is, whether a mechanism satisfies all three, and how it fits Norway.
Thesis: §1.3.

**R8. Why is the literature review a narrative review, not systematic?**
Because the question is about a gap in design, not about a population of trials. A systematic sweep would have been the wrong tool. The thesis states the review's type, its search rounds, and offers a prospective Boolean protocol for a systematic test.
Thesis: Ch. 2.1, Appendix B.

**R9. Which literature is strongest, and which is weakest?**
Strongest: the legal texts and the cryptographic primitives (NIST, Certificate Transparency). Weakest: the preprints and industry sources, which the thesis uses only to show where the work sits.
Thesis: Table 2.1.

**R10. Why cite Feng et al. (2023)?**
They show that legal compliance can be checked by satisfiability with temporal logic. That is the method family we belong to. Our contribution is the specific conflict and the verifiability parameter.

---

## S. More general defence questions

**S1. What is the one result you want the panel to remember?**
The conflict depends on one reading of "verifiable". Under the readable reading, 95 violations on 200 synthetic records. Under the accountable reading, 0.

**S2. What is the practical use of this?**
A design choice for the implementing acts and for Norway's access bodies. It tells them which records need invalidation, when, and what the auditor can still check afterwards.

**S3. Who would use it?**
Operators of National Contact Points, operators of Secure Processing Environments, Helsedataservice, and the authorities who write the implementing acts. The thesis does not claim adoption.

**S4. What does it cost?**
Per-record key management. The thesis argues this is bounded and auditable but does not quantify it.
Thesis: §3.7, fifth limitation.

**S5. Why should the examiners believe the numbers?**
The numbers reproduce from code with a fixed seed. Two review passes and a red-team review checked the code and the text. The code is public.

**S6. What if the authority rejects your reading?**
Then the mechanism does not satisfy the rules as the authority reads them, and the thesis says so. The model shows which assumption each result depends on, so the disagreement is specific, not general.

**S7. What is the difference between your claim and your evidence?**
The claim is that the design is feasible in the model and checkable in code. The evidence is proofs, executable checks on 200 synthetic records, and the Z3 check. The evidence does not show legal acceptance or deployment.

**S8. How would you test this in the real world?**
Run the mechanism in a sandbox at one National Contact Point or one Secure Processing Environment, with the authority's agreement, and measure the key-management cost and the audit outcomes.
Thesis: §7.5.

**S9. Is there any risk to patients in your design?**
The residue remains pseudonymised personal data, and the design keeps accessor fields. The thesis states this residue and its risk as a limit, not as a solved problem.

**S10. Why do you say "tri-lateral"?**
Because three obligations act on the same record: the floor, the erasure right, and the ceiling. "Tri-lateral" names those three.

---

*Pages refer to the thesis and the code repository. Full derivations are in the viva book, Part B.*
