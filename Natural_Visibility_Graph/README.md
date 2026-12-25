# Natural Visibility Graph (NVG)

Build a **Natural Visibility Graph** from a time series: each point becomes a node, and two points `i < j` are connected if every point `c` between them satisfies

$$
y_c < y_j + \frac{(y_i - y_j)(j - c)}{j - i}
$$

![Natural Visibility Graph illustration](visibility_graph_illustration.png)


## Notebook

- [`Natural-Visibility-Network-For-Time-Series.ipynb`](Natural-Visibility-Network-For-Time-Series.ipynb) — builds the NVG from FPT stock close prices, visualizes the graph, and analyzes it with centrality measures, cliques, k-cores, clustering, and weighted/directed variants.

## Reference

Lacasa, L., Luque, B., Ballesteros, F., Luque, J., & Nuño, J. C. (2008). *From time series to complex networks: The visibility graph.* PNAS, 105(13), 4972–4975.
