# Do animal-name embeddings encode biology, everyday usage, or both?

## Overview

*Does a model think a starfish is a fish?*

[Video Presentation](https://vimeo.com/1251451110?share=copy&fl=sv&fe=ci)

This project tests whether embeddings of animal names reflect biological relatedness, everyday (folk) usage, or both, and where they diverge from the NCBI taxonomic tree.

It builds a set of 120 animal names, of which 109 have a usable word2vec vector. Each animal is linked to its scientific name and NCBI lineage (names and ranks from Catalogue of Life via GBIF, lineages from NCBI Taxonomy) and to a hand-approved folk category (mammal, bug, sea creature, and so on). The set includes deliberately ambiguous cases, such as bat, whale, penguin and jellyfish, grouped by design into name mismatches (A), class or relatedness mismatches (B) and controls (C).

Two embedding models are compared on the 109 animals: word2vec (Google News, 300d) and BERT (bert-base-uncased, using sentences from each animal's Wikipedia article with taxonomic content removed). For each model, pairwise embedding distance is compared to taxonomic distance and to folk distance with Spearman correlations, Mantel and partial Mantel permutation tests, and a bootstrap over animals. The largest disagreements between embedding and tree, in both directions, are labeled and tested for which kinds of animals appear more often than chance.

Full tables, tests and examples are in [results.md](results.md); the code and charts are in [fetch_taxa.ipynb](fetch_taxa.ipynb).

### Key findings
- **Both structures are encoded.** Each model's distances correlate with taxonomic distance and with folk-category distance, and each correlation stays above zero after controlling for the other. The effects are real but weak (partial correlations 0.12 to 0.23).
- **Neither structure is measurably stronger.** The difference between taxonomy and folk is small and its bootstrap interval includes zero for both models.
- **BERT scores higher than word2vec** on the raw correlations (taxonomy 0.34 vs 0.22, folk 0.30 vs 0.20). After controlling for the other structure, the gap is not distinguishable from zero.
- **Disagreements follow the study design.** BERT puts animals with misleading names close together (flying fox, catbird, seahorse) and separates true relatives that everyday descriptions treat differently (aardvark, hippopotamus, axolotl). word2vec's mismatches are generic everyday words and words whose main meaning is not the animal (mole, bat). Only two of 24 enrichment tests survive a strict multiple-test correction, so most of this is suggestive.

### What the code does
- **Animals and labels:** 120 curated terms, 109 usable in word2vec. Names and ranks from Catalogue of Life (via GBIF), lineages from NCBI Taxonomy. Folk categories were pre-filled by rules and approved by hand. Groups A, B and C follow the design: name mismatches, class or relatedness mismatches, and controls.
- **Distances:** taxonomic distance is tree path length in the NCBI tree; folk distance is 0 for the same hand-labeled category and 1 otherwise; embedding distance is cosine.
- **BERT contexts:** up to 40 sentences per animal from its Wikipedia article, with taxonomy sections, rank vocabulary and Latin names removed.
- **Tests:** Spearman correlation, Mantel and partial Mantel permutation tests, and a bootstrap over animals for confidence intervals and model comparisons.
- **Disagreements:** the 40 largest rank gaps in each direction for each model, labeled by group, mismatch type and the last common ancestor in the tree, with a permutation test for which kinds of animals appear more than chance.

### Limits
109 animals; word2vec has one context-free vector per name; the Wikipedia filter removes formal taxonomy but not everyday category words; folk distance is binary while taxonomic distance is graded, so their correlations are not strictly comparable in size; the disagreement results depend on the cutoff of 40 pairs per direction.

### Not done yet
- The 160 labeled disagreement pairs in `data/disagreements_for_review.csv` are exported for hand review; the `likely_cause` and `notes` columns are blank until reviewed.
- Only word2vec and BERT are implemented. An LLM embedding model is not.

### Repository
- `fetch_taxa.ipynb`: the full pipeline, from name lookup to all results.
- `results.md`: results and methods in detail.
- `data/`: input animal list, label and taxonomy tables, cached Wikipedia text (`wiki_pages.json`), NCBI ranks (`ncbi_ranks.json`), BERT vectors (`bert_vectors.npz`), and the disagreement review sheet.
- `figures/`: the key plots (taxonomy heatmap, embedding-vs-taxonomy scatter plots, bootstrap intervals, tree level of disagreements), saved by the notebook.
- `requirements.txt`: Python packages.

To run: `pip install -r requirements.txt`, then run `fetch_taxa.ipynb` from the project folder. The cache files in `data/` let a re-run skip the Wikipedia and NCBI requests and BERT; delete a file to recompute it. The first run downloads the word2vec vectors (about 1.6 GB) and bert-base-uncased (about 440 MB).

### AI attribution

Claude (Anthropic), used through Claude Code and Claude on the web, supported the code writing and documentation. The research design and the decisions about it are the author's.

**AI-supported (code writing, debugging, drafting):**
- Notebook code for the name-lookup pipeline (GBIF and NCBI queries, selection rule, overrides), the word2vec coverage check, the taxonomy distance matrix and its plots.
- The evaluation code: folk distance, Mantel and partial Mantel tests, the bootstrap over animals, and the disagreement analysis (labeling, tree-level summary, permutation tests).
- The BERT pipeline: Wikipedia retrieval, removal of taxonomic content, sentence selection, wordpiece averaging, and result caching.
- Debugging, `requirements.txt`, the `data/` folder reorganization, and first drafts of `README.md` and `results.md`.
- Rule-based pre-filling of the folk category labels; every row was then reviewed and approved by hand.

**Decisions made by the author:**
- The research question and the choice to compare taxonomic relatedness against folk usage.
- The animal list and its design: the A/B/C groups of name mismatches, class or relatedness mismatches and controls, and the ambiguous cases.
- The reference sources (Catalogue of Life, NCBI Taxonomy), tree path length as the taxonomic distance, and binary shared-category folk distance.
- The hand-approved folk categories and the corrections to species that were matched wrongly.
- The scope: which models were run, dropping the triplet test, keeping 40 sentences per animal, and using the 109 animals with a word2vec vector.
- Which results to report and how to interpret them, including the hand review of disagreements.
