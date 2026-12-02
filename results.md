# Results

109 animals (120 curated terms; the 11 with no usable word2vec token are excluded from every analysis so both models see the same animals), 5,886 animal pairs. A high-level summary is in [README.md](README.md). The charts are in `figures/` and are produced by `fetch_taxa.ipynb`.

## 1. Data and pre-processing

**Animal list.** 120 curated terms (`embed_term`, the everyday name the models see), each resolved through a more specific `lookup_name` (e.g. "jellyfish" is looked up as "moon jellyfish"). Each term carries a `group` and a `mismatch_type` that follow the study design: group A (30 of the 109 terms used) are `name` mismatches, where the name suggests a different category; group B (40) are `class` (17) and `relatedness` (23) mismatches, where everyday category and biology disagree; group C (39) are controls (`control` 32, `control-name` 7). Each term also has a `name_encoded` flag (does the name itself suggest a different category, e.g. "seahorse") and a hand-approved `folk_category` (10 categories, e.g. mammal, bug, sea creature).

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

**Word2vec coverage.** 109 of the 120 terms have a usable vector: 89 single tokens and 20 phrase tokens (e.g. `flying_foxes`). The other 11 are excluded: 8 have no single token (electric eel, slow worm, pill bug, velvet ant, flying lemur, sea hare, glass snake, sea wasp), mudpuppy and sea dragon only exist as non-animal proper nouns, and black bear has no animal token. Word vectors are not averaged for multiword terms, because averaging would build the compound's meaning out of unrelated words.

**BERT contexts.** For each of the same 109 animals, sentences come from the animal's English Wikipedia article (public MediaWiki API, no key).
- Whole sections about taxonomy, classification, evolution, species lists, etymology and references are removed, as are sentences that use formal rank vocabulary (genus, family, order, class, clade, taxon, and similar), any rank name or genus from the project's own taxonomy table, and parenthesised Latin binomials.
- Up to 40 sentences per animal are kept (median 40).
- When fewer than 8 sentences mention the exact name, the article's own title (e.g. "sengi" for elephant shrew) or a listed alias is accepted and swapped for the animal's `embed_term`; 11 animals needed this.
- Six animals use a hand-picked article title because the plain name is a disambiguation page (mole, bearcat, civet cat, robin, fruit fly, stink bug), and catbird uses the gray catbird article.
- Each sentence is encoded with bert-base-uncased. The last-layer vectors of the wordpieces that make up the animal's name are averaged within the sentence, then averaged across the animal's sentences to give one vector per animal.

## 2. Distances and tests

- **Taxonomic distance:** tree path length between two animals' NCBI lineages (steps from each animal up to their last common ancestor, summed). Range over the 109 animals: 4 to 62, median 30.
- **Folk distance:** 0 if two animals share a `folk_category`, 1 otherwise.
- **Embedding distance:** cosine distance between animal vectors.
- **Mantel tests:** Spearman correlation over all 5,886 pairs. Pairs share animals and are not independent, so significance comes from permutation tests that shuffle the animal labels of the embedding matrix (2,000 permutations; the smallest possible p is about 0.0005). Partial Mantel tests use partial Spearman correlation.
- **Bootstrap over animals:** 1,000 resamples of the 109 animals with 95% percentile intervals. Pairs made of two copies of the same animal are dropped, and both models use the same resamples so differences between models are paired.
- **Taxonomy distances** for the 109 animals, ordered by phylum, class and order (dark is close):

![Taxonomic distance heatmap](figures/taxonomy_distance_heatmap.png)

- **Disagreements:** each pair gets a rank gap (embedding-distance rank minus tree-distance rank). For each model, the 40 pairs with the largest gap in each direction are exported to `data/disagreements_for_review.csv`, labeled with each animal's group, mismatch type, folk category and `name_encoded`, and the pair's last common ancestor in the NCBI tree.

## 3. Correlations with taxonomy and folk usage

Taxonomic and folk distance are themselves correlated (rho = 0.47), so part of each signal is shared. Spearman rho; Mantel p-values are below 0.002 for every test (word2vec 0.0005, 0.0005, 0.0015, 0.0005; BERT all 0.0005, in the order of the first four rows below). Brackets are 95% bootstrap intervals.

| Quantity | word2vec | BERT | BERT minus word2vec |
|---|---|---|---|
| embedding ~ taxonomy | 0.22 [0.13, 0.30] | 0.34 [0.24, 0.43] | +0.12 [0.02, 0.23] |
| embedding ~ folk | 0.20 [0.13, 0.27] | 0.30 [0.23, 0.39] | +0.10 [0.00, 0.21] |
| embedding ~ taxonomy, controlling for folk | 0.14 [0.04, 0.23] | 0.23 [0.14, 0.32] | +0.09 [-0.01, 0.19] |
| embedding ~ folk, controlling for taxonomy | 0.12 [0.02, 0.20] | 0.18 [0.10, 0.25] | +0.06 [-0.04, 0.16] |
| taxonomy minus folk (partial) | 0.03 [-0.15, 0.19] | 0.05 [-0.08, 0.19] | not computed |

