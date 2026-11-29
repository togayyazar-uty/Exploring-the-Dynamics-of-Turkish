# The Dynamics of Semantic Change in Turkish



> Togay Yazar, Mucahid Kutlu, Fazli Can, and İsa Kerem Bayırlı. 2026. The Dynamics of Semantic Change in Turkish.
> *ACM Transactions on Asian and Low-Resource Language Information Processing.*

In this study, we measure the breadth of a word's semantic space by its normalized betweenness centrality (BC) in a PPMI graph. Comparing the BC time series of Turkish synonym pairs over nine decades (1930s–2010s) of the Turkronicles corpus, we observe the following results: as one word of a pair gains BC, its synonym tends to lose it; broadening and narrowing effects are smaller for adjectives than for nouns and verbs; Arabic-origin words lose BC over the decades while their Turkish, French and Persian synonyms gain it. This pattern reflects the impact of the Turkish Language Reform, through which newly introduced words came to
occupy the semantic space of their Arabic-origin counterparts.

## Contents

- `data/synonym_pairs.txt` --> synonym pairs
- `experiments.ipynb` --> code for the experiments
- `origin_means.ipynb` --> code for the mean betweenness centrality time series by origin
- `results/bc_pairs.csv` --> betweenness centrality time series of the synonym pairs
- `results/origin_means.csv` --> mean betweenness centrality time series

## Data

`experiments.ipynb` reads the decade-level resources released with the Turkronicles corpus
([Yazar, Kutlu, and Bayırlı 2025](https://doi.org/10.1007/s10579-025-09857-w);
[Zenodo](https://zenodo.org/records/15766757)). Download them and place them under `static_embeddings/`:

```
static_embeddings/
├── PPMI/{decade}.npz          # PPMI matrices
└── Vocabulary/{decade}.pkl    # row/column vocabulary of each matrix
```

where `{decade}` is 1930, 1940, …, 2010.

### Synonym pairs

`data/synonym_pairs.txt` has one pair per line, separated by spaces:

```
word1 word2 p1 p2 POS origin
```

- `word1`, `word2`: lemmas
- `p1`, `p2`: The code does not use these fields.
- `POS`: Part-of-speech tags `NOUN`, `ADJ`, `VERB`, `ADV`, `ADP`, `PRON`, `CCONJ`.
- `origin`: language of origin of `word1` and `word2`. The field is in the following format: `O1-O2` where `O1` and `O2` are the origins of the words `word1` and `word2`, respectively. The codes are `A` Arabic, `T` Turkish, `F` French, `P` Persian, `I` Italian, `G` Greek, `M` Mongolian.




