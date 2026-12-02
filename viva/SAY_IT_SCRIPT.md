# Say-it script: the defence in your own simple words

Defence tomorrow. This file is the only thing to practise from tonight. Everything in it matches the thesis, the deck and the app. Page references use the printed thesis page (T p.) and the viva book PDF page (VB p.).

**One story runs through every slide.** A hospital keeps a logbook of everyone who looks at a patient's file. Three rules act on each line: keep it, erase it on request, clear it from the research room. The rules seem to fight, but the fight comes from what we assume "check the line" means. Lock the details in a box, keep who-and-when visible, burn the key when the law says so, and write down that you burned it. Then every rule is obeyed.

---

## Part 1. The memory card (learn this first, 10 minutes)

One anchor word per slide. If you blank, the word gives you back the slide.

| # | Slide | Anchor | The one thing it must land |
|---|---|---|---|
| 1 | Cover | **keep and delete** | One record, two demands |
| 2 | Promise | **one word** | The problem comes from a word, not the law |
| 3 | Record | **logbook line** | The subject is the audit record, not the health record |
| 4 | Strip | **clock** | Deadline inside the keep window means collision |
| 5 | Research | **no request** | Research logs collide even if nobody asks |
| 6 | Fixes | **near misses** | Every quick fix breaks one rule to meet another |
| 7 | Model | **V and alpha** | Keep is written on V, delete is written on alpha |
| 8 | Word | **readable or accountable** | Two meanings of verifiable |
| 9 | Result | **Prop 1, Prop 2** | Readable: impossible. Accountable: always possible |
| 10 | Mechanism | **locked box** | Encrypt, seal, burn the key, log the burning |
| 11 | Audit | **inspector** | What can be checked after, and what cannot |
| 12 | Evidence | **90, 95, 39, 138, 0** | The code reproduces the propositions |
| 13 | Demo | **show it** | Record 3 at month 116, then the ledger |
| 14 | Limits | **not claimed** | Limits first; two questions only authorities settle |
| 15 | Forward | **what could be** | Three bodies can make it the default |
| 16 | Close | **delete, keep, log** | Four contributions, then the motto |
| 17 | Backup | **concede, survive, section** | How to answer any hard question |

**The sentence you say three times (slides 2, 9, 16):** "The impossibility follows from an assumption about one word, not from the obligations."

**The motto (slide 16):** "Delete the payload. Keep the accountability. Log the deletion."

---

## Part 2. The talk, slide by slide

Each slide gives the words to say, what to point at, and the maths in one line if asked. Total speech is about 1,900 words, roughly 14 minutes at a calm pace. Speak slowly; the slides carry the detail.

### Slide 1. Cover (20 s)
**Say:**
"Good morning. My thesis is about one audit record that the law asks us to keep and to delete at the same time. In fifteen minutes I will show you why those two demands do not have to fight."

### Slide 2. Promise (45 s)
**Say:**
"Three European rules act on the same record. I will show you where they collide, the single assumption that causes the collision, and a design that removes it. My central claim is one sentence: the impossibility follows from an assumption about one word, not from the obligations. Everything I show you is in the app and the repository, so you can check me rather than trust me."

**Point at:** the five-step ribbon, left to right.

### Slide 3. Record (50 s)
**Say:**
"Here is the problem in one event. A patient from Molde falls ill in Helsinki. A Finnish doctor asks for her patient summary. The Norwegian contact point answers and writes one line in its audit log: who asked, when, why, and what they asked for. That line is the subject of my thesis. Not the health record. The record of who looked. The gold lines are the accountability part: who acted and when. The rose lines are personal: the patient link and the query, which contains her name and birth year. This is record 3. You will see it again, live."

**Point at:** gold lines, then rose lines.
**If asked what the payload is:** "The ITI-55 patient discovery query, which both gateways record. It holds the patient's demographics." (T p. 52)

### Slide 4. Strip (60 s)
**Say:**
"Now put the rules on a clock, in months. The record is created in month 11. The amber row is the retention floor: the record must stay verifiable until month 131. The violet row is the patient's erasure right: she asks in month 115, the controller has one month, so from month 116 her data must be gone. If verifiable means readable, then from month 116 to 131 the same data must be readable and gone at the same time. That red stretch is the collision. One honest note: this run uses an illustrative ten-year floor. Norway's pilot keeps logs for six years, as Helsedirektoratet confirmed to me. Under six years this request would come after the window, so what decides a collision is whether the deadline falls inside the window."

**Point at:** amber row end (131), violet start (116), red stretch.
**Maths in one line:** deadline 115 + 1 = 116 is at or before 11 + 120 = 131, so collision. (Corollary 1.1, T p. 57)