![Partial correlations with bootstrap intervals](figures/bootstrap_partial_correlations.png)

Each pair of animals, word2vec and BERT distance against tree distance, with the mean at each tree distance:

![word2vec vs taxonomy](figures/scatter_word2vec.png)
![BERT vs taxonomy](figures/scatter_bert.png)

**Reading the table.**
- **Both structures are encoded.** Every partial correlation is above zero and its interval excludes zero. The effects are weak.
- **Neither is measurably stronger.** The taxonomy-minus-folk intervals include zero for both models.
- **BERT beats word2vec on the raw correlations**, but after controlling for the other structure the gap's interval includes zero, so the BERT advantage is suggestive rather than established.

## 4. Disagreements

**Examples** (largest rank gaps).

| Model | Close in the embedding, far in the tree | Far in the embedding, close in the tree |
|---|---|---|
| word2vec | squirrel / housefly, robin / wasp, prairie dog / beetle, hyrax / fruit fly | mole / horse, bat / lion, orca / mole, bat / pig |
| BERT | flying fox / housefly, catbird / housefly, tree shrew / housefly, crayfish / seahorse | axolotl / frog, aardvark / pig, dolphin / hippopotamus, aardvark / rabbit |

word2vec's second column is likely polysemy: the dominant meaning of "mole" or "bat" in the corpus is not the animal.

**Which kinds of animals appear among the top 40 pairs.** Share of the top 40 pairs that include at least one animal of the type, observed / expected by chance (permutation, 5,000 shuffles of the tag across animals; p in brackets). "Close-far" means close in the embedding and far in the tree; "far-close" is the reverse.

| Tag (animals) | word2vec close-far | word2vec far-close | BERT close-far | BERT far-close |
|---|---|---|---|---|
| group A, name mismatch (30) | .40 / .48 (p .61) | .35 / .47 (p .68) | .80 / .47 (p .023) | **.02 / .47 (p .006)** |
| group B, class or relatedness (40) | **.08 / .60 (p .0002)** | .92 / .61 (p .12) | **.18 / .60 (p .003)** | .95 / .60 (p .027) |
| group C, control (39) | .92 / .59 (p .010) | .42 / .59 (p .49) | .70 / .59 (p .51) | .82 / .59 (p .22) |
| mismatch: class (17) | .02 / .29 (p .035) | .62 / .29 (p .086) | .10 / .29 (p .22) | .30 / .29 (p 1.0) |
| mismatch: relatedness (23) | .05 / .38 (p .011) | .45 / .38 (p .81) | .08 / .38 (p .039) | .80 / .38 (p .020) |
| name_encoded = yes (32) | .40 / .50 (p .48) | .35 / .50 (p .55) | .80 / .51 (p .049) | **.02 / .50 (p .0008)** |

- **Bold** marks p < 0.01. The 24 tests are not corrected for multiple comparisons; only p < 0.002 would survive a strict correction, which is word2vec group B (close-far) and BERT `name_encoded = yes` (far-close). Treat the rest as suggestive.
- **BERT follows misleading names.** Group A is over-represented among its close-in-embedding, far-in-tree pairs and almost absent among its far-in-embedding, close-in-tree pairs.
- **BERT misses relatives that usage separates.** Group B and `relatedness` animals are over-represented among its far-in-embedding, close-in-tree pairs.
- **word2vec's close-in-embedding, far-in-tree pairs are mostly group C controls**, generic everyday words, and rarely group B.

**Level of the tree.** Share of pairs whose last common ancestor is at each level (all pairs, and the top 40 far-in-embedding, close-in-tree pairs).

| Level of last common ancestor | All pairs | word2vec | BERT |
|---|---|---|---|
| unranked clade | 87% | 30% | 60% |
| superorder | 3% | 65% | 20% |
| order and suborder | 1% | 2% | 13% |
| class and superclass | 2% | 2% | 7% |

![Level of last common ancestor](figures/disagreements_tree_level.png)

- Pairs that are close in the embedding but far in the tree meet near the root: almost all at Bilateria (for example a vertebrate paired with an insect or mollusc), with a few protostome pairs. That is expected for pairs that are far apart in the tree.
- Pairs that are far in the embedding but close in the tree sit within mammals: word2vec's mostly meet at Laurasiatheria (26 of 40), BERT's at Eutheria (18 of 40), with some at orders and suborders.
- NCBI labels 87% of all pairs' last common ancestors as unranked clades, so level names such as order or family say little. The ancestor's name is more informative.

