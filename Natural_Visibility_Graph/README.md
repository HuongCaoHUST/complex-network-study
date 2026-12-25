# Natural Visibility Graph (NVG)

Build a **Natural Visibility Graph** from a time series: each point becomes a node, and two points `i < j` are connected if every point `c` between them satisfies

$$
y_c < y_j + \frac{(y_i - y_j)(j - c)}{j - i}
$$

![Natural Visibility Graph illustration](visibility_graph_illustration.png)


## Workflow

8 steps for turning a raw time series into a complex network.

![Network construction pipeline](pipeline_flowchart.png)


1. **Data collection** — gather the input time series.
2. **Data preprocessing** — clean missing values, sort by time, and normalize if needed.
3. **Define network representation criteria** — decide what nodes and node attributes represent.
4. **Choose network construction method** — select a mapping such as NVG, HVG, etc.
5. **Determine graph type** — choose undirected/directed and unweighted/weighted.
6. **Construct the network representation** — build the node set `V` and edge set `E`.
7. **Compute network metrics** — calculate centrality, clustering, k-core, and other measures.
8. **Visualize and evaluate** — plot the network and interpret the results.

## Notebook

- [`Natural-Visibility-Network-For-Time-Series.ipynb`](Natural-Visibility-Network-For-Time-Series.ipynb) — builds the NVG from FPT stock close prices, visualizes the graph, and analyzes it with centrality measures, cliques, k-cores, clustering, and weighted/directed variants.

## Reference

Lacasa, L., Luque, B., Ballesteros, F., Luque, J., & Nuño, J. C. (2008). *From time series to complex networks: The visibility graph.* PNAS, 105(13), 4972–4975.