### Slide 5. Research (55 s)
**Say:**
"The second case is sharper, because nobody asks for anything. A researcher works inside a Secure Processing Environment under a data permit, and every access is logged. This log is record 100, created in month 7. The permit ends in month 10. Article 68(12) of the EHDS says data in the environment must be deleted within six months, so by month 16. But Article 73 says the access log must be kept at least a year, to month 19. Months 16 to 19 collide, and no one asked for erasure: one regulation collides with itself. This holds on the broad reading, where the logs count as data in the environment. The implementing acts are due in March 2027, and the rules apply from March 2029. That is why now."

**Point at:** 7, 10, 16, 19 on the line; the banner "broad reading".
**Maths in one line:** ceiling 10 + 6 = 16 is at or before 7 + 12 = 19, so collision. (Corollary 1.2, T p. 57)

### Slide 6. Fixes (55 s)
**Say:**
"You may already have a fix in mind. These are the four a practitioner tries first, and each is a near miss. Keep everything, and you break the deletion rules. Delete the whole line, and you break the floor. Pseudonymise, and the query is still readable. Move the log somewhere else, and you escape the six-month rule, but not the patient's right, because her right follows the data to whoever holds it. That last point rests on a legal premise, which I state openly as Proposition 4. The gold line is the wall every append-only log hits, a blockchain included: you cannot delete from it. The way out is in the law itself: retention is exempt from erasure only as far as necessary. So what does the floor actually need to keep? That question is my model."

**Point at:** the four boxes, then the gold wall, then the panel.

### Slide 7. Model (55 s)
**Say:**
"So I model it with one variable. For each record and each month, alpha says: can the payload still be read, yes or no. Each rule becomes a constraint. C1, the floor: the record must be verifiable through its window. C2, erasure: from the deadline, alpha must be zero. C3, the ceiling: six months after the permit ends, alpha must be zero, for research logs. Now look closely. C1 talks about V, verifiable. C2 and C3 talk about alpha, readable. Whether a record can obey all three depends on how V and alpha relate, and the law never says."

**Point at:** alpha, then C1 (V) against C2 and C3 (alpha).
**Formulas if asked (T p. 54):**
- C1: V(a,t) = 1 for every month from t(a) to t(a) + F
- C2: alpha(a,t) = 0 from t_r + delta
- C3: alpha(a,t) = 0 from t_pi + 6

### Slide 8. Word (50 s)
**Say:**
"So everything turns on one word. Article 73 asks for logs kept to verify and audit, and nothing defines what verifiable must mean. I take two candidate readings. Reading one: verifiable means readable. No law says this, but the reference software for the gateways behaves exactly this way: it stores every message whole and never deletes. Reading two: verifiable means accountable. Three conditions: who acted and when stays intact; a sealed commitment to the payload survives; and every loss of readability is itself logged. The difference is what an erased payload is. Under reading one, a broken record. Under reading two, the record of a lawful erasure."

**Point at:** Reading I box, then the three conditions of Reading II.
**Formulas if asked (T p. 56):**
- Semantics I: V = alpha.
- Semantics II: V = 1 if the accessor fields are intact, the commitment is present, and every drop of alpha from 1 to 0 has an invalidation entry.

### Slide 9. Result (70 s). Slow down.
**Say:**
"This is the core result. Record 3 again; watch the sweep. Under reading one, the row turns red at month 116. The erasure deadline arrives while the floor still runs, and one yes-or-no variable cannot be yes and no in the same month. That is Proposition 1. It is deliberately simple. Its consequence is not: under that reading, no schedule satisfies the three constraints for any record whose deadline falls inside its window. [pause] Under reading two, the payload ends at month 116, the record stays verifiable to 131, and the line underneath is the log entry recording the erasure. That is Proposition 2: every record, every request pattern, every floor has a solution. And the proof is a recipe: it tells you exactly what to build. So, once more: the impossibility follows from an assumption about one word, not from the obligations."

**Point at:** the red month 116, then the teal row to 131, then the entry line.
**Proposition 1 proof in three lines (T p. 57):**
1. The deadline 116 lies inside the window 11 to 131.
2. C1 needs V = 1 there, and under reading one V = alpha, so alpha = 1.
3. C2 needs alpha = 0 there. Contradiction.

**Proposition 2 in one line (T p. 60):** invalidate at the first deadline, t^I = min(request deadline, permit + 6, own period); keep the accessor fields and the commitment; log the entry. All three Semantics II conditions hold, so V = 1 through the window.

