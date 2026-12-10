# Punjabi Captions Are Practicable — A Formal Proof

**Status: DRAFT, PUBLIC. A starter project, built Nov 5, 2026, at Jazz's direction — to get it initiated, to show that adding Punjabi to Zoom's captions is practicable and much needed, and that including the people who speak that language is a great advantage that improves quality and procedural fairness. Using formal logic and mathematics. Sent to Zoom on December 10, 2026 (access@zoom.us); awaiting reply.**

## Opening — background

On November 3, 2026, an email was sent to Zoom (access@zoom.us) asking for Punjabi to be added to Zoom's automated captions and translated captions. On November 6, 2026, a follow-up asked, separately, for Punjabi typed or spoken in live chat to be auto-translated to English when sent, ideally in reverse as well. This project was built at Jazz's direction to put the captions case together as a short formal proof, in logic and mathematics. It was published on GitHub and GitLab on December 9, 2026, the regional statistics were added on December 10, 2026, and the proof was sent to Zoom on December 10, 2026.

The question this project answers: **Should Punjabi be added to Zoom's automated and translated captions?**

This document states the theorem first, then proves it step by step, naming the proof or principle used at every step, and closes by restating the theorem, saying how it was derived, and valuing the whole.

## The theorem

**Theorem.** Adding Punjabi to Zoom's automated and translated captions is practicable, needed, and fairness-improving.

What each word means here:

- **Practicable** — the caption pipeline already exists, Punjabi speakers and text data already exist at scale, and caption accuracy can be tested, measured, and improved in Punjabi as in every other supported language. In symbols: Pr ↔ (Pipe ∧ Data ∧ Test).
- **Needed** — there is a real population that cannot follow Zoom meetings without Punjabi captions, and Punjabi is larger than every language Zoom already includes, on every measure where a count exists.
- **Fairness-improving** — inclusion restores the chain that makes a process fair: inclusion leads to understanding, understanding to participation, participation to fairness (I → U → P → J).

Why the theorem is correct, in one paragraph: the two chains below hold as requirements, not preferences; a real falsifying row exists — a Punjabi-speaking participant with no Punjabi captions, whose process is unfair because of that absence; none of the three practicability conditions fails on the evidence; and the census figures confirm the need.

The proofs used to establish this are: (1) propositional deduction along the chains; (2) disproof of the contrary claim by counterexample — the falsifying row; (3) the three-condition practicability test; (4) the runnable coverage check in `src/coverage.py`; and (5) comparison of the census figures, primary figures first, secondary figures labelled as secondary.

## Step 1 — The chains

**Principle used: propositional deduction.** Each arrow is a requirement, not a preference. Read A → E as: if A, then E is possible; if ¬A, E is blocked. The same for each link.

From the Precedentory work (corpus §27, Principle 16; law reform paper §11):

- **A** = absence of fear, anxiety, or insecurity
- **E** = efficiency
- **C** = certainty
- **J** = fairness — a process in which each party is heard, the decision is made on the evidence and the stated rule rather than on power or favour, the reasons are given in words that can be checked, the decision can be challenged, and the outcome can be relied on

**A → E → C → J**

Applied to captions, let:

- **I** = inclusion — a participant can follow the meeting in a language they understand (here: Punjabi captions, automated and translated)
- **U** = understanding — the participant knows what is happening, why, and how
- **P** = participation — the participant can speak, ask, challenge, and be heard, on the same terms as everyone else

**I → U → P → J**

Read it as a chain of requirements:

- **I → U:** Without captions in a language they understand, a Punjabi-speaking participant cannot understand what is happening in real time. They are not slow. They are excluded.
- **U → P:** Without understanding, there is no participation. A person who cannot follow the discussion cannot ask a question about it, challenge a claim in it, or consent to a decision made in it.
- **P → J:** Without participation, there is no procedural fairness — because procedural fairness *is* being heard, on the evidence and the stated rule, with reasons that can be checked. A process that decides a person's matter in a language they cannot follow is unfair *because* it excludes them, not in spite of it.

Remove I, and U collapses. Remove U, and P collapses. Remove P, and J collapses with it.

**Reason this step matters:** it fixes what fairness requires before any numbers are counted. If the chain is right, the absence of Punjabi captions is not a minor inconvenience; it is a break in the chain itself.

## Step 2 — The falsifying row

**Principle used: disproof by counterexample.** One real case that satisfies the premises and breaks the conclusion is enough to bust a universal claim.

The claim "captions in other languages are enough" is busted by one row:

**¬I ∧ ¬J** — a Punjabi-speaking participant, no Punjabi captions, and an unfair process, *because* there were no Punjabi captions.

