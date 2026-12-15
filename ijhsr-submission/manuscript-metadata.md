# IJHSR manuscript metadata — copy-paste ready

## Title

Ligand Fingerprints, Not Expert Routing or Pocket Conditioning, Drive Cross-Family Affinity Prediction in Protein Foundation Models: A Controlled Study on 56,637 Measured ChEMBL Records

## Abstract (standalone, use in form and manuscript)

Protein foundation models such as ESM-2 encode transferable structural and evolutionary features, and sparse expert-routing overlays with router re-anchoring have been proposed as a route to modular drug-receptor specialization, accompanied by simulated reports of large accuracy margins. In this study we test what survives measurement. We curate 56,637 measured Ki/IC50/Kd records for eleven human receptors (dopamine D2/D3, serotonin 5-HT1A/5-HT2A, muscarinic M1, GABA-A a1, adrenergic a2A/b2, histamine H1, and the SERT/DAT transporters) from ChEMBL, reduce them to 41,271 unique receptor-ligand pairs, and combine 2048-bit Morgan fingerprints with embeddings from a genuine frozen ESM-2 650M checkpoint. Under Bemis-Murcko scaffold-disjoint splits, five-seed Pearson correlation reaches r = 0.50-0.80 for the ten data-rich receptors; random splits overstate performance by 0.10-0.21 in r, confirming that naive splits largely measure analogue recall; and a temporal split lowers performance further (shared-model r = 0.11-0.72). Three controls are decisive. First, the trained router remains near-uniform (gate entropy >= 93% of maximum) and never outperforms a frozen-uniform router, measuring router blindness rather than curing it. Second, cross-attention receptor conditioning improves the shared model only marginally and not significantly, and a wrong-pocket control that deliberately supplies wrong pocket residues matches it: the small gains do not come from pocket structure. Third, a Ridge regression on the fingerprints alone is competitive throughout (r = 0.39-0.83) and is the only model with signal on the low-resource receptor (r = 0.53 where the deep models collapse to r ~ 0.01). We conclude that, on measured data, expert routing and contrastive router re-anchoring are not the operative mechanism of cross-family affinity prediction, and that fingerprint baselines remain the bar such architectures must clear.

## Keywords

protein foundation models; ESM-2; binding affinity prediction; ChEMBL; Morgan fingerprints; scaffold-disjoint split; mixture-of-experts; machine learning benchmarking

## Author block (title page)

Md Mushfiqur Rahim
Govt. Azizul Haque College, Bogura, Bangladesh
Email: 20mahin2020@gmail.com
ORCID: 0009-0003-1021-685X

## Prior-publication note (be honest in the form)

This manuscript exists as a **preprint** on figshare (DOI: 10.6084/m9.figshare.35002837.v1). A preprint is not peer-reviewed publication, but if the IJHSR form asks "has this work been published or posted elsewhere?", answer honestly: **"Yes, posted as a preprint on figshare; not peer-reviewed or published in any journal."** Never tick "no" — IJHSR checks integrity and AI-use policies strictly.

## Supporting-agencies field (if asked)

Govt. Azizul Haque College, Bogura, Bangladesh