### Slide 10. Mechanism (70 s)
**Say:**
"That was the model. This is the design the proof builds. Follow the green line. The audit writer splits the record: accessor fields here, patient link here. The payload is encrypted under its own key. A salted commitment seals it: it proves which payload belonged to the record without revealing it. The accessor fields and the commitment go into a Merkle log, the same structure behind Certificate Transparency on the web. Then the violet triggers: an erasure request, a permit ending, or the controller's own period, whichever comes first. Then the red steps: the key is destroyed, the ciphertext and salt deleted. Destroying the key matters because backups cannot all be deleted at once, but without the key they are unreadable. Finally the invalidation entry goes into the log. And the gold line: the log never holds what erasure reaches, so the log never needs rewriting."

**Point at:** green path, violet triggers, red destruction, gold line.
**Analogy if they look lost:** "A locked box with the details, a wax seal on the outside, and when the time comes you burn the key and write down that you did."

### Slide 11. Audit (55 s)
**Say:**
"Now the auditor who arrives after the erasure. This is what the run prints for record 100. The accessor fields are intact. The commitment is present. The invalidation entry is there, with its month, legal ground and who authorised it. The inclusion proofs check against the root, so no entry has been altered. But catching a rewrite of the whole log needs the roots published outside the operator's control. That is specified, not built: the open edge of the design. And one thing cannot be checked at all: that the key is really gone. That rests on attestation, for example from a hardware security module. So verifiable means the record of the erasure, not the erasure itself."

**Point at:** the ticks one by one, then the warning.

### Slide 12. Evidence (65 s)
**Say:**
"Now the evidence. Record 3 and record 100 are two of two hundred: a hundred cross-border records with the ten-year floor, a hundred research logs with the one-year floor. Under reading one, ninety records violate, ninety-five violations in all, because five research logs hit both deadlines. Thirty-nine of the seventy-eight research logs with no request still collide, on the broad reading. Under reading two: 138 invalidations, zero violations. These counts come from my generator; they are not how often this happens in Norway. And a checker can be wrong, so three separate checks do not trust it: an exhaustive search of every possible schedule, a Z3 solver check, and real-shaped synthetic payloads from Synthea that change every commitment and no count. Plainly: this shows the code implements the model. It is not independent proof of the propositions."

**Point at:** the counters as they land, 90, 39, 0. If they don't animate, say the numbers.

### Slide 13. Demo (75 s)
**Before the defence:** open trfhimolde.streamlit.app ten minutes early so it wakes up. Keep a screenshot of the Claim ledger in case the network fails.

**Do and say:**
1. "Let me show you, two stops." Open **Witness a record**, pick **record 3**, slide to **month 116**.
2. "Under the first reading, the collision. Under the second, the invalidation." Point at both.
3. Open **Claim ledger**, let it recompute. "Ninety, ninety-five, thirty-nine, 138, zero: each matches the thesis."
4. If a row says the Synthea bundles are not deployed: "That row needs the bundles; the rest recompute live." Move on.
5. If the app fails: show the screenshot and Figure 5.2 (T p. 85). "Same numbers, same seed."

Back to the deck.

### Slide 14. Limits (50 s)
**Say:**
"Now the limits, stated before you ask. No deployment, synthetic data, informal proofs, key destruction attested not proved, external root publication specified not built. Each line points to its section. On the right are two questions no model can settle, because they are legal. First: does reading two hold in law? Second: does Article 68(12) reach the environment's own logs? That second one decides Corollary 1.2 and nothing else. Both can be settled by asking, and asking works: Helsedirektoratet answered me on 19 October. No retention period in the European specifications, six years decided for the pilot, and production is its own decision as controller. Datatilsynet has had my GDPR question since September."

**Point at:** left column briefly, then the two questions.

### Slide 15. Forward (55 s)
**Say:**
"Picture the rules in force. A patient asks for erasure. Within a month her payload is gone, yet she can still see who looked at her record, and an auditor can still check who deleted what, when and why. That is what could be. Three bodies can make it the default while the specifications are still being written. The Commission, in the implementing acts. The Health Data Access Bodies, Helsedataservice in Norway, by logging every invalidation as an event, which costs little. And TEHDAS2, by reading my Table 4.1 as a proposal against its own requirements. None of this has happened yet; the letters are the first step."

### Slide 16. Close (50 s)
**Say:**
"To close, four contributions, each bounded. One: a formal model in which the meaning of verifiable decides feasibility. Two: the results, the impossibility and the possibility, proved informally and checked in code, plus relocation argued on a stated premise. Three: a mechanism specification, with what remains analysed. Four: an integration analysis against Norwegian infrastructure. Go back to the opening record. The patient's payload is gone, as her right requires. Who looked, when, and the deletion itself remain on record, so the auditor can still do the job. The impossibility follows from an assumption about one word, not from the obligations. Delete the payload. Keep the accountability. Log the deletion. Thank you."

