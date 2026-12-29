# 🎓 Uncovering Academic Profiles via Dimensionality Reduction

**By Adrija Kundu | 5th Semester, Computer Science and Engineering (CSE)**

## Introduction
Students are usually judged by a single average or a cut-off mark. That hides how their strengths differ between subjects. This project treats each student as a point in an 8-dimensional subject space and compresses it into 2 or 3 dimensions to reveal learning profiles.

## 🎯 Problem Statement
Given final grades in eight subjects, reduce the features to a low-dimensional representation using linear (PCA) and non-linear (t-SNE, UMAP) methods, interpret the result, identify student archetypes and suggest targeted academic support. The task is unsupervised, so there is no target column.

## Objectives
- Understand how subjects relate to one another.
- Find how many dimensions are needed to keep 85-95% of the variance.
- Give each dimension a clear meaning.
- Group similar students and identify those who need help.
- Compare PCA, t-SNE and UMAP and choose the most useful one.

## 📊 Dataset
`student_grades_1.csv` has 100 students and 9 columns.

| Column | Description | Group |
|---|---|---|
| `student_id` | Unique identifier (not used in modelling) | ID |
| `math`, `science`, `cs` | Final grades | STEM |
| `english`, `history`, `spanish` | Final grades | Humanities |
| `band`, `physed` | Music and physical education grades | Activity |

## 🔄 Project Workflow
```mermaid
flowchart TD
    A[Load dataset] --> B[Inspection and cleaning]
    B --> C[Exploratory data analysis]
    C --> D[Z-score standardisation]
    D --> E[PCA]
    D --> F[K-Means archetypes]
    D --> G[t-SNE and UMAP]
    E --> H[Evaluation and comparison]
    F --> H
    G --> H
    H --> I[Insights and recommendations]
```

| Step | What is done | Why |
|---|---|---|
| 1. Load | Read the CSV with pandas | Start from the original data |
| 2. Clean | Check types, missing values, duplicates and score range | Make sure the data is reliable |
| 3. EDA | Distributions, skewness, violin and Q-Q plots, Pearson, Spearman and partial correlation, score bands, outliers, KMO and Bartlett tests | Understand patterns before modelling |
| 4. Feature engineering | STEM, humanities and activity averages | Help interpret results (not used as PCA input) |
| 5. Standardise | `StandardScaler` (mean 0, standard deviation 1) | Give every subject equal weight |
| 6. PCA | Scree plot, loadings, biplot, 2-D and 3-D projections | Capture and explain variance |
| 7. Validate PCA | Reconstruction error and 500 bootstrap resamples | Check information loss and stability |
| 8. Cluster | K-Means (k = 4), elbow, silhouette, comparison with hierarchical clustering | Build student archetypes |
| 9. t-SNE | Perplexity, learning-rate and random-seed tests | Study local neighbourhoods |
| 10. UMAP | Test `n_neighbors` = 5, 15, 30 | Second non-linear view |
| 11. Compare | Trustworthiness, continuity, neighbour preservation, silhouette | Choose the framework |
| 12. Act | Recommendations and a support watchlist | Turn analysis into action |

## Tools and Techniques
| Purpose | Tool |
|---|---|
| Language and environment | Python, Jupyter Notebook / Google Colab |
| Data handling | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| Statistics | scipy |
| Machine learning | scikit-learn (StandardScaler, PCA, TSNE, KMeans) |
| Manifold learning | umap-learn |

## 🔍 Summary of Findings

### Data exploration
- No missing values, duplicates, out-of-range scores or multivariate outliers.
- STEM marks average about 53 and are right-skewed; humanities average 61-66 with a wider spread.
- STEM subjects move together (r = 0.97-0.98), as do humanities (r = 0.96-0.97). Band and physed are linked (r = 0.80) but nearly unrelated to academics.
- 66 students have a STEM subject as their weakest.
- KMO = 0.83 and a significant Bartlett test show the data suits PCA.

### PCA
| Component | Variance | Cumulative | Meaning |
|---|---|---|---|
| PC1 | 65.2% | 65.2% | Overall academic aptitude |
| PC2 | 22.6% | 87.8% | Music and physical activity |
| PC3 | 8.2% | 96.0% | STEM (+) vs humanities (-) orientation |

The problem statement gives STEM vs humanities as an example for PC2. In this dataset it appears as PC3.

### Student archetypes
| Archetype | Students | Typical profile |
|---|---|---|
| All-Round High Performers | 9 | About 85-94 in academic subjects |
| Humanities-Leaning, Active | 21 | Humanities above STEM, highest band and PE |
| Humanities-Leaning, Less Active | 26 | Humanities above STEM, lowest band and PE |
| Needs Academic Support | 44 | About 42-48 in academic subjects |

The groups overlap (silhouette 0.35), so use them as advising guides, not fixed labels. There is no clear high-scoring STEM specialist group.

### Method comparison (2-D)
| Method | Trustworthiness | Continuity | 10-NN preservation | Silhouette |
|---|---|---|---|---|
| PCA | 0.975 | **0.987** | 0.749 | 0.434 |
| t-SNE | **0.982** | 0.984 | **0.768** | 0.486 |
| UMAP | 0.976 | 0.977 | 0.735 | **0.515** |

**Chosen framework:** PCA for reporting, because its axes can be explained and new students can be scored. t-SNE and UMAP are used as supporting visual checks.

## 💡 Recommendations
1. Give small-group support to the 44 students who need it, starting with the lowest PC1 scores.
2. Run a STEM bridge programme for the 47 humanities-leaning students.
3. Offer enrichment and peer-mentor roles to the 9 high performers.
4. Encourage clubs and activities for the less active group.
5. Review STEM assessment difficulty, since STEM averages are lower than humanities.
6. Track the three PCA scores each term instead of one average.

## Repository Structure
```
Dimentionality_Reduction_AcademicProfiles_TMP/
├── PCA_Academic_Profiles.ipynb          # EDA, PCA, clustering, recommendations
├── tSNE_UMAP_Academic_Profiles.ipynb    # t-SNE, UMAP, method comparison
├── student_grades_1.csv                 # Original dataset
└── README.md                            # Project guide
```

## 🚀 How to Run
1. Clone or download this repository.
2. Install the libraries:
   ```bash
   pip install numpy pandas scipy matplotlib seaborn scikit-learn umap-learn jupyter
   ```
3. Start Jupyter with `jupyter notebook`.
4. Run `PCA_Academic_Profiles.ipynb` (it also saves `student_profiles.csv`), then `tSNE_UMAP_Academic_Profiles.ipynb`.

In Google Colab, upload the CSV along with the notebook and run `!pip install umap-learn`.

## Limitations and Future Scope
- The sample is small and has only one set of final grades.
- There is no attendance, demographic or term-wise information.
- Future work: add more terms to track progress, include attendance, and build an advisor dashboard.
