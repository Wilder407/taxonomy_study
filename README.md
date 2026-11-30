### Proposal

This project investigates whether embeddings of animal names encode biological relatedness, everyday (folk) usage, or both, and where they systematically diverge from the real taxonomic tree. I will embed a set of roughly 300 to 500 animals, spanning mammals, birds, reptiles, amphibians, fish, and invertebrates, using three model families: static embeddings (GloVe or word2vec), a BERT-style encoder, and an LLM embedding model. Taxonomic distance between animals will come from a standard taxonomy (NCBI Taxonomy or Catalogue of Life), and folk groupings (such as “sea creature,” “pet,” “farm animal,” and “bug”) will come from hand-labeled categories, with attention to deliberately ambiguous cases like whales, bats, penguins, and jellyfish.
For each model, I will measure the Spearman correlation between pairwise embedding distance and taxonomic distance, and run a triplet test (is A closer to B than to C, when the tree gives a clear answer?). Because pairwise comparisons share animals and are not independent, I will assess the correlations with Mantel permutation tests and estimate triplet accuracy with a bootstrap over animals. Folk distance will be defined by shared category membership, and partial Mantel tests will separate the contributions of taxonomic and folk structure. A subset of conflict triplets, where the tree and folk categories disagree, will directly test which structure each model favors. Finally, I will analyze the largest disagreements, pairs that are close in embedding space but far in the tree and the reverse, and categorize them by likely cause (habitat, behavior, size, or cultural role).

### Interim Report

#### 1. Summary
This project asks whether embeddings of animal names encode biological relatedness, everyday (folk) usage, or both, and where they diverge from the real taxonomic tree. For each model, I compute pairwise cosine distances between animal-name embeddings and compare them to two reference distances: taxonomic distance from the NCBI tree and folk distance from hand-labeled categories. Spearman correlations are tested with Mantel permutation tests (Mantel, 1967), and partial Mantel tests (Kriegeskorte et al., 2008) separate the contribution of taxonomy from folk usage. So far, two models are evaluated: word2vec (Google News, 300d) and BERT (bert-base-uncased, with contexts from Wikipedia). An LLM embedding model is still to come.

#### 2. Data
**Animal list.** 120 curated terms (`embed_term`, the everyday name the models see), each resolved through a more specific `lookup_name` (e.g. "jellyfish" is looked up as "moon jellyfish"). Each term carries a `group` (A/B/C), a `mismatch_type` (control, control-name, name, relatedness, class), a `name_encoded` flag (does the name itself suggest a different category, e.g. "seahorse"), and a hand-approved `folk_category` (10 categories, e.g. mammal, bug, sea creature).

**Taxonomy sources.**
- Names and ranks (phylum, class, order, family): Catalogue of Life release COL26.10 XR (2026-10-16), DOI 10.48580/dgzlf, via the GBIF Taxon API v2 (checklist key 7ddf754f-d193-4cc9-b351-99906754a03b). COL is used because NCBI states it is not an authority on nomenclature or classification, and mixing rank labels across sources would make them inconsistent.
- Lineage: NCBI Taxonomy (Datasets API v2), using the `parents` list, looked up by the COL scientific name. NCBI's tree has unranked clades between the standard ranks, which gives finer resolution for distances.

**Pre-processing.**
- Common name to species goes through COL, not NCBI, because NCBI only matches its single curated common name ("bottlenose dolphin" failed).
- Search is vernacular-only (`searchContent=VERNACULAR`); without it the top hit for "bottlenose dolphin" was a snail named *Succinea dolphin*.
- Selection rule: accepted Animalia species with an exact English vernacular match. One match is confident; zero or several set `needs_review`.
- All flagged rows were reviewed by hand. The 9 that COL resolved to the wrong species (e.g. chicken matched a frog, bat matched an Australian bat) were corrected with a scientific-name override and re-queried, so every row has an NCBI ID and lineage (0 missing).
- Missing COL ranks are left blank, not filled from neighboring ranks.
- Folk labels (`folk_category`, `name_encoded`) were pre-filled with rule-based heuristics, then every row was approved by hand. The approved labels are the ground truth.

**Word2vec coverage.** 109 of the 120 terms have a usable vector: 89 single tokens and 20 phrase tokens (e.g. `flying_foxes`). The other 11 are excluded: 8 have no single token (electric eel, slow worm, pill bug, velvet ant, flying lemur, sea hare, glass snake, sea wasp), mudpuppy and sea dragon only exist as non-animal proper nouns, and black bear has no animal token. I did not average word vectors for multiword terms, because averaging would build the compound's meaning out of unrelated words.

