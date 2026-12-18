# Nigeria Cultural Heritage Topic Modelling using BERTopic and LDA

Author: **Paul Akinpelu** (Burton, United Kingdom)

- Homepage: https://paulakinpelu.github.io/
- Google Scholar: https://scholar.google.com/citations?user=SHcDA0QAAAAJ&hl=en
- ORCID: https://orcid.org/0009-0007-4489-5642
- ResearchGate: https://www.researchgate.net/profile/Paul-Akinpelu
- Academia.edu: https://salford.academia.edu/PaulAkinpelu

## Overview

This project explores the cultural heritage of Nigeria through topic modelling using BERTopic and Latent Dirichlet Allocation (LDA). The dataset contains textual information about various aspects of Nigeria's cultural heritage.

## Related works — please cite the DOI versions

| Work | DOI |
|---|---|
| Preprint: Nigeria's cultural heritage using topic modelling | [10.5281/zenodo.24963699](https://doi.org/10.5281/zenodo.24963699) |
| Dataset: Nigeria Cultural Heritage Datasets | [10.5281/zenodo.24664669](https://doi.org/10.5281/zenodo.24664669) |

## Repository structure

| Path | Description |
|---|---|
| `Nigeria_Cultural_Heritage_Topic_Modelling.ipynb` | Main notebook: preprocessing, BERTopic and LDA modelling, evaluation |
| `requirements.txt` | Python dependencies |
| `CITATION.cff` | Citation metadata |
| `LICENSE` | MIT licence |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Nigeria_Cultural_Heritage_Topic_Modelling.ipynb
```

Then run the cells in order. The first run downloads the sentence-transformer model used by BERTopic, so it needs an internet connection.

## Results

| Item | Stated result |
|---|---|
| Methods | BERTopic and LDA |
| Evaluation metrics named in the notebook | Topic coherence, topic diversity, document-topic distribution |
| Quantitative results | _To be added — no metric values were stated in this README; none have been invented. Please supply the notebook outputs to populate this table and any figures._ |

## Citation

```bibtex
@misc{akinpelu2026nigeriaheritage,
  author = {Akinpelu, Paul},
  title = {Nigeria's cultural heritage using topic modelling},
  year = {2026},
  doi = {10.5281/zenodo.24963699},
  url = {https://doi.org/10.5281/zenodo.24963699}
}
@dataset{akinpelu2026nigeriadatasets,
  author = {Akinpelu, Paul},
  title = {Nigeria Cultural Heritage Datasets},
  publisher = {Zenodo},
  year = {2026},
  doi = {10.5281/zenodo.24664669},
  url = {https://doi.org/10.5281/zenodo.24664669}
}
```

## Licence

MIT — see `LICENSE`. The dataset on Zenodo is CC BY 4.0.

## Run in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Paulakinpelu/Nigeria-Cultural-Heritage-Topic-Modelling-using-BERTopic-LDA/blob/main/Nigeria_Cultural_Heritage_Topic_Modelling.ipynb)

This opens the latest notebook from the `main` branch on GitHub. In Colab, install the dependencies first with `!pip install -r https://raw.githubusercontent.com/Paulakinpelu/Nigeria-Cultural-Heritage-Topic-Modelling-using-BERTopic-LDA/main/requirements.txt` or clone the repository so the data paths resolve.
