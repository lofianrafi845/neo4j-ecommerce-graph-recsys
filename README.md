# Graph Data Science — Neo4j E-Commerce Recommendation & Similarity Analysis

Graph database engineering, Vector Space Modelling (VSM), item-item similarity projection, and K-Nearest Neighbors (KNN) recommendation analytics built on the **RetailRocket e-commerce dataset** using **Neo4j**, **Cypher**, **NetworkX**, and **SciPy**.

---

## Overview

This project models user-item e-commerce interactions as a bipartite property graph in Neo4j and evaluates graph-based item recommendations across two temporal windows:
- **Period 1 (Training / Graph Construction):** `2015-06-13` to `2015-06-20` (`events_P1.csv`)
- **Period 2 (Evaluation / Holdout):** `2015-06-21` to `2015-06-23` (`events_P2.csv`)

### Key Workflow & Highlights
1. **Neo4j Graph Ingestion & Schema Constraints**: Creates uniqueness constraints on `Visitor(visitorId)` and `Item(itemId)` and batch-loads RetailRocket event records into Neo4j via the Python `neo4j` driver.
2. **Subgraph Composition Queries**: Inspects node labels, relationship counts, and graph structure using Cypher queries.
3. **Vector Space Modelling (VSM) Projections**: Constructs sparse interaction matrices (`scipy.sparse.csr_matrix`) for both **User × Item** and **Item × User** projections and compares memory footprint and graph density.
4. **Similarity Graph Construction & Visualization**: Computes item-to-item similarity (`SIMILAR_TO`) relationships and visualizes bipartite vs. projected similarity subgraphs side by side with `NetworkX` and `Matplotlib`.
5. **Reproducible KNN Recommendation & Ranking Metrics**: Generates Top-K item recommendations for a deterministically sampled user (`k = 5`) and evaluates ranking performance on Period 2 using **Hit@5** and **NDCG@5**.

---

## Tech Stack

- **Graph Database & Querying:** Neo4j, Cypher, `neo4j` Python Driver
- **Graph & Sparse Analytics:** NetworkX, SciPy (`csr_matrix`), NumPy, Pandas
- **Visualization & Environment:** Matplotlib, Jupyter Notebook, `tqdm`

---

## Project Structure

```text
neo4j-ecommerce-graph-recsys/
├── UTS_GSD_Lofian Rafi Q A.ipynb   # End-to-end Neo4j, VSM, similarity & KNN notebook
├── dataset/
│   ├── category_tree.csv           # Product category hierarchy
│   ├── events.csv                  # Full RetailRocket interaction events
│   ├── events_P1.csv               # Period 1 graph construction split
│   └── events_P2.csv               # Period 2 evaluation split
├── requirements.txt                # Python dependencies
├── .gitignore
└── README.md
```

---

## Getting Started

1. **Start a local Neo4j instance** (default Bolt URI: `neo4j://127.0.0.1:7687`).
2. **Clone the repository & install dependencies**
   ```bash
   git clone https://github.com/lofianrafi845/neo4j-ecommerce-graph-recsys.git
   cd neo4j-ecommerce-graph-recsys
   python -m venv venv
   venv\Scripts\activate  # Windows (or: source venv/bin/activate on macOS/Linux)
   pip install -r requirements.txt pandas numpy scipy networkx matplotlib tqdm jupyter
   ```
3. **Update credentials & file paths** in `UTS_GSD_Lofian Rafi Q A.ipynb` to match your local Neo4j instance and `./dataset/` directory.
4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook "UTS_GSD_Lofian Rafi Q A.ipynb"
   ```

---

## Author

- **Lofian Rafi Qurrotul Ain** (23031554221) — Data Science, Universitas Negeri Surabaya
