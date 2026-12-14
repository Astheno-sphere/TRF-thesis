# Panel strategy after the mock with João: making it land for a mixed panel

Written 14 Dec 2026, after the mock. Three problems to solve:
1. The panel does not know the landscape, so the talk must carry it without boring them.
2. The thesis must be sellable: why it matters, to whom, and why now.
3. The defence must hold against philosophical questions, not only technical ones.

---

## 1. Make the landscape visible in five minutes, not fifty

The panel needs three things before the solution: the laws, the conflict, and the gap. Give them only those, in one picture, then get out of the way.

**The one picture (new slide 2, replacing the promise slide's text):**
Three rules, one record. Three boxes, one arrow each, meeting at a single audit record.
- Box 1, the audit duty: keep the access log (EHDS Art 73(1)(e): one year minimum).
- Box 2, the erasure right: delete on request (GDPR Art 17, one month to respond).
- Box 3, the deletion ceiling: delete the research log after the permit (EHDS Art 68(12): six months).

Under the arrows, one question: **can all three be true on the same record at the same month?**

Everything after that is an answer to that question. A panel member who has never read the EHDS can still follow it.

**Glossary card (hand out, one side of A4):** payload, audit record, floor, ceiling, erasure, pseudonymised, commitment, verifiable. Eight words, one line each. Read it once aloud at the start. Those eight words are the whole vocabulary.

**The literature and competitors go in a single slide, not the talk.** Use one row per school: "Blockchain keeps everything. Hardware trusts a chip. Zero-knowledge proves access. Crypto-shredding deletes a key but has no model. None models all three rules." Put the full Table 2.1 in the appendix. Say: "If you want the full landscape, it is in Chapter 2, and I will take questions on it."

---

## 2. Make it fun: three moves

**Move A: a three-question quiz at minute two.** Ask the panel to answer, by show of hands:
1. "A patient asks for her data to be deleted. The law also says keep the access log for a year. Can both be true?" (Most people say no.)
2. "Can you delete information that has already been copied?" (Nobody is sure. Good.)
3. "Is a deleted record the same as a record of a deletion?" (This is the word "verifiable".)

Each answer is a hook into the thesis. Do not reveal the answer until slide 9.

**Move B: one live record.** Open the app, record 3, month 116. Let a panel member drive the slider. Red months appear under one reading and not the other. This takes 60 seconds and beats any slide. Prepare the exact URL: `?p=witness&r=3&m=116`, and test it on the screen you will use.

**Move C: a human example, once, not twice.** "A Finnish doctor asks for a Norwegian patient's summary. The access is logged. Three years later the patient asks for deletion. The log must stay, the data must go. That line is record 3." Use it at the start and again at the close. Do not add a second story.

Cut the rest of the anecdotes. Fun for a panel is clarity plus one moment of surprise, not more content.

---

## 3. Make it sellable: a clear case in four sentences

Use these four sentences as the spine of the talk. Every slide must serve one of them.

1. **The problem is real and on a date.** From March 2029, Group One EHDS data must flow across the EU, and each record will carry two duties that currently conflict. (Source: thesis §1.4. Check the dates against the Regulation.)
2. **Nobody has shown the conflict formally.** The literature does not model three rules together (Ch. 2.9, primary gap).
3. **The conflict has one cause.** It lies in one word, "verifiable". Read it as readable and the three rules cannot all hold. Read it as accountable and they can. (Propositions 1 and 2.)
4. **There is a design, checked in code.** Delete the payload, keep the accountability, log the deletion. On 200 synthetic records, the readable reading gives 95 violations; the accountable reading gives 0. (Ch. 5.)

**Who should care (say these by name, once):**
- Helsedirektoratet and Helsedataservice: the Norwegian access and log duties.
- Operators of Secure Processing Environments: the one-year and six-month duties on research logs.
- The Commission, in the implementing acts due 26 March 2027: the design choice is still open.

**What to avoid:** "the first ever", "solves", "proves the law". Say "shows", "removes the conflict in the model", "checked in code".

**The evidence you can cite now:** the public repositories (github.com/Astheno-sphere/TRF), the release 1.3.4 with its DOI, the 56 passing tests, and the Zenodo record. **I could not read your Zenodo views and downloads from here.** Before you use them in the talk, open the record, expand "Show more details", and send me the exact numbers and the date you read them. I will not write a number into the pitch that you have not checked.

---

## 4. Philosophical questions Björn may ask, and honest answers

Björn is likely to press on what the thesis means, not only whether it works. Prepare these four.

**P1. "What does 'verifiable' really mean? You choose the meaning that suits you."**
Concede the point. Yes, the reading is chosen, and the thesis says so. The argument is that the law does not define it, and each reading has a cost. Reading I makes the conflict unavoidable. Reading II keeps accountability. The choice is a design decision with consequences, not a trick. (Ch. 4.7, Ch. 6.9.)

**P2. "Can information ever really be deleted once it has been copied?"**
Honest answer: not in general. What the mechanism does is make the payload unrecoverable from the system, by destroying the key. Copies that exist outside the system are not covered. That is why the residue is called pseudonymised and not anonymous. (Ch. 4.8, Ch. 4.9.)

**P3. "Is the model a description of law, or a description of your design? Which one does the proof show?"**
The proof shows what follows from the stated legal reading and the stated model. It does not show that the law requires that reading. That gap is exactly why the broad reading of Article 68(12) is flagged as needing the authority. (Ch. 6.)

**P4. "If accountability survives without the payload, what exactly is being held to account?"**
The record of who acted, when, and under which legal ground. The patient's personal content is not needed to hold someone to account for an access. That is a claim about purpose: audit asks who and when, not what. Say this as a design principle, then give the limit: an auditor may want part of the content, which Corollary 2.3 handles.

**Rule for all philosophical questions:** answer in three beats. What the thesis claims. What it does not claim. Where the limit is and who can settle it. Never defend a claim the thesis does not make.

---

## 5. Gaps to close before the defence

These are the points a sceptical panel is most likely to find, and each needs a clear answer:
- The broad reading of Article 68(12): unconfirmed by any authority. Datatilsynet has the GDPR question since 23 September; the EHDS question to Helsedirektoratet is not yet asked. Ask now, and say the date.
- Proposition 3's ceiling-clock anchor: an interpretation. Check Ch. 4.6 before quoting the inequality.
- The Synthea figures and the exact test count: confirm before quoting.
- Interviews were designed but not run. Say why, in one sentence, and say it is future work.

---

## 6. Plan for the next mock

1. Run the talk at 14 minutes with the new slide 2 and the glossary card. Time the landscape part. It should take under five minutes.
2. Run the three-question quiz. Note where the panel hesitates.
3. Run the live record (`?p=witness&r=3&m=116`) on the actual screen.
4. Ask João, or a friend in the role of Björn, the four philosophical questions cold. Answer in three beats.
5. Give the four sentences of the case to a person who has not seen the thesis, and ask them to repeat them back. If they cannot, the case is not sellable yet.

**Division of work.** I can draft the new slide 2 text, the glossary card, the quiz questions, and the philosophical answers in the deck's register. You decide what the panel sees, and you present it.
