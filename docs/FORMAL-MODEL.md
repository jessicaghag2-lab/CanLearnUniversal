# Formal Model — Punjabi Captions, in Symbols

**Status: DRAFT. Part of the starter project `punjabi-captions-formal-proof-project`. Sent to Zoom on December 10, 2026 (access@zoom.us); awaiting reply.**

## Opening — background

On November 3, 2026, Zoom was asked to add Punjabi to its automated and translated captions. On November 6, 2026, a separate follow-up asked for Punjabi typed or spoken in live chat to be auto-translated to English when sent, ideally in reverse as well. This document is the formal model behind the argument in the README: the chains, the truth table, the falsifying row, and the practicability test, in symbols. It was published on GitHub and GitLab on December 9, 2026, and sent to Zoom on December 10, 2026.

## The theorem

**Theorem.** Adding Punjabi to Zoom's automated and translated captions is practicable, needed, and fairness-improving.

In symbols:

- **Pr** = "adding Punjabi captions is practicable." Pr holds exactly when the pipeline, the data, and the test all hold: **Pr ↔ (Pipe ∧ Data ∧ Test)**.
- **Need** holds: there is a real population with I false — Punjabi-speaking participants who cannot follow a meeting without Punjabi captions — and Punjabi is larger than every language Zoom already includes, on every measure where a count exists.
- **Fairness-improving:** **I → U → P → J**, so restoring I for that population restores the chain to J.

Why the theorem is correct, in one paragraph: the chains hold as requirements; the falsifying row ¬I ∧ ¬J exists in real life; none of the three practicability conditions fails; and the census figures confirm the need.

The proofs used are: (1) propositional deduction along the chains, checked by truth table; (2) disproof of the contrary claim by counterexample — the falsifying row; and (3) the three-condition practicability test. The coverage numbers are checked by running `src/coverage.py`.

## Notation

| Symbol | Meaning |
|---|---|
| A | Absence of fear, anxiety, or insecurity |
| E | Efficiency — a process that reaches a decision, on the evidence and the law, within a time and at a cost the parties can actually bear, without unnecessary steps, repetitions, or delays |
| C | Certainty — a person can know, in advance, what the rule is, what the process will be, what evidence counts, and what will happen |
| J | Fairness — each party is heard, the decision is made on the evidence and the stated rule rather than on power or favour, the reasons are given in words that can be checked, the decision can be challenged, and the outcome can be relied on |
| I | Inclusion — a participant can follow the meeting in a language they understand (here: Punjabi captions) |
| U | Understanding — the participant knows what is happening, why, and how |
| P | Participation — the participant can speak, ask, challenge, and be heard, on the same terms as everyone else |

## Step 1 — The chains

**Principle used: propositional deduction.** Each arrow is a requirement, not a preference. Read A → E as: if A, then E is possible; if ¬A, E is blocked. The same for each link.

**A → E → C → J**

**I → U → P → J**

**Reason this step matters:** it fixes what fairness requires before any numbers are counted. Remove I, and U collapses. Remove U, and P collapses. Remove P, and J collapses with it.

## Step 2 — Truth table: one link

**Principle used: the truth table for material implication.** Implication fails in exactly one row.

| p | q | p → q |
|---|---|---|
| T | T | T |
| T | F | **F** — the only row where implication fails |
| F | T | T |
| F | F | T |

The chain fails exactly when a link is broken: A true and E false, E true and C false, or C true and J false. Run `python3 src/proof.py` to see all 16 rows of the A/E/C/J chain.

**Reason this step matters:** it shows the deduction is mechanical, not rhetorical. The chain's behaviour is fixed by the table, and anyone can run the script and see it.

## Step 3 — The falsifying row

**Principle used: disproof by counterexample.** One real case that satisfies the premises and breaks the conclusion is enough to bust a universal claim.

Claim to bust: "Captions in other languages are enough for procedural fairness."

Falsifying row: **¬I ∧ ¬J**

A Punjabi-speaking participant, no Punjabi captions, and an unfair process — unfair *because* there were no Punjabi captions. One such row is enough to bust the claim. Zoom's translated-captions page (updated Dec 10, 2026) does not list Punjabi, while listing Hindi, Bengali, Tamil, Telugu, and many others. That participant is the row, in real life.

**Reason this step matters:** it turns the argument from an abstract chain into a concrete, checkable fact. Anyone can open Zoom's page and see that Punjabi is absent.

## Step 4 — Practicability: the three conditions

**Principle used: proof by conjunction — Pr ↔ (Pipe ∧ Data ∧ Test).** To prove ¬Pr, show ¬Pipe, or ¬Data, or ¬Test. If none of the three fails, ¬Pr is not proved.

Let **Pr** = "adding Punjabi captions is practicable."

Pr holds if all three hold:

1. **Pipe** — the caption pipeline already exists in many languages.
2. **Data** — Punjabi speakers and text data already exist at scale.
3. **Test** — caption accuracy can be tested, measured, and improved in Punjabi as in every other supported language.

**Pr ↔ (Pipe ∧ Data ∧ Test)**

To prove ¬Pr, show ¬Pipe, or ¬Data, or ¬Test. On the evidence in the README, none of the three fails. Therefore ¬Pr is not proved.

**Reason this step matters:** "it can't be done" is the objection that would end the conversation. The three-condition test puts the burden where it belongs — on the specific condition that supposedly fails — and none of them does.

## Step 5 — What would change the answer

**Principle used: falsifiability.** A proof that cannot say what would change its mind is not a proof; it is a slogan.

- If Zoom published a test showing Punjabi caption accuracy cannot be measured or improved by the same method as other languages, condition (3) would fail — and this model would say so, on the record.
- If the census figures, once verified at Statistics Canada, turned out materially different, the coverage numbers in `src/coverage.py` must be corrected — the chain does not depend on any single number, only on I being false for a real population.
- If a participant who needs Punjabi captions can already follow every Zoom meeting in another language they understand, then for *that* participant I is not false. The claim is about the population that cannot, not about any one person.

**Reason this step matters:** it keeps the proof honest after it is sent. The argument stands or falls on evidence anyone can check, including evidence that would go against it.

## Conclusion

**The theorem, restated:** adding Punjabi to Zoom's automated and translated captions is practicable, needed, and fairness-improving.

**How it was derived and proved:** by propositional deduction along the two chains, checked by truth table; by disproof of the contrary claim by counterexample, the falsifying row ¬I ∧ ¬J; and by the three-condition practicability test, in which none of the three conditions fails. This proof was **not** derived by mathematical induction — no base case and no inductive step over the natural numbers are used anywhere in it, and it must not be described as an induction proof.

## Overall valuation

The model is sound on its premises: the chains hold as requirements, the falsifying row is real and checkable, and the numbers are the strongest available, with primary figures first and secondary figures labelled. Its limits are plain: the Brampton knowledge figure (189,235 / 29.1%) is unverified and is excluded rather than used; practicability is about the pipeline, not a promise about Zoom's internal roadmap or timeline; and the model establishes that the change is worth Zoom's consideration, not that Zoom must make it by any date.
