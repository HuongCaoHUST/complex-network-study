# Complex Network Study

<p align="left">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white" alt="Matplotlib"/>
  <img src="./img/networkx_badge.svg" alt="NetworkX"/>
</p>

This repository contains study notebooks on complex networks, organized into two main parts:

1. **Fundamentals** — foundations of complex network analysis (representation, measures, structure of large networks).
2. **Natural Visibility Graph (NVG)** — constructing and analyzing a visibility graph from a time series.

## Part 1: Fundamentals

Notebooks covering the theoretical and practical foundations of complex networks.

| Chapter | Notebook | Topics | Run in Colab |
| :--- | :--- | :--- | :---: |
| Chapter 1 | [`Chapter_1.ipynb`](Fundamentals/Chapter_1.ipynb) | Building undirected/directed, unweighted/weighted networks from adjacency matrices; network metrics; DAG and bipartite networks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuongCaoHUST/complex-network-study/blob/main/Fundamentals/Chapter_1.ipynb) |
| Chapter 2.1 | [`Chapter_2_1.ipynb`](Fundamentals/Chapter_2_1.ipynb) | Degree, density, paths/walks, shortest paths & diameter, Euler/Hamilton paths, components, max flow, graph Laplacian, random walks | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuongCaoHUST/complex-network-study/blob/main/Fundamentals/Chapter_2_1.ipynb) |
| Chapter 2.2 | [`Chapter_2_2.ipynb`](Fundamentals/Chapter_2_2.ipynb) | Centrality (Degree, Eigenvector, Katz, PageRank, Hubs & Authorities, Closeness, Betweenness), cliques/plexes/cores, transitivity & clustering, reciprocity & structural balance, structural/regular equivalence, homophily & assortativity | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuongCaoHUST/complex-network-study/blob/main/Fundamentals/Chapter_2_2.ipynb) |

## Part 2: Natural Visibility Graph

The main analysis lives in a single notebook:

| Notebook | Run in Colab |
| :--- | :---: |
| [`Natural-Visibility-Network-For-Time-Series.ipynb`](Natural_Visibility_Graph/Natural-Visibility-Network-For-Time-Series.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuongCaoHUST/complex-network-study/blob/main/Natural_Visibility_Graph/Natural-Visibility-Network-For-Time-Series.ipynb) |

> **Note:** On Colab, mount Google Drive and point the notebook to the time series file (for example, `datasets/FPT_close_price.csv`) before running the analysis cells.

### Natural Visibility Graph

Each data point in the time series becomes a **node**; two nodes `i` and `j` (`i < j`) are joined by an **edge** if they "see" each other, that is, for every point `c` lying between `i` and `j`:

$$
y_c < y_j + \frac{(y_i - y_j)(j - c)}{j - i}
$$

Key properties:

- **Undirected and connected:** consecutive points are always connected, so the graph is connected and contains the Hamiltonian path `1 - 2 - ... - N`.
- **Geometric meaning:** `(i, j)` is an edge iff the segment between the two points lies strictly above all intermediate points.
- **Affine invariance:** `y -> a*y + b` with `a > 0` leaves the graph unchanged.
- **Peaks are highly connected:** high points see over nearby fluctuations and tend to have large degree.
- **Structure reflects the series:** periodicity, trends, and volatility show up in degree, clustering, and centrality patterns.

Consecutive points in the series are always connected. From this edge set the graph is built with `networkx` and analyzed with:

- network structure: nodes, edges, density, degree, k-core, cliques, clustering;
- centrality measures: Degree, Eigenvector, Katz, PageRank, Hubs & Authorities, Closeness, Betweenness;
- graph variants: unweighted, weighted (by price difference), and directed versions of the NVG;
- visualization of the series, the graph (time-value positions and spring layout), and highlighted central nodes.

## License

Code and documentation in this repository are released under the [MIT License](complex-network-texture-classification/LICENSE).

## Reference

```bibtex
@article{Lacasa20084972,
  title = {From time series to complex networks: The visibility graph},
  journal = {Proceedings of the National Academy of Sciences},
  volume = {105},
  number = {13},
  pages = {4972-4975},
  year = {2008},
  doi = {10.1073/pnas.0709247105},
  url = {https://www.pnas.org/doi/10.1073/pnas.0709247105},
  author = {Lucas Lacasa and Bartolo Luque and Fernando Ballesteros and Jordi Luque and Juan Carlos Nuño}
}
```