#### 3. Approach
- **Taxonomic distance:** tree path length between two animals' NCBI lineages (steps from each animal up to their last common ancestor, summed). Range over the 109 animals: 4 to 62, median 30.
- **Folk distance:** 0 if two animals share a `folk_category`, 1 otherwise.
- **Embedding distance:** cosine distance between word vectors.
- **Tests:** Spearman correlation over all 5,886 animal pairs. Pairs share animals and are not independent, so significance comes from Mantel permutation tests (2,000 permutations of the animal labels; the smallest possible p is about 0.0005). Partial Mantel tests use partial Spearman correlation.
- **BERT contexts:** for each of the same 109 animals, sentences come from the animal's English Wikipedia article (public MediaWiki API, no key). Whole sections about taxonomy, classification, evolution, species lists, etymology and references are removed, as are sentences that use formal rank vocabulary (genus, family, order, class, clade, taxon, and similar), any rank name or genus from the project's own taxonomy table, and parenthesised Latin binomials. Up to 40 sentences per animal are kept (median 40). When fewer than 8 sentences mention the exact name, the article's own title (e.g. "sengi" for elephant shrew) or a listed alias is accepted and swapped for the animal's `embed_term`; 11 animals needed this. Six animals use a hand-picked article title because the plain name is a disambiguation page (mole, bearcat, civet cat, robin, fruit fly, stink bug) and catbird uses the gray catbird article. Each sentence is encoded with bert-base-uncased; the last-layer vectors of the wordpieces that make up the animal's name are averaged within the sentence, then averaged across the animal's sentences to give one vector per animal. Cosine distance is then computed as for word2vec.
- **Disagreements:** pairs are ranked by embedding distance and by tree distance. The largest rank gaps in each direction are listed and tagged with `mismatch_type` and `name_encoded`.
- **Libraries:** requests, pandas, numpy, gensim, scipy, matplotlib; transformers/torch for BERT.
- **Changes since proposal:** lineage distance now comes from the NCBI tree; matches are restricted to animals; Mantel and partial Mantel tests were added to strengthen the analysis beyond Spearman alone; the triplet test and bootstrap were dropped from scope.

#### 4. Results so far (109 animals, 5,886 pairs)

Spearman rho between embedding distance and the reference distance; all Mantel p-values are at or near the minimum possible (about 0.0005 to 0.0015).

| Test | word2vec | BERT |
|---|---|---|
| embedding ~ taxonomy | 0.22 | 0.34 |
| embedding ~ folk | 0.20 | 0.30 |
| embedding ~ taxonomy, controlling for folk | 0.14 | 0.23 |
| embedding ~ folk, controlling for taxonomy | 0.12 | 0.18 |

Taxonomic and folk distance are themselves correlated (rho = 0.47), so part of each signal is shared.

- Both models encode both structures: each remains significant after controlling for the other. BERT with Wikipedia contexts tracks both more strongly than word2vec.
- In both models taxonomy is slightly stronger than folk usage, but the difference is small, so I do not claim either model favors one.
- **Bootstrap over animals** (1,000 resamples, 95% percentile intervals; pairs of two copies of the same animal are dropped, and both models use the same resamples so model differences are paired):
  - The partial correlations are all above zero: word2vec taxonomy given folk 0.14 [0.04, 0.23] and folk given taxonomy 0.12 [0.02, 0.20]; BERT 0.23 [0.14, 0.32] and 0.18 [0.10, 0.25].
  - The taxonomy-minus-folk difference is small and its interval includes zero for both models (word2vec 0.03 [-0.15, 0.19], BERT 0.05 [-0.08, 0.19]). Neither model measurably favors taxonomy over folk usage in this sample.
  - BERT is higher than word2vec on the raw correlations (taxonomy +0.12 [0.02, 0.23], folk +0.10 [0.00, 0.21]). After controlling for the other structure the gap shrinks and its interval includes zero (+0.09 [-0.01, 0.19] and +0.06 [-0.04, 0.16]), so the BERT advantage is suggestive rather than established.
- **word2vec, close in the embedding and far in the tree:** mostly generic everyday animal words such as squirrel / housefly, robin / wasp and prairie dog / beetle, mainly `control` animals.
- **word2vec, far in the embedding and close in the tree:** dominated by mole and bat paired with other mammals (mole / horse, bat / lion). Likely cause is polysemy: the dominant meaning of "mole" or "bat" in the corpus is not the animal.
- **BERT, close in the embedding and far in the tree:** almost all pairs involve `name_encoded = yes` animals, such as flying fox, catbird, tree shrew, crayfish / seahorse and firefly. BERT groups animals whose names suggest a different category.
- **BERT, far in the embedding and close in the tree:** relatives that everyday descriptions treat very differently, such as aardvark, hippopotamus, axolotl and whale paired with their closest relatives, often `relatedness` and `class` mismatch types.
- Not yet categorized further by habitat, behavior, size, or cultural role.
- **Sensitivity to the number of sentences:** using 20 instead of 40 sentences per animal reproduces BERT's correlations to within 0.002 (taxonomy 0.334 vs 0.336); 10 sentences costs about 0.015. The analysis uses 40.

#### 5. Remaining work
- Evaluate an LLM embedding model with the same tests.
- Categorize the largest disagreements by likely cause, using `name_encoded` and `mismatch_type`.
- Note the limits: 109 animals; word2vec has one context-free vector per name and a polysemy effect for words like mole and bat; the Wikipedia filter removes formal taxonomy but not everyday category words (about 7% of kept sentences still mention words like mammal, insect or fish, which are also folk labels); a few animals have only 10 to 17 context sentences (toad, polecat, sea squirt).
