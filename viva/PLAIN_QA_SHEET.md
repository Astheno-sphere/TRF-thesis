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

*Pages refer to the thesis and the code repository. Full derivations are in the viva book, Part B.*