**Point at:** the four contributions, then stop and look at the panel.

### Slide 17. Backup
Don't present it. Type the slide number in present mode when a question needs it (Part 4 below).

---

## Part 3. The maths you must be able to write on a board

If asked to explain on the whiteboard, draw one timeline and write these four lines.

```
Window:  months t(a) ... t(a)+F           (record 3: 11 ... 131)
C1:      V = 1 in every month of the window
C2:      alpha = 0 from t_r + delta         (record 3: from 116)
C3:      alpha = 0 from t_pi + 6            (record 100: from 16)
```

**Proposition 1 (readable):** if V = alpha and a deadline falls inside the window, then alpha must be 1 and 0 in that month. Impossible.

**Condition:** deadline ≤ t(a) + F.
- Record 3: 116 ≤ 131.
- Record 100: 16 ≤ 19.

**Proposition 2 (accountable):** invalidate at t^I = the earliest deadline. Before it, alpha = 1. After it, alpha = 0 but V still = 1, because the accessor fields, the commitment and the invalidation entry all remain. So every rule holds, for any dates and any floor.

**Proposition 3 (where the clock starts):** a ceiling of L months starting at event e collides with a floor of F months starting at creation t exactly when e + L ≤ t + F.
- Same start (e = t): collision whenever L ≤ F, readable straight from the statutes.
- Ceiling starting at permit end: it depends on each record. Record 100: 10 + 6 = 16 ≤ 7 + 12 = 19, so collision.

**Proposition 4 (moving the logs):** moving escapes the location rule but not the patient's right, if the receiving controller inherits the erasure duty. That is a legal premise, stated, not proved.

**Why "tri-lateral":** three types of constraint: keep (floor), delete on request (right), delete on a clock (ceiling).

---

## Part 4. The 20 questions most likely tomorrow, in your voice

Rule for every answer: **concede first, then what survives, then the section.** Keep each answer under 45 seconds. If they want more, they will ask.

**1. Why this problem, why now?**
The rules are written now: implementing acts by March 2027, application from March 2029. Norway's contact point already writes these records in the pilot. Fixing the design before the rules apply is cheap; after, it is expensive. (§1.1, T p. 1; VB Q1, p. 37)

**2. Why design science?**
My question is whether a design can satisfy three rules at once, and which one. That is a question about building and evaluating an artefact. I follow Hevner 2004 and Peffers 2007. The artefacts are the model, the propositions, the mechanism and the checker. Evaluation is proof plus executable demonstration. (§3, T p. 37 onwards; VB Q4, p. 39)

**3. Why no interviews?**
I designed a practitioner panel in Appendix C but did not run it. It needs Sikt notification and four to six weeks. And the central questions are legal: interviews give opinions, but only an authority can settle them. That is why I wrote to Helsedirektoratet and Datatilsynet. (§3.7, T p. 44; VB Q5, p. 39)

**4. Isn't Proposition 1 trivial?**
Yes, deliberately. A variable cannot be one and zero at once. What matters is that it rests only on reading one, and the deployed reference software behaves exactly that way. So the triviality is the point: the impossibility comes from the reading, not the law. (§4.6, T p. 57; VB Q15, p. 44)

**5. Semantics II is your own definition. Who endorses it?**
No authority yet, and I say so on slide 14. Neither reading is in the law. My contribution is showing that this choice decides feasibility. Each of the three conditions blocks a named failure: altered accessor fields, a swapped payload, a silent deletion. (§4.5, T p. 56; VB Q10, p. 41; backup slide 22)

**6. Article 17(3)(b) already exempts audit retention. Where is the conflict?**
It exempts only what is necessary for the legal obligation. The floor needs who, when and why, not the readable query. So the payload is not exempt. And Article 68(12) has no such exemption at all. (§2.3, T p. 17; VB Q8, p. 40; VB B1.4, p. 16)

**7. Does Article 68(12) really reach the logs?**
It is contested. The broad reading says the logs are electronic health data within the environment; the narrow reading says the article is about the dataset. I do not decide it. It affects only Corollary 1.2. Propositions 1 and 2 hold either way. (§4.6, T pp. 57 to 59; VB Q9, p. 41; backup slide 21)

**8. Isn't this just crypto-shredding?**
The deletion technique is crypto-shredding, and I borrow it, from NIST SP 800-88. What is new is the model: it says when deletion is impossible, and what must survive for the record to stay verifiable. Also new: the invalidation entry as a logged event, and the fit with the EHDS clocks. (VB Q28, p. 50; VB B6.1, p. 34)

