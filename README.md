# Homogenisation of Local Media in the US

Is local media in the US homogenised? This project looks for evidence of text reuse and semantic similarity between local newspaper outlets, using articles published in 2024.

**Author:** Fabricio Mougou

## Data

[3DLNews2](https://doi.org/10.1145/3627673.3679165) is a collection of US local news articles spanning 1995 to 2024. This project uses only local newspaper articles from 2024. After removing rows without content or a publication date, 58,202 unique articles across 48 states remained.

## Method

Each article is compared with articles from other outlets in the same state, published on the same day or up to 7 days later.

| Measure | Technique | Substantial | Partial |
|---|---|---|---|
| Text reuse | Word trigrams and Jaccard index | ≥ 0.451 | 0.06 to < 0.451 |
| Semantic similarity | `all-MiniLM-L6-v2` embeddings and cosine similarity | ≥ 0.8 | 0.5 to < 0.8 |

The results are visualised as outlet networks and heatmaps.

## Key results

Share of outlets and articles showing substantial overlap:

| Measure | Outlets | Articles |
|---|---|---|
| Text reuse | 884 (39.36%) | 7,261 (12.61%) |
| Semantic similarity | 1,028 (45.77%) | 7,166 (12.44%) |

The results suggest that a notable share of local outlets publish overlapping content, while most articles are still produced independently. Text reuse is judged the more concrete measure of homogenisation, except where semantic similarity is very close to 1.

<img width="1289" height="447" alt="image" src="https://github.com/user-attachments/assets/f88edecb-3af5-4559-93e1-a5b475123069" />

<img width="1289" height="447" alt="image" src="https://github.com/user-attachments/assets/022aa781-4be9-467d-8add-ab4cc1b97bb9" />

## Limitations

- The embedding model reads only the first 256 tokens of each article.
- Independent reporting on the same event can score as semantically similar.
- Publication dates are only precise to the day, so same-day pairs may be counted in both directions.
- The similarity thresholds involve subjective judgement.
- Formulaic content, such as obituaries, may inflate the apparent level of homogenisation.
