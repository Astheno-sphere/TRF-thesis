# Deck walkthrough, slides 1 to 17: simple words, exact maths, every reference

Use this with three things open: the thesis PDF, VIVA_BOOK.pdf and the deck.

**How to read the references**

| Tag | Means | How to find it |
|---|---|---|
| **T p. 54** | Thesis, printed page 54 | In the PDF viewer, printed page + 14 = PDF page (T p. 54 is PDF page 68) |
| **VB p. 21** | VIVA_BOOK.pdf, PDF page 21 | Type the number into the page box |
| **VB Q15** | Viva book question 15 (Part C) | Pages listed in section 9 below |
| **App ?p=witness&r=3&m=116** | Live app | Add to https://trfhimolde.streamlit.app/ (backup: trf-thesis-himolde.streamlit.app) |
| **Slide 7** | Deck position | Present mode, type the number |

Part 3 below holds all the maths in one place. The slide notes (Part 6) point back to it, so read Parts 1 to 5 once, then use Part 6 slide by slide.

---

## 1. The whole thesis in six sentences

1. A health system writes an **audit record** every time someone looks at a patient's data: who looked, when, why, and what they asked for.
2. Three European rules act on that one record. One says **keep it** for a minimum period. Two say **delete** part of it by a deadline.
3. If "keep it verifiable" means "keep it readable", then whenever a deletion deadline falls inside the keep period, the record must be readable and unreadable in the same month. That is impossible (**Proposition 1**).
4. The law never defines what "verifiable" means. If it means "accountable", every record can comply with all three rules, always (**Proposition 2**).
5. The design that achieves this is **crypto-erasure by invalidation**: destroy the key to the payload, keep who-acted-when, keep a commitment, and log the deletion itself.
6. So the impossibility comes from an assumption about one word, not from the law. *Delete the payload. Keep the accountability. Log the deletion.*

Thesis: Abstract T p. i; Contributions T p. ix; Conclusion §7.6 T p. 108. Viva book: 60-second and 20-second versions in Part C (VB p. 37 onwards, "30-second answers" section).

---

## 2. Why this problem, why now, why Norway

**Why this problem.** Audit logs exist to protect patients: they show who looked at their data. Deletion rules also protect patients. When the two protections collide on the same record, an operator has to break one rule or the other. Nobody had stated exactly when this happens, or what design avoids it.

**Why now.** The dates are fixed in law:

| Date | What happens | Source |
|---|---|---|
| 26 March 2025 | EHDS Regulation (EU) 2025/327 enters into force | Art 105 EHDS |
| 26 March 2027 | Implementing acts on secure processing environments due (Art 73(5)) | Art 73(5), Art 105 |
| 26 March 2029 | Secondary-use chapter (Arts 68, 73) applies; first patient-summary categories under Art 9 | Art 105 |
| March 2031 | Remaining Art 9 categories | Art 105 |

The technical rules are being written **now** (implementing acts, TEHDAS2 specifications). A design fixed before 2029 is cheap to change; one fixed after is expensive. That is the "why now" (§1.1 T p. 1; §1.4 T p. 7; VB Q1, VB p. 37).

**Why Norway.** Norway's national contact point already runs in a MyHealth@EU pilot, so cross-border audit records are being written today. Helsedirektoratet confirmed to you on 19 October 2026 that the pilot keeps logs for **six years**, and that the production period is its own decision as controller (Appendix D, T p. 168). Norway is in the EEA, not the EU: the EHDS Regulation is under scrutiny for incorporation into the EEA Agreement, so it does not yet bind Norway directly (§1.1 T p. 2; VB Q13, VB p. 43).

**Why design science research (DSR).** The question is "can a design satisfy all three rules, and which one?" That is a question about building and evaluating an artefact, which is exactly what DSR (Hevner et al. 2004; Peffers et al. 2007) is for. The artefacts are the model, the propositions, the mechanism and the checker code. Evaluation is by proof plus executable demonstration. Interviews give opinions, not a mechanism, and the central questions are legal, so only an authority can settle them. A practitioner panel was designed (Appendix C) but not run: it needs Sikt notification and four to six weeks (§3, T p. 37 onwards; §3.7 T p. 44; Part B5, VB pp. 33 to 34; VB Q4 and Q5, VB p. 39).

---

## 3. All the maths in one place

### 3.1 The record and its parts

One audit record is called **a**. It has these parts (§4.3 T p. 51):

| Part | Symbol | Plain meaning | Record 3 (cross-border) | Record 100 (research log) |
|---|---|---|---|---|
| Accessor fields | $m_{acc}(a)$ | Who acted, when, on what basis, outcome | clinician HP-003, via Finland (FI) | researcher R-008, permit DP-015 |
| Subject fields | $m_{subj}(a)$ | The link to the patient (a pseudonym) | PSN-0003 | PSN-0000 |
| Payload | $p(a)$ | What was asked for | the ITI-55 patient-discovery query (name, birth year) | the cohort-extract query |
| Commitment | $c(a)$ | A sealed fingerprint of the payload | 358f2a6a... | 678ade47... |
| Key | $k(a)$ | The key that decrypts the payload | KEY-000003 | KEY-000100 |

**Analogy.** The accessor fields are the envelope's address label: who sent it, when. The payload is the letter inside. The commitment is a wax seal that proves which letter was inside without showing it. The key opens the locked letter.

