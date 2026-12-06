# Social Network Analysis of the GitHub Developer Network

Final project for **Introduction to Social Networks** (Faculty of Computers and Data Science, Alexandria University).

We analyse a real social network of GitHub developers in two parts:

- **Part A (Network analysis):** measure the structure of the network (degrees, connectivity, clustering, paths, centrality, communities).
- **Part B (Machine learning):** predict whether a developer is a **web developer** or a **machine-learning (ML) developer**, and measure how much the network features improve the prediction (**before SNA vs. after SNA**).

## Dataset

**GitHub Social Network** from the Stanford SNAP collection (musae-github): <https://snap.stanford.edu/data/github-social.html>

| Item          | Value                                                                     |
| ------------- | ------------------------------------------------------------------------- |
| Nodes         | 37,700 GitHub developers                                                  |
| Edges         | 289,003 mutual follower relationships                                     |
| Type          | Undirected, unweighted                                                    |
| Node features | 4,005 profile features (location, starred repositories, employer, e-mail) |
| Label         | Web developer (0) or ML developer (1): 74.2% / 25.8%                      |

Dataset reference: B. Rozemberczki, C. Allen, R. Sarkar, _Multi-scale Attributed Node Embedding_ (2019).

## Repository structure

```
Social-Network-Analysis-Project/
├── 01_SNA.ipynb        # part A 
├── 02_ML.ipynb         # part B
├── raw/                # original dataset files
│   ├── musae_git_edges.csv
│   ├── musae_git_target.csv
│   └── musae_git_features.json
├── processed/          # features created by the notebook
│   └── SNA_features_target.csv
├── results/            # saved tables and plots
├── Project Report musae_github.docx         # report
└── README.md
```

## Part A: Network analysis (summary)

| Measure                        | Result                            |
| ------------------------------ | --------------------------------- |
| Average degree                 | 15.33 (median 6, max 9,458)       |
| Density                        | 0.0004 (very sparse)              |
| Connectivity                   | Connected, 1 component            |
| Average clustering coefficient | 0.1675                            |
| Transitivity                   | 0.0124                            |
| Average shortest path          | 3.25                              |
| Diameter                       | about 11 (approximation)          |
| Communities (Louvain)          | 37 communities, modularity 0.4488 |

The notebook also computes four centrality measures (degree, betweenness, closeness, PageRank) and tests whether the degree distribution is heavy-tailed and whether the network is small-world.

**Main findings:** most developers have few connections while a few hubs have thousands. The network is small-world and has clear community structure.

## Part B: Machine learning (summary)

**Task:** node classification (input: a developer, output: web or ML).

| Feature set | Features                                                                                                    |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| Before SNA  | 4,005 profile features only                                                                                 |
| After SNA   | profile features + degree, betweenness, closeness, PageRank, clustering coefficient, community ID (one-hot) |

**Model:** Logistic Regression, chosen over Random Forest by 3-fold cross-validation on the training set (ROC-AUC 0.8946 vs. 0.8939), because it is faster, simpler, and works well with thousands of sparse features. The same model and the same stratified 80/20 train/test split are used for both feature sets.

**Results on the test set:**

| Metric    | Before SNA | After SNA |
| --------- | ---------- | --------- |
| Accuracy  | 0.8218     | 0.8248    |
| Precision | 0.6296     | 0.6353    |
| Recall    | 0.7531     | 0.7556    |
| F1        | 0.6858     | 0.6903    |
| ROC-AUC   | 0.8830     | 0.8879    |

A model using only the network features reaches a ROC-AUC of 0.832.

**Insights:**

- Adding network features gives a small but consistent improvement (5-fold cross-validation: mean ROC-AUC gain 0.0034 ± 0.0007).
- Network features are about 1% of all features but carry 21.3% of the feature importance. The most useful ones are the community indicators, closeness and PageRank.
- Developers tend to connect with developers who have the same role. For example, community 2 is 70.5% ML developers and community 7 only 5.9%, against 25.8% in the whole network.
- The improvement is small because the profile features already contain most of the information, and the network overlaps with them.

Plots (ROC curves, confusion matrices, feature importance) are saved in `results/`.

## How to run

1. Clone the repository and open the folder:
   ```
   git clone https://github.com/LM-74/Social-Network-Analysis-Project.git
   cd Social-Network-Analysis-Project
   ```
2. Install the requirements (Python 3.10+ recommended):
   ```
   pip install pandas numpy scipy networkx scikit-learn matplotlib powerlaw python-igraph jupyter
   ```
3. Open `01_SNA.ipynb` and `02_SNA.ipynb` from the **repository root** and run the cells from top to bottom. The paths (`raw/`, `processed/`, `results/`) are relative to the root.

**Notes**

- Betweenness and closeness centrality on 37,700 nodes are slow. If the file `processed/SNA_features_target.csv` already exists, Part B can run without recomputing them.
- Run the cells in order. Later cells use variables created by earlier ones.

## Team

| Member                          | ID       |
| ------------------------------- | -------- |
| Loay Mohamed Khaled             | 23012117 |
| Abdelmalek Mamdouh Mohamed      | 23011357 |
| Ahmed Helmy Mohamed             | 23012028 |
| Mohamed Mohamed Gaber Hassanein | 23011488 |
| Abdelhamid Ahmed Abdelhamid     | 23011308 |
| Aly Ahmed Aly Mobarak           | 23012067 |
| Omar Khaled Mohamed             | 23011374 |
| Omar Amir Abdelrahman           | 23011373 |
| Zeyad Mohamed Arafa             | 23011275 |
| Abdelrahman Mohamed Saad        | 23011327 |

## License and data

The dataset belongs to its original authors (see the dataset link above). This repository is for educational use.
