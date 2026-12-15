# OCAR Oxford Essay Prize 2027 — Writing Brief

**Prompt 01 · Economics** (set by Adam Butlin, DPhil Candidate in Economics, Balliol College, Oxford)
> "Could a computer simulation of every individual in the global economy answer our biggest economic questions?"

**Title (proposed):** The Granularity Fallacy: Why Simulating Every Individual Won't Answer Economics' Biggest Questions

**Deadline:** 3 January 2027 · ≤1,500 words · MLA 9 · double-blind (no name/school in text)

---

## Thesis (one sentence)

A fully granular simulation of the global economy would be a remarkable *microscope* for tactical questions, but it cannot answer economics' biggest questions — because granularity does not equal accuracy, simulated agents cannot be reflexive, and the data such a model requires cannot exist.

## Argument skeleton with word budget

| Section | Words | Content |
|---|---|---|
| Hook + thesis | 150 | Name the dream (digital twin economy). Thesis: it answers tactical questions, not the biggest ones. Define "biggest": sustaining growth, taming crises, reducing inequality — questions of policy and norm. |
| What the simulation would do well | 300 | Concede strength: agent-based models already outperform representative-agent DSGE models at reproducing crises (Farmer & Foley; Haldane & Turrell, Bank of England). Granularity enables stress-testing policy at individual level. |
| Evidence 1 — granularity fallacy | 400 | **Personal experimental evidence:** a controlled benchmark on 56,637 measured records (Rahim): the more complex deep model was router-blind (gate entropy ≥ 93%), insensitive to wrong inputs, collapsed on hard targets (r ≈ 0.01), while a simple linear baseline held r = 0.39–0.83. Lesson: added complexity can add blindness, not accuracy. A quadrillion-agent economy multiplies this risk: more parameters, more calibration error, error propagation. |
| Evidence 2 — the reflexivity wall | 300 | Lucas critique (1976): agents react to policy announcements; a simulation's agents do not (unless it models its own observability — infinite regress). Biggest questions are precisely the reflexive ones: telling a simulated economy "we will raise rates" changes nothing; telling a real economy changes everything. Goodhart's law: the moment the model guides policy, behaviour adapts to defeat the model. |
| Evidence 3 — the data wall | 200 | "Every individual" requires every individual's data: consumption, labour, health, intentions. Most of it does not exist, and much of it cannot ethically be collected (privacy). LLM research already hits data ceilings (Villalobos et al. 2024) with far simpler unit data. |
| Counter-argument + rebuttal | 100 | "Solving granularity will fix this." Rebuttal: the barriers are not computational but structural — reflexivity and normativity are properties of the real world, not of compute. |
| Conclusion | 50 | The simulation would be the greatest microscope ever built — and still not an oracle. Microscopes answer "what is happening"; the biggest economic questions are "what should we do." |

## Judge-traps to avoid

1. No sci-fi hype — an Oxford econ DPhil reviews ABMs daily.
2. Do NOT pretend agent-based modelling is new — credit Farmer & Foley (2009) and existing work, then push beyond it.
3. Define "biggest economic questions" explicitly and keep answering THAT question.
4. Keep the tone measured: "would help with X, cannot answer Y" — judges reward nuance over absolutes.

## Sources for Works Cited (MLA 9)

1. Rahim, Md Mushfiqur. "Ligand Fingerprints, Not Expert Routing or Pocket Conditioning, Drive Cross-Family Affinity Prediction in Protein Foundation Models: A Controlled Study on 56,637 Measured ChEMBL Records." *figshare*, 2026, doi.org/10.6084/m9.figshare.35002837.v1. Preprint. (Cite as your own experiment — unique evidence.)
2. Farmer, J. Doyne, and Duncan Foley. "The Economy Needs Agent-Based Modelling." *Nature*, vol. 460, no. 7256, 2009, pp. 685–686.
3. Lucas, Robert E. "Econometric Policy Evaluation: A Critique." *Carnegie-Rochester Conference Series on Public Policy*, vol. 1, 1976, pp. 19–46.
4. Haldane, Andrew G., and Arthur Turrell. "An Interdisciplinary Model of Macroeconomics." *Oxford Review of Economic Policy*, vol. 34, no. 1–2, 2018, pp. 219–251.
5. Strathern, Marilyn. "'Improving Ratings': Audit in the British University System." *European Review*, vol. 5, no. 3, 1997, pp. 305–321. (Goodhart's law formulation.)
6. Epstein, Joshua M., and Robert Axtell. *Growing Artificial Societies: Social Science from the Bottom Up.* MIT Press, 1996.
7. Villalobos, Pablo, et al. "Will We Run Out of Data? An Analysis of the Limits of LLM Datasets." *arXiv*, 2024, arXiv:2404.04175.

## Your own facts to weave in (from preprint #1)

- 56,637 measured Ki/IC50/Kd records → 41,271 unique pairs, 11 human receptors
- Router gate entropy ≥ 93% of maximum (near-random routing)
- Wrong-pocket control matched the real-pocket model (no structural signal)
- Ridge (simple linear) r = 0.39–0.83 overall; r = 0.53 where deep models collapsed to r ≈ 0.01
- Random splits overstated performance by 0.10–0.21 in r (analogue recall)
- Analogy: "a model of every receptor" ↔ "a model of every person" — same granularity promise, same trap

## Writing schedule

- Register free at oxford-research.uk.com/essay-competition BEFORE 20 December (referee = a college teacher)
- 21–28 Dec: 200–300 words/day → full draft by 28 Dec
- 29 Dec–1 Jan: polish + Works Cited
- 2 Jan: submit (never on the last day)