Thesis: §4.3 T pp. 51 to 53; Nomenclature T p. xii. Viva book: symbol table B2.1, VB pp. 16 to 18.

### 3.2 The clock and the variables

Time runs in whole **months** $t = 0, 1, 2, \ldots$

| Symbol | Plain meaning | Record 3 | Record 100 |
|---|---|---|---|
| $t(a)$ | Month the record is created | 11 | 7 |
| $F(a)$ | Floor: how many months it must be kept | 120 (illustrative ten years; Norway's pilot is 72) | 12 (Art 73(1)(e) EHDS) |
| $t_r(a)$ | Month an erasure request arrives ($\infty$ = never) | 115 | $\infty$ |
| $\delta$ | Months allowed to act on the request | 1 | 1 |
| $t_\pi(a)$ | Month the research permit expires ($\infty$ = no permit) | $\infty$ | 10 |
| $\sigma(a)$ | Pathway: primary (patient care) or secondary (research) | primary | secondary |
| $\rho(a)$ | 1 if the deletion ceiling reaches this log (broad reading of Art 68(12)) | not applicable | 1 |
| $\alpha(a,t)$ | **1 if the payload can be read in month t, else 0** | | |
| $\beta(a,t)$ | 1 if the patient link can be read in month t (research logs, broad reading) | | |
| $V(a,t)$ | **1 if the record counts as "verifiable" in month t** | | |

The two variables to remember are $\alpha$ (readable?) and $V$ (verifiable?). The whole thesis is about how they relate.

Thesis: §4.3 T pp. 51 to 53. Viva book: B2.1 VB p. 16.

### 3.3 The three rules as three constraints

**C1, the floor (keep).** From Art 73(1)(e) EHDS (research logs, at least one year) and national law for cross-border logs:

$$V(a,t) = 1 \quad \text{for every month } t \text{ from } t(a) \text{ to } t(a)+F(a)$$

In words: the record must be verifiable in every month of its keep window. The window includes both ends, so it covers $F+1$ months. "At least one year" is a minimum, so the conservative reading keeps the record through the final month too (§4.4 T p. 54; VB pp. 18 to 19).

- Record 3: months 11 to 131.
- Record 100: months 7 to 19.

**C2, the erasure right (delete on request).** From Art 17 GDPR, with the one-month response period of Art 12(3):

$$\alpha(a,t) = 0 \quad \text{for every month } t \ge t_r(a) + \delta$$

In words: from the erasure deadline on, the payload must not be readable. If no request comes ($t_r = \infty$), C2 asks nothing.

- Record 3: request in month 115, deadline month 116.

**C3, the ceiling (delete after the permit).** From Art 68(12) EHDS: health data in the secure processing environment must be deleted within six months of permit expiry:

$$\alpha(a,t) = 0 \quad \text{for every month } t \ge t_\pi(a) + 6$$

and, on the broad reading, the same for the patient link: $\beta(a,t) = 0$ from $t_\pi(a)+6$.

- Record 100: permit expires in month 10, ceiling deadline month 16.

**Why "tri-lateral".** There are three *types* of constraint: a floor (keep), a right (delete on request) and a ceiling (delete on an external clock). Two different floors, cross-border and research, are two instances of the same type (§4.4 T p. 54; VB p. 19, B2.5).

**The key observation (slide 7).** C1 is written on **V**. C2 and C3 are written on **$\alpha$**. Whether they can conflict depends entirely on how V relates to $\alpha$, and the law does not say.

### 3.4 The two meanings of "verifiable"

**Semantics I, verifiable means readable.**

$$V^{I}(a,t) = \alpha(a,t)$$

A record whose payload cannot be read counts as broken. No statute says this. It is how the deployed reference software (OpenNCP) behaves: it stores every audit message whole, refuses changes and has no deletion logic. So it is the de facto reading, not a straw man (§4.5 T p. 56; VB p. 20).

**Semantics II, verifiable means accountable.** $V^{II}(a,t) = 1$ exactly when all three hold:

1. the accessor fields are intact and unaltered (and the patient link too, unless its removal is logged under 3);
2. the commitment $c(a)$ is present, so the record is still bound to one specific payload;
3. every time readability dropped from 1 to 0, an **invalidation entry** $\iota(a)$ records it: when, on what legal ground, and who authorised it.

Why each condition is there (VB p. 20):

- Without 1, a record with altered "who and when" would count.
- Without 2, one record's content could be swapped for another's.
- Without 3, a silent deletion would count as fine. That is the trivial reading the thesis rejects.

**Analogy (customs, §2.7 T p. 31).** Customs can order goods destroyed, but the declaration must be kept for three years. These don't collide: destruction reaches the goods, record-keeping reaches the paperwork, and the paperwork records the destruction. Semantics II treats the audit record the same way.

### 3.5 Proposition 1: the impossibility (Semantics I)

**Statement (§4.6 T p. 57).** Under Semantics I, C1, C2 and C3 cannot all be met for a record a when

$$t_r(a) + \delta \le t(a) + F(a) \quad \text{or} \quad t_\pi(a) + 6 \le t(a) + F(a)$$

The second condition is tested only for research logs that the ceiling reaches ($\sigma$ = secondary and $\rho = 1$).

**In words.** If a deletion deadline falls on or before the last month of the keep window, the record cannot comply.

**Proof in four steps** (VB p. 21):

1. Let $t^* = t_r + \delta$, the erasure deadline.
2. A request concerns a record that already exists, so $t_r \ge t(a)$ and $t^* \ge t(a)$. By hypothesis $t^* \le t(a)+F(a)$. So $t^*$ is inside the keep window.
3. C1 needs $V = 1$ at $t^*$. Under Semantics I, $V = \alpha$, so $\alpha(a, t^*) = 1$.
4. C2 needs $\alpha(a, t^*) = 0$. One variable cannot be 1 and 0 in the same month. Contradiction.

The ceiling case is identical, with $t^* = t_\pi + 6$ and C3 in place of C2.

**Worked numbers.**

- Record 3: $t_r + \delta = 116 \le 11 + 120 = 131$. Infeasible, collision months 116 to 131 (16 months).
- Record 100: $t_\pi + 6 = 16 \le 7 + 12 = 19$. Infeasible, collision months 16 to 19 (4 months).

**What it does not claim.** It is about the model, not about lawfulness. It is deliberately elementary; the point is that it rests on Semantics I alone.

Slides 4, 5 and 9. App ?p=propositions. VB pp. 21 to 22; VB Q15 (VB p. 44).

### 3.6 Corollary 1.1 (cross-border) and why the floor value matters

**Statement (T p. 57).** For cross-border records, a request arriving in any month $t_r \le t(a) + F(a) - \delta$ causes infeasibility. That covers every month of the window except the last $\delta$.

**Worked numbers for record 3:**

- Floor 120 (illustrative): window to 131; the request at 115 collides.
- Floor 72 (Norwegian pilot): window to $11 + 72 = 83$. The request at 115 comes after the window, so **record 3 does not collide**. A request in any month from 11 to 82 would.

This is why slide 4 says the floor value changes *when*, not *whether*. Across the 200-record cohort, a 72-month floor still gives 78 records with 83 violations, against 90 with 95 at the illustrative 120 months (VB p. 22, B3.2).

### 3.7 Corollary 1.2: a collision with no request (research logs)

**Statement (T p. 57).** For research-environment logs ($F = 12$), if the permit expires early enough that $t_\pi + 6 \le t(a) + 12$, C1 and C3 contradict at month $t_\pi + 6$. *No erasure request is needed.*

**Why it matters.** Two articles of one regulation, 73(1)(e) and 68(12), collide inside one environment with nobody asking for anything. It holds only on the **broad reading**, where the environment's own logs count as "electronic health data within" it.

**Numbers.** Record 100 (months 16 to 19). In the cohort, 39 of the 78 research logs with no erasure request still collide.

Slide 5. App ?p=witness&r=100&m=16. VB p. 23; VB Q16 (VB p. 44).

### 3.8 Proposition 3: the anchor condition

**Statement (§4.6 T p. 60).** Let a floor of F months run from creation month $t(a)$, and a ceiling of L months run from an event at month $e(a) \ge t(a)$. Under Semantics I they can both be met **if and only if**

$$e(a) + L > t(a) + F$$

Equivalently, they collide when $e(a) - t(a) \le F - L$.

**In words.** The collision depends on **where the ceiling's clock starts**:

- If both clocks start at the same event ($e = t$), they collide for every record whenever $L \le F$. You can read that straight off the statute text.
- If the ceiling starts at a later event (permit expiry), it depends on each record: how close the access was to the end of the permit.

**Record 100:** $e = 10$, $t = 7$, $L = 6$, $F = 12$. Is $10 + 6 = 16 > 7 + 12 = 19$? No, so it collides. Equivalently $e - t = 3 \le F - L = 6$.

A log created at month 1 under a permit ending at month 10: $16 > 13$, so no collision.

Backup slide 30. VB p. 24; VB Q18 (VB p. 45).

### 3.9 Proposition 2: the possibility (Semantics II)

**Statement (§4.7 T p. 60).** Under Semantics II, C1, C2 and C3 can be met together for **every** record, every pattern of erasure requests and permit expiries, and **every** floor value F.

**The construction (the proof is the build sheet).** Define the invalidation month as the first deadline:

$$t^{I}(a) = \min\big(t_r(a)+\delta,\; t_\pi(a)+6,\; t(a)+P(a)\big)$$

where P is an optional payload retention period the controller sets itself. Then:

1. **Before $t^I$:** $\alpha = 1$. Keep everything. V = 1.
2. **At $t^I$:** destroy the key $k(a)$, delete the ciphertext and the commitment's salt, and write the invalidation entry $\iota(a)$ (month, legal ground, authorising actor).
3. **After $t^I$:** $\alpha = 0$, so C2 and C3 are satisfied. The accessor fields are intact, the commitment is present, and the drop from 1 to 0 is logged. All three conditions of Semantics II hold, so V = 1, and C1 is satisfied through the end of the window.

**Worked numbers.**

- Record 3: $t^I = \min(116, \infty, \infty) = 116$. Ground: GDPR Art 17(1).
- Record 100: $t^I = \min(\infty, 16, \infty) = 16$. Ground: EHDS Art 68(12).

**Corollaries (T p. 61).**

- **2.1:** no coordination between the erasure process and the retention process is needed; the invalidation month is set by events as they happen.
- **2.2:** because F is arbitrary in the proof, the result holds at once for ten years, six years and one year.
- **2.3** (T p. 62): if auditing turns out to need part of the payload, split it into a needed part $p_n$, kept with the accessor fields, and the rest $p_r$, invalidated. This works unless $p_n$ is itself health data under the ceiling.

Slide 9. App ?p=propositions. VB pp. 25 to 27; VB Q17 (VB p. 45).

### 3.10 Proposition 4: why "just export the logs" fails

**Statement (§4.10 T p. 72), from a stated legal premise.** The premise is that a controller who receives a relocated record also receives the Art 17 erasure duty. On that premise, moving logs out of the environment escapes the ceiling, which is tied to a *location*, but not the erasure right, which is tied to the *person* and follows the data.

**Status.** It is argued from a premise, not proved from the model. Say so first.

Slides 6 and 30. VB p. 27; VB Q19 (VB p. 46).

### 3.11 What the code checks, and what it does not

- **Exhaustive search:** every possible pattern of $\alpha$ over 14 months ($2^{14} = 16{,}384$ patterns) per test case. It confirms the small conflict cases have no solution and a control case has one.
- **Z3:** a solver confirms the same result symbolically, within a bounded horizon.
- **Synthea:** real-shaped synthetic FHIR payloads. Every commitment changes, and no count changes.
- **The limit:** these show the **code implements the model**. They are not independent evidence for the law, and the counts come from a generator, not from Norway's real frequencies.

Slide 12. App ?p=ledger. §5.5 T pp. 85 to 86; VB p. 28 (B3.9); VB Q29 and Q30 (VB p. 51).

---

## 4. The mechanism in plain words

Follow one record through its life (§4.8 T pp. 63 to 67; Figure 4.1 T p. 64; VB pp. 29 to 32):

| Stage | What happens | Why |
|---|---|---|
| Write | The record is split into accessor fields, patient link and payload | So each part can have its own lifetime |
| Encrypt | The payload is encrypted under its own key $k(a)$ (envelope encryption) | Destroying one small key makes every copy unreadable, backups included |
| Commit | A salted commitment $c(a) = \mathrm{Commit}(p(a), r(a))$ seals the payload | "Hiding": reveals nothing; "binding": cannot be swapped. A bare hash of a name would leak, because names can be guessed and tested |
| Log | Accessor fields and commitment go into a Merkle log (the Certificate Transparency construction) | Any change to an entry breaks its inclusion proof against the root: tamper-evident |
| Trigger | Erasure request, permit end or controller period, **whichever comes first**, fixes $t^I$ | This is the min() in Proposition 2 |
| Invalidate | Destroy the key, delete ciphertext and salt, append an invalidation entry | Readable becomes unreadable, and the loss itself is on record |
| Afterwards | The auditor sees who acted, when, the commitment, and the logged deletion | That is V = 1 under Semantics II |

**The gold line on slide 10.** The log never holds what erasure reaches (the payload sits outside it, encrypted), so the append-only log never needs rewriting. That answers "you cannot delete from a blockchain or Merkle log".

**The honest boundary** (VB p. 32):

- You cannot prove a key is destroyed. You can only have it **attested**, for example by an HSM's own audit log.
- Catching a rewrite of the *whole* log needs the roots published outside the operator's control. That is specified, not built.
- What survives is **pseudonymised**, not anonymous. Whether it identifies someone depends on who holds what (EDPS v SRB).

---

## 5. Words to use, words to avoid

| Say | Never say |
|---|---|
| proposition | theorem |
| attested key destruction | proven deletion |
| tamper-evident | tamper-proof |
| pseudonymised | anonymous |
| in the model / in the generated run | in practice / in Norway |
| broad reading of Art 68(12) | Art 68(12) requires |
| proved informally and checked in code | formally verified |

Source: your Viva Preparation Notes, carried into VB Part C, "Words to use".

---

## 6. Slide-by-slide walkthrough, slides 1 to 17

Each slide below gives what is on screen, what it means, the maths behind it, why it is there, a one-line version to say, references, and the question it invites. The full script is in VB pp. 3 to 9.

### Slide 1. Cover (0:00 to 0:20)
**On screen.** Title, motto, app link, Zenodo DOI.
**Meaning.** One audit record that the law asks you to keep and to delete at the same time.
**Say.** "My thesis is about one audit record the law asks us to keep and to delete at the same time. In fifteen minutes you'll see why those demands need not fight."
**Refs.** Abstract T pp. i to ii; Contributions T pp. ix to x; VB p. 3; App ?p=start.

### Slide 2. Promise (0:20 to 1:05)
**On screen.** A five-step ribbon and three outcomes.
**Meaning.** You promise three things: why the rules collide, the single assumption that causes it, and a way for them to check it themselves.
**The sentence you repeat three times.** "The impossibility follows from an assumption about one word, not from the obligations."
**Why it's here.** It frames the talk and gives the examiners the thesis claim before any detail.
**Refs.** Abstract T p. i; §7.6 T p. 108; VB p. 3; App ?p=start.

### Slide 3. Record (1:05 to 1:55)
**On screen.** A patient from Molde, a clinician (HP-003) in Helsinki, two national contact points, and record 3: gold lines are accessor fields, rose lines are personal content.
**Meaning.** The subject of the thesis is the **audit record**, not the health record.
**Maths link.** The gold lines are $m_{acc}$, the rose lines are $m_{subj}$ and $p$ (section 3.1).
**Why it's here.** It makes the abstract problem concrete with one real-shaped event, and it is record 3 of the run, so the app can show it later.
**Refs.** §1.1 T p. 1; §2.2 T p. 15; Figure 1.1 T p. 5; VB p. 3 and B1.1 VB p. 14; App ?p=witness&r=3&m=11.
**Likely question.** "Why keep the patient link after erasure?" VB Q12 (VB p. 42).

### Slide 4. Strip (1:55 to 2:55)
**On screen.** Record 3's timeline: amber floor to month 131, violet erasure deadline at 116, red collision months 116 to 131.
**Maths.** C1 needs V = 1 for months 11 to 131. C2 needs $\alpha = 0$ from 116. Under Semantics I ($V = \alpha$), months 116 to 131 need $\alpha = 1$ and $\alpha = 0$ at once: Proposition 1, first condition (section 3.5).
**Honest note to say.** The run uses an illustrative ten-year floor. Norway's pilot uses six, under which this request falls after the window (Corollary 1.1, section 3.6).
**Why it's here.** It shows the collision visually before any formula.
**Refs.** §4.4 T p. 54; §5.3 T p. 83; Corollary 1.1 T p. 57; VB p. 4 and B1.1 VB p. 14; App ?p=witness&r=3&m=116.
**Likely question.** "Six years against your ten?" VB Q34 (VB p. 52).

### Slide 5. Research (2:55 to 3:50)
**On screen.** Record 100's timeline: created month 7, permit ends 10, ceiling 16, floor to 19. Banner: "broad reading of Art 68(12)".
**Maths.** C1 needs V = 1 for months 7 to 19. C3 needs $\alpha = 0$ from $10 + 6 = 16$. Collision months 16 to 19, with **no erasure request**: Corollary 1.2 (section 3.7).
**Why now (say it here).** The implementing acts are due March 2027 and the rules apply from March 2029.
**Why it's here.** It is the sharper case: one regulation collides with itself.
**Refs.** §4.6 T pp. 57 to 59; §5.4 T p. 84; Figure 5.2 T p. 85; §6.8 T p. 98; VB p. 4 and B1.2 VB p. 14; App ?p=witness&r=100&m=16.
**Likely question.** "Does Art 68(12) really reach the logs?" VB Q9 (VB p. 41); backup slide 21.

### Slide 6. Fixes (3:50 to 4:45)
**On screen.** Four near-miss fixes, the necessity point, and the "append-only wall".
**Meaning.** Each obvious fix meets one rule by breaking another:
- Keep everything: breaks the deletion rules.
- Delete the whole entry: breaks the floor.
- Pseudonymise only: the payload is still readable.
- Move or export the logs: escapes the ceiling but not the erasure right (Proposition 4, section 3.10).

**The way out.** GDPR Art 17(3)(b) exempts retention only *as far as necessary*. So the question becomes: what does the floor actually protect? That question is the model.
**The gold line.** Any append-only log, a blockchain included, cannot delete what it holds.
**Refs.** §1.2 T p. 3; §2.3 T p. 17; §2.4 T p. 21; §4.2 T p. 49; §4.10 T pp. 70 to 72; VB p. 4; VB B1.4 p. 16 (why 17(3)(b) doesn't dissolve it); App ?p=built.
**Likely questions.** "Article 17(3)(b) already exempts audit retention" VB Q8 (VB p. 40). "Why not a blockchain?" VB Q24 (VB p. 48), backup slide 18.

### Slide 7. Model (4:45 to 5:40)
**On screen.** $\alpha(a,t)$; C1 on V, C2 and C3 on $\alpha$. Floor: "ten years illustrative (the Norwegian pilot sets six), 12 months for research logs".
**Maths.** Section 3.3: the three constraints.
**The key sentence.** "C1 is written on V, verifiable. C2 and C3 are written on alpha, readable. Everything depends on how the two relate, and the law does not say."
**Why it's here.** It turns three legal texts into three inequalities on one variable, and exposes the gap between V and $\alpha$.
**Refs.** §4.3 T p. 51; §4.4 T p. 54; VB p. 5; VB B2.1 to B2.5 pp. 16 to 19; App ?p=start.
**Likely question.** "Walk me through the variables" VB Q14 (VB p. 43).

### Slide 8. Word (5:40 to 6:30)
**On screen.** Reading I: V = $\alpha$. Reading II: accessor fields intact, commitment, losses logged.
**Maths.** Section 3.4.
**Precision.** Art 73(1)(e) asks for identifiable logs kept "to verify and audit". "Verifiable" is your term for what that demands, and the law does not define it.
**Meaning of the difference.** Under Reading I an erased payload is a broken record. Under Reading II it is the record of a lawful erasure.
**Refs.** §4.5 T pp. 55 to 56; §4.2 T p. 49; VB p. 5; VB B2.7 p. 20; App ?p=start.
**Likely questions.** "Semantics II is your own definition; who endorses it?" VB Q10 (VB p. 41); backup slide 22. "Semantics I is a straw man" VB Q15 (VB p. 44).

### Slide 9. Result (6:30 to 7:40). Slow down here.
**On screen.** Record 3 sweep, Propositions 1 and 2, and the invalidation entry at month 116.
**Maths.** Proposition 1 (section 3.5): under Reading I, the deadline inside the window makes it infeasible. Proposition 2 (section 3.9): under Reading II, $t^I = 116$; the payload row ends, the record row stays teal to 131, and the invalidation entry is the line under the axis.
**Exact wording.** Under Reading I, *no schedule satisfies the three constraints* for any record whose deadline falls inside its window. That is a model claim. Never say "no schedule is lawful".
**Why it's here.** This is the core result: the same record, two readings, opposite outcomes.
**Refs.** §4.6 T p. 57; §4.7 T pp. 60 to 61; §5.3 T p. 83; §5.7 T p. 87; VB p. 5; VB B3.1 and B3.5, pp. 21 and 25; App ?p=propositions.
**Likely questions.** "Didn't you define Semantics II to fit the answer?" VB Q17 (VB p. 45). "Proposition 1 was restated late" VB Q20 (VB p. 46).

### Slide 10. Mechanism (7:40 to 8:50)
**On screen.** The data path (green), three triggers (violet), destruction (crimson), registry and log (gold).
**Maths.** $t^I = \min(t_r + \delta,\ t_\pi + 6,\ t + P)$, "whichever comes first" (section 3.9).
**Meaning.** Section 4 table, stage by stage.
**Why the key matters.** Copies such as backups cannot be deleted at once. Destroying the key makes them all unreadable together.
**The gold line.** The log never holds what erasure reaches, so it never needs rewriting.
**Refs.** §4.8 T pp. 63 to 67; Figure 4.1 T p. 64; §4.9 T p. 68; VB p. 6; VB B4.1 to B4.6 pp. 29 to 31; App ?p=built.
**Likely questions.** "Is your commitment hiding?" VB Q22 (VB p. 47). "Isn't this just crypto-shredding?" VB Q28 (VB p. 50).

### Slide 11. Audit (8:50 to 9:45)
**On screen.** The printout for record 100 after invalidation: four ticks, one warning.
**Meaning.** What an auditor arriving later can check:
1. The accessor fields are intact.
2. The commitment is present.
3. The invalidation entry is present and covered by the log.
4. The inclusion proofs check against the root. This catches an altered entry, but catching a rewrite of the whole log needs externally published roots and consistency proofs. That is specified, not built: the open edge.
5. **Cannot be checked:** that the key is really gone. That rests on attestation.

**The sentence.** "Verifiable means the record of the erasure, not the erasure itself."
**Refs.** §1.4 T p. 7; §4.8; §4.9 T pp. 68 to 70; §5.7 T pp. 87 to 88; Table 4.1 T p. 74; VB p. 6; VB B4.3, B4.7 pp. 29 and 32; App ?p=witness&r=100&m=16.
**Likely questions.** "Can the operator rewrite the log?" VB Q23 (VB p. 48), backup slide 29. "Prove the key is destroyed" VB Q25 (VB p. 49), backup slide 25.

### Slide 12. Evidence (9:45 to 10:50)
**On screen.** 200 dots; counters animate to 90/200, 39/78 and 0/200. If the animation fails, say the numbers.
**The numbers, exactly:**

| What | Value |
|---|---|
| Records | 200: 100 cross-border (floor 120), 100 research logs (floor 12) |
| Records violating under Semantics I | **90** |
| Violations | **95** (five research logs hit both deadlines) |
| Research logs with no request that still collide | **39 of 78** (broad reading) |
| Invalidations under Semantics II | **138** |
| Violations under Semantics II | **0** |
| Seed | 20260915 |

**The limit, say it yourself.** The counts follow the generator; they are not frequencies in Norway. The three independent checks (exhaustive search, Z3, Synthea) show the code implements the model, not that the propositions are true of the law.
**Refs.** §5.3 T p. 83; §5.4 T p. 84; §5.5 T pp. 85 to 86; §5.7 T p. 87; §5.8 T p. 89; VB p. 7; VB B3.9 p. 28; App ?p=ledger.
**Likely questions.** "Synthetic data; your patients are American" VB Q31 (VB p. 51), backup slide 26. "Sensitive to your parameters?" VB Q32 (VB p. 52), backup slide 23.

### Slide 13. Demo (10:50 to 12:05)
**On screen.** "Live: record 3 and every figure, recomputed in front of you".
**Do this:**
1. **Ten minutes before:** open the app so it wakes up (it sleeps when idle). Keep a screenshot of the Claim ledger as a fallback.
2. **Stop 1, Witness a record:** choose record 3 and slide to month 116. Say: "Under the first reading, the collision; under the second, the invalidation."
3. **Stop 2, Claim ledger:** let it recompute and point at 90, 95, 39, 138 and 0, each matching the thesis.
4. If the Synthea row says the bundles aren't deployed, say that row needs the bundles and move on.
5. If the network fails, show the screenshot and Figure 5.2 (T p. 85).

**Refs.** §5.2 T p. 79; Figure 5.2 T p. 85; Table 5.7 T p. 90; Appendix A.1 T p. 116; VB p. 7; App ?p=witness&r=3&m=116, then ?p=ledger.

### Slide 14. Limits (12:05 to 12:55)
**On screen.** A "NOT CLAIMED" list, two authority questions, and the status of your letters.
**Meaning.** You state the limits before they are asked:
- No deployment.
- Synthetic data.
- Informal proofs.
- Key destruction is attested, not proved.
- External root publication is not built.
- The legal readings are contested.

**The two legal questions no model can settle:**
1. Does Reading II hold in law? This decides Proposition 2's legal force.
2. Does Art 68(12) reach the environment's own logs? This decides Corollary 1.2 and the conditional branch of Corollary 2.3, **and nothing else**.

**Letters.**
- Helsedirektoratet answered on 19 October 2026: no period in the eHDSI specifications, six years in the pilot, production its own decision (Appendix D).
- Datatilsynet was asked on 23 September 2026, with no reply yet.
- The Art 68(12) and 73 question is still to be put to anyone.

**Refs.** §3.7 T p. 44; §6.2 T p. 92; §6.3 T p. 94; §7.3, §7.4 T p. 106; Appendix D T pp. 168 to 169; VB p. 8; App ?p=start.
**Likely questions.** "Which authorities have you asked?" VB Q36 (VB p. 53). "What would refute you?" VB Q46 (VB p. 57).

### Slide 15. Forward (12:55 to 13:50)
**On screen.** "What could be"; three bodies; the letters.
**Meaning.** The picture to paint: a patient asks for erasure, her payload is gone within a month, she can still see who looked, and an auditor can still check who deleted what, when and why.

Three bodies could make this the default (§6.8 T p. 98):
- **The Commission:** write the reconciliation into the implementing acts.
- **Health Data Access Bodies** (Helsedataservice): log every invalidation as an event, which alone costs little.
- **TEHDAS2:** read Table 4.1 (T p. 74) as a proposal against its own requirements.

**Since submission (only if asked).** Helsedirektoratet's public privacy notice (revised 30 June 2026) says the MyHealth@EU search-and-view log keeps the health professional's name, HPR number, role, institution, place and time for **six years**. That is exactly the accessor evidence your mechanism keeps (VB Q37, VB p. 53; backup slide 31).
**Refs.** §6.8 T p. 98; §4.8; §7.4 T p. 106; Table 4.1 T p. 74; Appendix D T p. 168; VB p. 8; App ?p=norway.
**Likely question.** "Where does this attach to Norway's systems?" VB Q35 (VB p. 53).

### Slide 16. Close (13:50 to 14:40)
**On screen.** Four contributions, the sentence and the motto. Point at the links; don't click.

**Four contributions, each bounded** (§7.2 T p. 104):
1. **A formal model** in which the meaning of "verifiable" decides feasibility.
2. **Feasibility results:** the impossibility and the possibility, proved informally and checked in code; relocation argued from a stated premise.
3. **A mechanism specification**, with its residue analysed.
4. **An integration analysis** against Norwegian infrastructure.

**End on.** "Delete the payload. Keep the accountability. Log the deletion."
**Refs.** §7.2 T p. 104; §7.6 T p. 108; Appendix A.1 T p. 116; VB p. 8; repository github.com/Astheno-sphere/TRF-thesis.
**Likely question.** "What is new, and what is borrowed?" VB Q40 (VB p. 55).

### Slide 17. Backup index
**On screen.** Slides 18 to 31 in two columns. In present mode, jump by typing the slide number.
**Every backup answer follows the same order:** concession first, then what survives, then the section number.

| Slide | Question that triggers it | VB |
|---|---|---|
| 18 q-chain | "Why not a blockchain?" | Q24, p. 48 |
| 19 q-snark | "VERA-SNARK: where is the SNARK?" | Q44, p. 56 |
| 20 q-logistics | "Where is the logistics?" | Q38, p. 54 |
| 21 q-reading | "Does Art 68(12) reach the logs?" | Q9, p. 41 |
| 22 q-authority | "Who endorses Semantics II?" | Q10, p. 41 |
| 23 q-permits | "Are the permits realistic?" | Q32, p. 52 |
| 24 q-proofs | "Your proofs are informal" | Q20, p. 46 |
| 25 q-keys | "You cannot prove key destruction" | Q25, p. 49 |
| 26 q-synthea | "Your synthetic patients are American" | Q31, p. 51 |
| 27 q-residue | "Is what remains anonymous?" | Q11, p. 42 |
| 28 q-rival4 | "Why not just delete and log it?" | Q41, p. 55; B6.3 p. 36 |
| 29 q-roots | "Can the operator rewrite the log?" | Q23, p. 48 |
| 30 q-props34 | "Just export the logs" / the anchor condition | Q18, Q19, pp. 45 to 46 |
| 31 q-adoption | "Is this real, and what does it cost?" | Q2, p. 38; Q37, p. 53 |

Refs: VB pp. 9 to 12.

---

## 7. The five hardest questions, short answers

1. **"Article 17(3)(b) already exempts audit retention, so where is the conflict?"**
   - The exemption covers only what is *necessary* for the legal obligation.
   - The floor needs accountability (who, when, why), not the readable payload. So the payload is not exempt.
   - Art 68(12) has no such exemption at all.
   - VB Q8 p. 40; B1.4 p. 16.
2. **"Semantics II is your own definition."**
   - Yes. Neither reading is in the law. The thesis shows that the choice between them *decides* feasibility, and that choice belongs to legislators and supervisors.
   - Semantics II is not arbitrary: its three conditions each block a named failure.
   - VB Q10 p. 41; Q17 p. 45.
3. **"Isn't this just crypto-shredding?"**
   - Crypto-shredding is the *deletion technique*, and the thesis borrows it (NIST SP 800-88).
   - What is new is the *model*: it says when deletion is impossible and what must survive for the record to stay verifiable. Also new are the invalidation entry as a first-class logged event, and the integration with the EHDS clocks.
   - VB Q28 p. 50; B6.1 p. 34.
4. **"The 39 of 78 and the 90 of 200 are artefacts of your generator."**
   - Agreed: they are not frequencies.
   - What they show is that the code reproduces the propositions record by record. Where the collision happens is set by the analytical criterion, not by the counts.
   - VB Q29 p. 51; Q32 p. 52.
5. **"Can you prove the key is gone?"**
   - No. Destruction can be attested, for example through an HSM audit trail, not proved.
   - That is why slide 11 says verifiable means "the record of the erasure, not the erasure itself".
   - VB Q25 p. 49; B4.7 p. 32.

---

## 8. Concordance: slide to thesis, viva book and app

| Slide | Thesis | Viva book | App |
|---|---|---|---|
| 1 Cover | Abstract pp. i to ii; pp. ix to x | p. 3 | ?p=start |
| 2 Promise | p. i; §7.6 p. 108 | p. 3 | ?p=start |
| 3 Record | §1.1 p. 1; §2.2 p. 15; Fig 1.1 p. 5 | p. 3; B1.1 p. 14 | ?p=witness&r=3&m=11 |
| 4 Strip | §4.4 p. 54; §5.3 p. 83; Cor 1.1 p. 57 | p. 4; B3.2 p. 22 | ?p=witness&r=3&m=116 |
| 5 Research | §4.6 pp. 57 to 59; §5.4 p. 84; Fig 5.2 p. 85 | p. 4; B1.2 p. 14; B3.3 p. 23 | ?p=witness&r=100&m=16 |
| 6 Fixes | §1.2 p. 3; §2.3 p. 17; §2.4 p. 21; §4.10 pp. 70 to 72 | p. 4; B1.4 p. 16; B3.8 p. 27 | ?p=built |
| 7 Model | §4.3 p. 51; §4.4 p. 54 | p. 5; B2.1 to B2.5 pp. 16 to 19 | ?p=start |
| 8 Word | §4.5 pp. 55 to 56 | p. 5; B2.7 p. 20 | ?p=start |
| 9 Result | §4.6 p. 57; §4.7 pp. 60 to 61 | p. 5; B3.1 p. 21; B3.5 p. 25 | ?p=propositions |
| 10 Mechanism | §4.8 pp. 63 to 67; Fig 4.1 p. 64 | p. 6; B4.1 to B4.6 pp. 29 to 31 | ?p=built |
| 11 Audit | §4.9 pp. 68 to 70; §5.7 pp. 87 to 88; Table 4.1 p. 74 | p. 6; B4.3 p. 29; B4.7 p. 32 | ?p=witness&r=100&m=16 |
| 12 Evidence | §5.3 to §5.5 pp. 83 to 86; §5.8 p. 89 | p. 7; B3.9 p. 28 | ?p=ledger |
| 13 Demo | §5.2 p. 79; Table 5.7 p. 90; App A.1 p. 116 | p. 7 | ?p=witness&r=3&m=116, ?p=ledger |
| 14 Limits | §3.7 p. 44; §6.2 p. 92; §6.3 p. 94; App D p. 168 | p. 8 | ?p=start |
| 15 Forward | §6.8 p. 98; Table 4.1 p. 74 | p. 8 | ?p=norway |
| 16 Close | §7.2 p. 104; §7.6 p. 108 | p. 8 | links only |
| 17 Backup | see section 6, slide 17 | pp. 9 to 12 | n/a |

Viva book Part C, by topic: motivation p. 37; method p. 39; legal p. 40; model p. 43; mechanism p. 47; evidence p. 51; Norway p. 52; programme fit p. 54; novelty p. 55; hostile p. 56.

---

## 9. Numbers you must say exactly

| What | Number |
|---|---|
| Records in the run | 200 (100 + 100), seed 20260915 |
| Records violating, Semantics I | 90 |
| Violations, Semantics I | 95 |
| No-request research collisions | 39 of 78 |
| Invalidations, Semantics II | 138 |
| Violations, Semantics II | 0 |
| Record 3 | created 11, request 115, deadline 116, floor to 131, collision months 116 to 131 |
| Record 100 | created 7, permit ends 10, ceiling 16, floor to 19, collision months 16 to 19 |
| Floors | 120 months illustrative; 72 in Norway's pilot; 12 for research logs |
| Exhaustive search | $2^{14}$ = 16,384 patterns per case |
| Key dates | implementing acts March 2027; application March 2029 and 2031 |
| Helsedirektoratet reply | 19 October 2026 (Appendix D) |
| Datatilsynet enquiry | 23 September 2026, no reply |

**Next step:** the Streamlit app walkthrough: each page, which proposition it shows, and how to drive it for both semantics.