## 5. Sensitivity to the number of sentences

BERT correlations when each animal uses a random subset of its 40 sentences (mean of 5 draws):

| Sentences per animal | embedding ~ taxonomy | embedding ~ folk | Agreement with the full 40 |
|---|---|---|---|
| 3 | 0.275 | 0.260 | 0.86 |
| 5 | 0.306 | 0.283 | 0.92 |
| 10 | 0.322 | 0.296 | 0.975 |
| 20 | 0.334 | 0.302 | 0.992 |
| 40 | 0.336 | 0.304 | 1.000 |

The analysis uses 40; 20 would reproduce the results to within 0.002.

## 6. Limits

- 109 animals; effects this size need intervals, and the intervals are wide.
- word2vec has one context-free vector per name, so polysemous words (mole, bat) are dominated by their other senses.
- The Wikipedia filter removes formal taxonomy but not everyday category words; about 7% of kept sentences still mention words like mammal, insect or fish, which are also folk labels.
- A few animals have only 10 to 17 context sentences (toad, polecat, sea squirt).
- Folk distance is binary with many ties while taxonomic distance is graded, so correlations with the two are not strictly comparable in size.
- The disagreement results depend on the cutoff of 40 pairs per direction.

## 7. Remaining work

- Review the 160 pairs in `data/disagreements_for_review.csv` and record a likely cause.
- Evaluate an LLM embedding model with the same tests.

## Appendix: early pipeline test (interim report)

### Results from GBIF and NCIB test on edge case names:   

| Index| common name | scientific name | phylum | class |
| --- | --- | --- | --- | --- |
| 0 | bottlenose dolphin   |    Tursiops truncatus   |    Chordata  |  Mammalia  | 
| 1  |        jellyfish    |  Sanderia malayensis     |  Cnidaria   | Scyphozoa   |
| 2  |             koala  | Phascolarctos cinereus    |   Chordata   | Mammalia   |
| 3  |          starfish | Acodontaster conspicuus  | Echinodermata  | Asteroidea   |
| 4  |               cow  |             Bos taurus    |   Chordata   |  Mammalia   |

|      Index |     order        |   family | ncbi_tax_id  |
|--- | --- | --- | --- |
| 0 |       Cetacea |     Delphinidae  |       9739 |   
| 1 | Semaeostomeae |     Pelagiidae   |    128131  | 
| 2 | Diprotodontia | Phascolarctidae  |      38626 |  
| 3 |           NaN |  Odontasteridae  |     331078 |  
| 4 |  Artiodactyla |         Bovidae  |       9913 |  


| Index  | ncbi_parents | needs_review |
| --- | --- | --- |
| 0 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |
| 1 | 1;131567;2759;33154;33208;**6072;6073**;6142;6143;...    |     False  |
| 2 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |
| 3 | 1;131567;2759;33154;33208;6072;33213;33511;758...    |      True  |
| 4 | 1;131567;2759;33154;33208;6072;33213;33511;771...    |     False  |

|    | vernacular_name    | scientific_name         | phylum        | class      | order         | family          |   ncbi_tax_id | ncbi_parents                                                                                                                                                             | needs_review   |
|---:|:-------------------|:------------------------|:--------------|:-----------|:--------------|:----------------|--------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------|
|  0 | bottlenose dolphin | Tursiops truncatus      | Chordata      | Mammalia   | Cetacea       | Delphinidae     |          9739 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9347;1437010;314145;91561;2653789;9721;9722;9726;9738 | False          |
|  1 | jellyfish          | Sanderia malayensis     | Cnidaria      | Scyphozoa  | Semaeostomeae | Pelagiidae      |        128131 | 1;131567;2759;33154;33208;6072;6073;6142;6143;6146;128130                                                                                                                | False          |
|  2 | koala              | Phascolarctos cinereus  | Chordata      | Mammalia   | Diprotodontia | Phascolarctidae |         38626 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9263;38609;38624;38625                                | False          |
|  3 | starfish           | Acodontaster conspicuus | Echinodermata | Asteroidea | nan           | Odontasteridae  |        331078 | 1;131567;2759;33154;33208;6072;33213;33511;7586;133551;7587;7588;41243;41166;315489;331077                                                                               | True           |
|  4 | cow                | Bos taurus              | Chordata      | Mammalia   | Artiodactyla  | Bovidae         |          9913 | 1;131567;2759;33154;33208;6072;33213;33511;7711;89593;7742;7776;117570;117571;8287;1338369;32523;32524;40674;32525;9347;1437010;314145;91561;9845;35500;9895;27592;9903  | False          |