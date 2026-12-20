# RLT-SAIR-001 — Understanding and Discovery

**Status:** Proposed research roadmap · 20 December 2026  
**Competition:** SAIR Understanding Challenge, Season 1  
**Problem:** Unselected; official list scheduled for 10 January 2027.

This is an independent Reading Level Test (RLT) research plan in a participant-side fork, not an official SAIR document or an assertion of registration, affiliation, acceptance, or a completed mathematical result.

> A verified proof establishes a formal relationship. Understanding that relationship enables further discovery.

## Research question

Can the process of checking a proof, identifying its essential mathematical mechanism, and testing the boundaries of that mechanism lead to genuinely new questions and verifiable mathematical progress?

The competition's two objectives are the primary deliverables. Formal verification supports them; it is not a substitute for explanation, novelty, or discovery.

## Research workflow

| Stage | Work | Exit evidence |
|---|---|---|
| 001A — Intake | Preserve the official result, proof, references, known questions and toolchain requirements. | Pinned sources, statement register, attribution and scope. |
| 001B — Understanding | Read the proof; locate its critical step, dependencies, invariants and necessary assumptions. Seek a simpler argument or motivating example. | Faithful mathematical explanation, worked example and justification of the critical step. |
| 001C — Discovery | Derive candidate questions directly from the mechanism: weaker hypotheses, sharp bounds, generalizations, converse claims, constructive variants or failure cases. | Prior-art register; precisely stated new question or new progress; explicit connection to the original idea. |
| 001D — Verification | Prove a result or special case, or conduct reproducible computations; test boundary conditions and proposed counterexamples. | Claim-to-evidence ledger, versioned artifacts, replay logs, limitations and independent review where practical. |
| 001E — Communication | Translate the mathematical mechanism and discovery for mathematicians outside the specialty. | Own-voice video and LaTeX companion meeting the official format; optional code and Lean artifacts. |

## Problem selection (10–20 January)

Review the official list before choosing a result. Prioritize:

- A precisely stated known theorem with an accessible original proof and references.
- A nontrivial explanatory gap rather than merely a lengthy formalization.
- A plausible mathematical mechanism that suggests a tractable adjacent question.
- A substantive opportunity beyond known questions and existing results.
- Feasible evidence within the time available and official problem-selection constraints.

Score each candidate on these five dimensions (0–2 each) with a written justification; the score is a triage aid, not a claim of mathematical merit. Reject or defer candidates that lack adequate source material, have unresolvable scope ambiguity, or cannot support a realistic discovery plan. Select the best feasible candidate rather than promising a predetermined result.

Before 10 January, an optional problem proposal can follow the official [template](problems/README.md). Propose only a known result with a genuine explanatory gap, a precise statement, references and a register of already-known questions. Organizer acceptance is not assumed.

## Verification and correspondence

Use the [RLT kernel](https://github.com/thinkthoughts/rlt) and [RLT-RV](https://github.com/thinkthoughts/rlt-rv) where they are applicable, without making competition success depend on either tool. Pin actual commits, toolchains and inputs when work begins.

Keep these layers distinct:

1. **Convention:** notation, definitions, assumptions and domains.
2. **Written expression:** original theorem and explanatory claims, with source references.
3. **Proved relationship:** exact statements and evidence, including formal proofs when available.
4. **Observed record:** reproducible computations and execution logs; physical measurements only when relevant.

For every formal claim, check correspondence to the intended mathematical statement, not just proof acceptance. Audit assumptions and axioms, detect placeholders, and use appropriate negative controls. Independently replay with the official Lean kernel and, where supported, alternate checkers such as Nanoda or OxiLean. Record unsupported cases and disagreements rather than treating them as success. A checker agreement does not establish novelty or source fidelity.

Use the competition's support labels for substantive claims: **proved**, **Lean-verified**, **computed**, **cited**, **heuristic**, or **conjectured**. Keep proof, numerical evidence and conjecture distinct. Record claim ID, source location, statement, assumptions, support label, evidence pointer, limitations and reviewer status. A hash authenticates artifact identity, not mathematical correctness.

## Discovery standard

A submission should answer:

- What mathematical mechanism makes the original result work?
- Why is the hardest step justified?
- Which new question follows from that mechanism?
- What is actually new relative to the official known questions and broader literature?
- What has been proved or computed, and what remains open?

Document literature searches, source dates, citations and verified distinctions from known work. Do not advertise a result as new solely because a model generated it or a proof checker accepted it. Preserve unsuccessful attempts when they help explain why a conjecture needs qualification.

## Calendar

| Target | Milestone |
|---|---|
| 20 Dec 2026 – 9 Jan 2027 | Register if participating; prepare templates, reproducibility checks and candidate-selection criteria. |
| 10 Jan 2027 | Retrieve and pin official problem list, toolchain requirements and current rules. |
| 10–20 Jan | Compare candidate results; confirm team and problem selection on the platform. |
| 21 Jan – 5 Feb | Complete source correspondence and an initial explanation; generate candidate follow-up questions. |
| 6–19 Feb | Investigate the strongest question; check novelty, prove special cases or collect evidence. |
| 20–28 Feb | Freeze a first evidence package; obtain independent review; draft report and video. |
| 1–4 Mar | Final replay, claim audit, correction and format check. |
| 5 Mar | Official submission deadline. |
| 31 Mar | Results and review feedback; record lessons for RLT. |

Intermediate dates are RLT planning targets, not official deadlines.

## Deliverables and disclosure

- A video no longer than 15 minutes, narrated by the human team, explaining the result and discovery to a mathematician in another field.
- A LaTeX companion of at most 10 pages, with each main claim's support identified.
- Optional Lean source and reproducible supplementary evidence.
- An AI-use record: tools, versions where available, roles in search/proof/explanation, human review and attribution. AI assistance does not establish independent review.
- A record of registration, selection and submission status, kept separate from research acceptance.

Keep exploratory competition-specific work unpublished until the team has confirmed the applicable publication, attribution and submission requirements. Do not copy an existing formal proof when the official problem instructions prohibit it.

## Sources

- [Official competition](https://competition.sair.foundation/competitions/understanding-challenge-s1)
- [Official upstream repository](https://github.com/SAIRcompetition/understanding-challenge-season1)
- [Competition rules in this fork](rules/overview.md)
- [Problem proposal format in this fork](problems/README.md)
- [Terence Tao: New SAIR competition — the Understanding challenge](https://terrytao.wordpress.com/2026/12/04/new-sair-competition-the-understanding-challenge/)
- Fork baseline at planning time: `1dd35df99d0b1d0b5eb9226102aa75d5ec95a0db`. Recheck the official sources for revisions before selection and submission.

## Next action

Confirm participant registration before the deadline. Prepare for the problem-list release on 10 January 2027. No theorem, new question, team membership or competition submission is claimed at this stage.