**9. Why not a blockchain?**
A blockchain is append-only, so whatever it holds it cannot delete. That is the wall on slide 6. My design keeps erasable data outside the log, and the log holds only what never needs erasing. A Merkle log gives the same tamper-evidence without a ledger. (VB Q24, p. 48; backup slide 18)

**10. Can you prove the key is destroyed?**
No. I say attested, not proved, for example through a hardware security module's audit trail. That is why I say verifiable means the record of the erasure, not the erasure itself. (§4.9, T p. 68; VB Q25, p. 49; backup slide 25)

**11. Can the operator rewrite the log?**
Changing one entry breaks its inclusion proof. Rewriting the whole log needs the roots published outside the operator, with consistency proofs. That is specified, not built: I name it as the open edge. (VB Q23, p. 48; backup slide 29)

**12. Is what remains anonymous?**
No. It is pseudonymised, so it is still personal data. Whether someone can be identified depends on who holds what extra information; the Court of Justice said so in EDPS v SRB. So the remaining record still needs a lawful basis, which the floor provides. (§4.9; VB Q11, p. 42; backup slide 27)

**13. Your numbers come from a generator.**
Agreed: they are not frequencies in Norway. They show the code reproduces the propositions record by record. Where a collision happens is decided by the analytical condition, not by the counts. (§5.8, T p. 89; VB Q29, p. 51; backup slide 23)

**14. Synthetic patients, and American ones?**
Synthea data is synthetic and US-based. It is used only to give real-shaped payloads: it changes every commitment and none of the counts. The model never reads clinical content. (§5.5; VB Q31, p. 51; backup slide 26)

**15. Six years against your ten?**
Ten is illustrative, from the literature. Norway's pilot sets six, confirmed by Helsedirektoratet on 19 October. The floor changes when a collision happens, not whether: Proposition 2 holds for any floor. At six years the cohort still has 78 violating records. (Appendix D, T p. 168; VB Q34, p. 52)

**16. Where is the logistics?**
It is information logistics. An audit record is a consignment with a custody chain: created, held under a minimum keep period, released or destroyed on triggers, and the destruction documented. That is the customs pattern: goods destroyed, declaration kept, and the destruction recorded on it. (§2.7, T p. 31; VB Q38, p. 54; backup slide 20)

**17. Where is the SNARK, if the thesis is called VERA-SNARK?**
That was the working name from NORS 2025. The final design does not need zero-knowledge proofs, because a commitment and a Merkle log are enough. I kept the name for continuity, and the title says what it is. (VB Q44, p. 56; backup slide 19)

**18. How did you use AI?**
As declared: Claude for research, drafting, coding help and verification; Parallel AI for source retrieval; Archify for diagrams; K-Dense skill instructions within Claude, as listed on the submission form. The model, the legal reading and every decision are mine, and I can explain any line of the checker. (T p. xi; VB Q43, p. 56)

**19. What would you do differently?**
Three things: run the practitioner panel; build external root publication; and get a written answer from an authority on the Article 68(12) reading before modelling it. (VB Q42, p. 56)

**20. What would refute you?**
An authority stating that the floor requires the readable payload itself. Then reading one is the law, and Proposition 1 says compliance is impossible. That would be a finding too: the rules would need amending. (VB Q46, p. 57)

**If you don't know:** "I have not checked that. What I can say is ..." and give the nearest thing you do know. Never guess a number.

---

## Part 5. The next 24 hours

| When | What | How long |
|---|---|---|
| Tonight 1 | Read Part 1 aloud twice. Cover the anchors and recall them. | 15 min |
| Tonight 2 | Say slides 1 to 9 aloud with the deck open, from Part 2. Don't memorise words; say the idea. | 40 min |
| Tonight 3 | Same for slides 10 to 16, plus the demo once on the live app. | 40 min |
| Tonight 4 | Draw Part 3 on paper from memory once. | 15 min |
| Sleep | Seven hours. A rested brain beats one more read. | |
| Morning 1 | Full run of slides 1 to 16 with a timer. Target 14 minutes. If over, cut the half-sentences in slides 6 and 12 first. | 20 min |
| Morning 2 | Read Part 4 questions 1 to 10 aloud. | 20 min |
| Before | Wake the app; open the deck in present mode; screenshot the ledger; water. | 10 min |

**In the room:**
- Pause before answering.
- Repeat the question in one line.
- Concede, then hold.
- Point to a page or slide.
- When unsure, say "that is a legal question I flag in section 7.3."
