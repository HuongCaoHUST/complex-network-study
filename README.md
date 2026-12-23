# Natural Visibility Graph (NVG)

<p align="left">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white" alt="Matplotlib"/>
  <img src="./img/networkx_badge.svg" alt="NetworkX"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn"/>
</p>

This project builds a **Natural Visibility Graph (NVG)** from a time series and analyzes the structure of the resulting network using centrality measures, structural measures, and graph variants. The entire analysis lives in a single notebook:

| Notebook | Run in Colab |
| :--- | :---: |
| [`Natural-Visibility-Network.ipynb`](Natural-Visibility-Network.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HuongCaoHUST/natural-visibility-graph/blob/main/Natural-Visibility-Network.ipynb) |

> **Note:** On Colab, mount Google Drive and point the notebook to the time series file before running the analysis cells.

## Natural Visibility Graph

Each data point in the time series becomes a **node**; two nodes `i` and `j` (`i < j`) are joined by an **edge** if they "see" each other, that is, for every point `c` lying between `i` and `j`:

```text
y_c < y_j + (y_i - y_j) * (j - c) / (j - i)
```

Consecutive points in the series are always connected. From this edge set the graph is built with `networkx` and visualized in two ways: keeping the original `(time, value)` positions of the series and using a **spring layout**.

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