One such row is enough. It is not a hypothetical: Zoom's own translated-captions page, updated December 10, 2026, does not list Punjabi, while it lists Hindi, Tamil, and Telugu, with Bengali supported only in a limited way, and many others. A participant who speaks Punjabi and not those languages is the falsifying row, in real life.

**Reason this step matters:** it turns the argument from an abstract chain into a concrete, checkable fact. Anyone can open Zoom's page and see that Punjabi is absent.

## Step 3 — Practicability

**Principle used: proof by conjunction — Pr ↔ (Pipe ∧ Data ∧ Test).** To prove ¬Pr, show ¬Pipe, or ¬Data, or ¬Test. If none of the three fails, ¬Pr is not proved.

Practicability is proved, not asserted, by three facts:

1. **The pipeline already exists.** Zoom already does automated captions and translated captions in many languages. Adding a language is adding a language model to an existing pipeline, not inventing captioning.
2. **The language already exists in the data.** Punjabi is one of the most widely spoken languages in Canada — in Brampton, 141,005 people reported Punjabi as a mother tongue (23.7% of single responses, 2021 Census, verified Nov 5, 2026 in the City of Brampton Census Bulletin #3 compiling Statistics Canada), and 942,000 people across Canada could speak Punjabi (Statistics Canada, The Daily, Jan 22, 2025). The 189,235 (29.1%) "could speak Punjabi in Brampton" figure from the Nov 3 summary could **not** be verified — it is not in Bulletin #3, which instead gives 114,145 (17.54%) speaking Punjabi most often at home — so it stays flagged unverified in `src/coverage.py` and must not be used publicly until found at Statistics Canada. The speakers, the text, and the demand are already there.
3. **The test is the same test.** A proof that is testable, workable, learnable, and improvable is the procedure by which fear is removed (corpus §27–§28). Caption accuracy can be tested, measured, and improved in Punjabi exactly as it is tested, measured, and improved in every other language Zoom already supports.

A claim that it is impracticable would have to show which of those three fails. None of them does on the evidence available.

**Reason this step matters:** "it can't be done" is the objection that would end the conversation. The three-condition test puts the burden where it belongs — on the specific condition that supposedly fails — and none of them does.

## Step 4 — The numbers

**Principle used: comparison on verified measures, primary figures first, secondary figures labelled as secondary.** A claim about need must be checked against the numbers, and a number must say where it came from.

Zoom's own pages, checked December 10, 2026, list Hindi, Tamil, and Telugu as fully supported for translated captions, with Bengali supported only in a limited way — and Punjabi appears nowhere. The same is true for automated captions: Bengali, Hindi, Tamil, and Telugu are listed; Punjabi is not. (Zoom Support, "Viewing captions in another language," updated December 10, 2026; "Enabling or disabling automated captions," updated November 21, 2026.)

Against that, the 2021 Census shows Punjabi is larger than each of those languages on every measure where a count exists:

**Brampton** (City of Brampton Census Bulletin #3, 2021 Census) — mother tongue: Punjabi 141,005, Hindi 19,645, Tamil 14,030. Spoken most often at home: Punjabi 114,145, Hindi 13,560, Tamil 10,790.

**Canada** (Statistics Canada, 2021 Census) — can speak the language: Punjabi 942,170, Hindi 761,425, Tamil 237,890, Bengali 120,605, Telugu 54,685. Spoken predominantly at home: Punjabi 520,390, Hindi about 92,000.

**Ontario and Canada, mother tongue** (Statistics Canada Table 98-10-0180-01, as reproduced by Community Accounts for Ontario and ToDoCanada for Canada — not read directly at Statistics Canada): Ontario single responses — Punjabi 260,080, Tamil 126,640, Hindi 87,030, Bengali 54,990, Telugu 20,720. Canada single responses — Punjabi 666,585, Tamil 152,850, Hindi 152,820, Bengali 87,580, Telugu 30,045.

There is no region and no measure in the data found where any included language exceeds Punjabi.

Note: the often-quoted Brampton figure of 189,235 people (29.1%) who could speak Punjabi could not be verified at Statistics Canada and is not used here.

**Reason this step matters:** it answers the quiet objection that Punjabi might simply be a smaller language than the ones Zoom already supports. On every measure found, it is larger.

## Step 5 — Quality and procedural fairness: the advantage

**Principle used: the chain again (I → U → P → J), applied to the process itself.** Inclusion is a great advantage, not a cost, because it improves the process itself:

- **Quality:** a meeting where everyone can follow it produces better questions, better challenges, and better decisions. Errors that would have passed unnoticed get caught, because more people can actually hear them.
- **Procedural fairness:** a participant who can follow, ask, and challenge is a participant who has been heard. That is the definition of J above — and it is the definition that does not use the word "fair" in it.

**Reason this step matters:** it shows the ask is not only about one community's access. A process that hears everyone in it works better for everyone in it.

## Step 6 — What would change the answer

**Principle used: falsifiability.** A proof that cannot say what would change its mind is not a proof; it is a slogan.

- If Zoom published a test showing Punjabi caption accuracy cannot be measured or improved by the same method as other languages, condition (3) of the practicability test would fail — and this model would say so, on the record.
- If the census figures, once verified at Statistics Canada, turned out materially different, the coverage numbers in `src/coverage.py` must be corrected — the chain does not depend on any single number, only on I being false for a real population.
- If a participant who needs Punjabi captions can already follow every Zoom meeting in another language they understand, then for *that* participant I is not false. The claim is about the population that cannot, not about any one person.

**Reason this step matters:** it keeps the proof honest after it is sent. The argument stands or falls on evidence anyone can check, including evidence that would go against it.

## Why this matters

It helps advocate for the greater Punjabi community, wherever they may be. To empower and uplift. Despite bad, horrible pasts. To move from bitterness and cynicism — to better, and optimistic, and hopeful. ☺️

A language is not only a way of speaking. It is a way of belonging. When a Punjabi speaker can follow a meeting, a class, a hearing, or a family call in their own language, they are not only included. They are empowered — and a community that is empowered, wherever its people are, can move forward together, from what was, toward what can be.

It ties into our mental health advocacy passions and hobbies, too. Being heard in your own language — being understood, not talked past — is mental health. It is what "be someone's owl" means in practice: the lookout who makes sure nobody is left out of the conversation because of the language they speak.

## A second, related ask — live-chat translation

Separately from captions, a follow-up sent to Zoom on Nov 6, 2026 asked for Punjabi typed or spoken in live chat to be auto-translated to English when sent, and ideally the reverse as well. That ask is not part of this proof; it is recorded here so the two requests are not confused.

## What this project is, and is not

- **Is:** a starter proof, in formal logic and mathematics, that Punjabi captions are practicable, much needed, and fairness-improving — built to be tested, corrected, and improved.
- **Is not:** a claim that any specific person at Zoom acted in bad faith, a legal finding, or a published paper. It is a draft argument, to be verified at primary sources before any public use.
- **Next step, on Jazz's word:** the proof was sent to Zoom on December 10, 2026 (access@zoom.us). The next step is to follow up with Zoom, or to share it with other stakeholders and executives.

## Conclusion

**The theorem, restated:** adding Punjabi to Zoom's automated and translated captions is practicable, needed, and fairness-improving.

**How it was derived and proved:** by propositional deduction along the two chains (A → E → C → J and I → U → P → J); by disproof of the contrary claim by counterexample, the falsifying row ¬I ∧ ¬J, which exists in real life on Zoom's own support page; by the three-condition practicability test, in which none of the three conditions fails; and by the runnable coverage check in `src/coverage.py` together with the census comparison, primary figures first. This proof was **not** derived by mathematical induction — no base case and no inductive step over the natural numbers are used anywhere in it, and it must not be described as an induction proof.

## Overall valuation

The proof is sound on its premises: the chains hold as requirements, the falsifying row is real and checkable, and the numbers are the strongest available, with primary figures first and secondary figures labelled. Its limits are plain: the Brampton knowledge figure (189,235 / 29.1%) is unverified and is excluded rather than used; practicability is about the pipeline, not a promise about Zoom's internal roadmap or timeline; and the proof establishes that the change is worth Zoom's consideration, not that Zoom must make it by any date. What it establishes is a fairness-improving, practicable, needed change — and a process that hears everyone in it works better for everyone in it.

## How to run it

```bash
# 1. Open this folder in Visual Studio Code
code .

# 2. Run the proof checker (Python 3, no extra packages)
python3 src/proof.py

# 3. Run the coverage check
python3 src/coverage.py
```

See `docs/START-HERE.md` for the full GitHub + VS Code setup, step by step.

## Files

- `README.md` — this file: the argument, in full
- `src/proof.py` — the chain and the falsifying row, as runnable logic
- `src/coverage.py` — the coverage numbers, with their sources and verification flags
- `docs/START-HERE.md` — how to start this project on GitHub and in Visual Studio Code
- `docs/FORMAL-MODEL.md` — the formal model, in symbols, with truth tables
