# 🎬 Movie Recommender

![Python](https://img.shields.io/badge/Python-306998?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-974008?logo=jupyter&logoColor=white)

[Example](#top-matches) · [Architecture](#how-a-rating-becomes-a-recommendation) · [Setup](#run-locally) · [Trade-offs](#trade-offs)

## Project overview

Which films do viewers rate similarly to *Star Wars* or *Liar Liar*? This [Jupyter notebook](./Recommender%20Systems%20with%20Python.ipynb) compares how the same viewers scored different movies using **item-based collaborative filtering**.

## Results and demonstration

### Top matches

The notebook's saved results show the three strongest matches for each film after excluding the film itself. Scores are Pearson correlations rounded to three decimals.

| Rank | Star Wars (1977) | Score | Liar Liar (1997) | Score |
| ---: | --- | ---: | --- | ---: |
| 1 | The Empire Strikes Back | 0.748 | Batman Forever | 0.517 |
| 2 | Return of the Jedi | 0.673 | The Mask | 0.485 |
| 3 | Raiders of the Lost Ark | 0.536 | Down Periscope | 0.473 |

### Try another movie

After running the notebook, add a cell and replace the title below with any exact title from `moviemat.columns`. This example excludes the selected film and displays the number of viewers who rated both titles.

```python
title = "Star Wars (1977)"
scores = moviemat.corrwith(moviemat[title])
shared = moviemat.loc[moviemat[title].notna()].count()
matches = ratings.join(scores.rename("correlation")).join(shared.rename("shared_viewers"))
matches.drop(index=title).loc[lambda df: df["num of ratings"] > 100].nlargest(5, "correlation")
```

Compare the top five with and without a minimum of 50 shared viewers. Which matches depend on a small overlap?

## System architecture

#### How a rating becomes a recommendation

```mermaid
flowchart TD
    A["Viewer ratings · u.data"] --> C["Join on movie ID"]
    B["Movie_Id_Titles"] --> C
    C --> D["Count ratings per title"]
    C --> E["Build a viewer × title matrix"]
    E --> F["Correlate each title with the selected film"]
    D --> G["Keep titles with over 100 ratings"]
    F --> G
    G --> H["Rank by correlation"]
    style H fill:#116454,color:#fff,stroke:#116454
```

**Why filter by popularity?** A few shared ratings can produce a perfect correlation by chance. The notebook plots the distribution of rating counts and uses a cutoff of 100. That cutoff applies to each title's total ratings. Two popular films can still have very few reviewers in common.

## Technology stack

### Tech stack flow

![MovieLens files to pandas to Pearson correlation to Jupyter](docs/tech-stack-flow.svg)

## Getting started

### Run locally

Both data files are included. From a terminal with Python 3 installed, run the following commands on macOS or Linux.

```bash
git clone https://github.com/ShubhamGupta19/Movie-Recommender-System.git
cd Movie-Recommender-System
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas matplotlib seaborn
jupyter lab "Recommender Systems with Python.ipynb"
```

On Windows, create the environment with `py -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`. In JupyterLab, run all cells from the top.

## Testing

### Validation

Check shared viewer counts alongside Pearson correlation. A title can have many ratings overall while sharing few viewers with the selected title.

## Limitations and future enhancements

### Trade-offs

The notebook uses viewer overlap and rating correlation. A high score from a small overlap deserves less confidence. The example below shows how to inspect that overlap.
