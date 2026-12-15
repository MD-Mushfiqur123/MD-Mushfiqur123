# Submission form fields — ready to copy

> **Note:** YSM requires the abstract to be **under 250 words, one paragraph**. Use the "Short abstract (≤250 words)" below for the manuscript; the long abstract is kept for reference only.

## Short abstract (≤250 words — use this)

Protein foundation models such as ESM-2 encode transferable structural and evolutionary features, and expert-routing overlays have been proposed as a route to modular drug-receptor specialization, accompanied by simulated reports of large accuracy margins. In this study we test what survives measurement. We curate 56,637 measured Ki/IC50/Kd records for eleven human receptors from ChEMBL, reduce them to 41,271 unique receptor-ligand pairs, and combine 2048-bit Morgan fingerprints with embeddings from a frozen ESM-2 650M checkpoint. Under Bemis-Murcko scaffold-disjoint splits, five-seed Pearson correlation reaches r = 0.50-0.80 for the ten data-rich receptors; random splits overstate performance by 0.10-0.21 in r, confirming that naive splits largely measure analogue recall; and a temporal split lowers performance further (r = 0.11-0.72). Three controls are decisive. The trained router remains near-uniform (gate entropy >= 93% of maximum) and never outperforms a frozen-uniform router, measuring router blindness rather than curing it. Cross-attention receptor conditioning improves the shared model only marginally and not significantly, and a wrong-pocket control matches it: the small gains do not come from pocket structure. A Ridge regression on fingerprints alone is competitive throughout (r = 0.39-0.83) and is the only model with signal on the low-resource receptor (r = 0.53 where deep models collapse to r ~ 0.01). On measured data, expert routing and router re-anchoring are not the operative mechanism of cross-family affinity prediction; fingerprint baselines remain the bar such architectures must clear.

## Title

Ligand Fingerprints, Not Expert Routing or Pocket Conditioning, Drive Cross-Family Affinity Prediction in Protein Foundation Models: A Controlled Study on 56,637 Measured ChEMBL Records

## Abstract (standalone)

Protein foundation models such as ESM-2 encode transferable structural and evolutionary features, and sparse expert-routing overlays with router re-anchoring have been proposed as a route to modular drug-receptor specialization, accompanied by simulated reports of large accuracy margins. In this study we test what survives measurement. We curate 56,637 measured Ki/IC50/Kd records for eleven human receptors (dopamine D2/D3, serotonin 5-HT1A/5-HT2A, muscarinic M1, GABA-A a1, adrenergic a2A/b2, histamine H1, and the SERT/DAT transporters) from ChEMBL, reduce them to 41,271 unique receptor-ligand pairs, and combine 2048-bit Morgan fingerprints with embeddings from a genuine frozen ESM-2 650M checkpoint. Under Bemis-Murcko scaffold-disjoint splits, five-seed Pearson correlation reaches r = 0.50-0.80 for the ten data-rich receptors; random splits overstate performance by 0.10-0.21 in r, confirming that naive splits largely measure analogue recall; and a temporal split lowers performance further (shared-model r = 0.11-0.72). Three controls are decisive. First, the trained router remains near-uniform (gate entropy >= 93% of maximum) and never outperforms a frozen-uniform router, measuring router blindness rather than curing it. Second, cross-attention receptor conditioning improves the shared model only marginally and not significantly, and a wrong-pocket control that deliberately supplies wrong pocket residues matches it: the small gains do not come from pocket structure. Third, a Ridge regression on the fingerprints alone is competitive throughout (r = 0.39-0.83) and is the only model with signal on the low-resource receptor (r = 0.53 where the deep models collapse to r ~ 0.01). We conclude that, on measured data, expert routing and contrastive router re-anchoring are not the operative mechanism of cross-family affinity prediction, and that fingerprint baselines remain the bar such architectures must clear.

## Keywords

protein foundation models; ESM-2; binding affinity prediction; ChEMBL; Morgan fingerprints; scaffold-disjoint split; mixture-of-experts; machine learning benchmarking

## Author

Md Mushfiqur Rahim
Govt. Azizul Haque College, Bogura, Bangladesh
Email: 20mahin2020@gmail.com
ORCID: 0009-0003-1021-685X

## Short pitch (if the form asks "why this project matters", ~100 words)

Benchmarks in AI drug discovery are increasingly shaped by simulation-only reports, and students and small labs cannot tell which methods actually work. This study answers a simple question with measurements instead of simulations: do expert-routing and pocket-conditioning mechanisms in protein foundation models genuinely drive binding-affinity prediction? The finding is practical for the field and for resource-limited researchers everywhere: a linear model on standard chemical fingerprints remains the honest baseline that billion-parameter architectures must first beat. All data, scripts, and frozen artefacts are public, so anyone can reproduce every number in this paper on a single machine.
