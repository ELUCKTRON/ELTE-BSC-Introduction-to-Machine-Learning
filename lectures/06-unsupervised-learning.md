# 06 - Unsupervised Learning

> Summary of lecture 06 of Introduction to Machine Learning. Not official material.

## Learning without labels
Often nobody has labelled the data, and sometimes we do not even know which classes exist or what describes them. Unsupervised learning works on raw data with no desired outputs and looks for similarities and groups. Two main tasks:

- **Cluster analysis:** group similar points.
- **Dimensionality reduction:** describe the data with fewer features.

| | Classification (supervised) | Clustering (unsupervised) |
|---|---|---|
| Data | points with labels | points without labels |
| Goal | a rule that labels new points | groups of points that are near each other |

> **Definition.** A *cluster* is a group of data points that are close (similar) to each other, while points in different clusters are far apart (dissimilar).

Uses: market analysis (customer segments), grouping similar documents, signal and image decomposition, general data analysis, extracting fuzzy rules (cluster first, then turn each cluster into a rule), and reducing the amount of data.

## Formal setting
We have $n$ samples in $p$-dimensional space, $`X = \{x_1, \dots, x_n\} \subset \mathbb{R}^p`$. A (hard) clustering into $K$ clusters $C_1, \dots, C_K$ must satisfy:

> **Definition (partition).** $\bigcup_i C_i = X$ (every point is in a cluster), $C_i \cap C_j = \emptyset$ for $i \ne j$ (no overlap), and $C_i \ne \emptyset$ (no empty cluster).

## Agglomerative (hierarchical) clustering
1. Start with $n$ clusters, one point each.
2. Merge the two closest clusters.
3. Repeat until one cluster holds everything.

The result is a whole *sequence* of partitions (a hierarchy, usually drawn as a dendrogram), so $K$ need not be fixed in advance: cut the hierarchy at any level. This scheme is called SAHN (sequential, agglomerative, hierarchical, non-overlapping).

The distance between two clusters can be defined in several ways:

| Linkage | Distance of clusters $A$ and $B$ |
|---|---|
| minimum (single) | $\min d(a, b)$ over $a \in A, b \in B$ |
| maximum (complete) | $\max d(a, b)$ |
| average | mean of all $d(a, b)$ |

> **Warning.** Most agglomerative methods are slow (all pairwise distances) and only practical for small datasets.

## k-means clustering
A *prototype-based* method: each cluster $C_i$ is represented by a centre $v_i$, and every point belongs to the cluster with the nearest centre.

The assignment is stored in a *partition matrix* $U$ with $u_{ik} = 1$ if point $x_k$ is in cluster $i$, else 0; each point is in exactly one cluster and no cluster is empty.

> **Formula (objective).** Minimise $`J(U, V) = \sum_{i=1}^{K} \sum_{k=1}^{n} u_{ik} \, \lVert x_k - v_i \rVert^2`$.

> **Formula (centroid).** $`v_i = \dfrac{\sum_k u_{ik} \, x_k}{\sum_k u_{ik}}`$, the mean of the points in cluster $i$.

Algorithm:

1. Choose $K$ and place $K$ centres randomly.
2. Assign every point to its nearest centre.
3. Move each centre to the mean of its points.
4. Repeat 2-3 until no point changes cluster (or the centres move less than $\varepsilon$, or $t_{max}$ iterations pass).

> **Example.** Points $1, 2, 3, 8, 9, 10$ on a line, $K = 2$, starting centres 1 and 2. Assign: $`\{1\}`$ and $`\{2, 3, 8, 9, 10\}`$; new centres 1 and 6.4. Reassign: 3 is closer to 1 than to 6.4, so $`\{1, 2, 3\}`$ and $`\{8, 9, 10\}`$; centres 2 and 9. Nothing changes any more, so stop.

| Strengths | Weaknesses |
|---|---|
| simple to implement | needs a defined mean |
| clear objective (tight clusters) | stops in a local optimum; depends on initialisation |
| fast: $O(tkn)$, usually $k, t \ll n$ | $K$ must be given in advance |
| | sensitive to noise and outliers |
| | cannot find non-convex (e.g. ring-shaped) clusters |

> **Tip (choosing K).** Run k-means for several $K$ and plot $J$; the cost always falls as $K$ grows, so pick the "elbow" where adding clusters stops helping much. Running several random initialisations and keeping the best also helps.

## DBSCAN (density-based clustering)
Clusters are dense regions separated by sparse ones. Two parameters:

- $\varepsilon$: radius within which two points count as neighbours.
- *MinPts*: how many neighbours make a region dense.

> **Definition.** A *core point* has at least MinPts points within $\varepsilon$. A *border point* has fewer, but lies within $\varepsilon$ of a core point. A point that is neither is *noise*.

Procedure:

1. Take an unvisited point, mark it visited and find its $\varepsilon$-neighbours.
2. If it is a core point, start a cluster and add every point reachable from it through chains of core points.
3. Repeat until every point has been visited.
4. Points not in any cluster are noise.

DBSCAN finds clusters of arbitrary shape, needs no $K$ and labels outliers explicitly, but it is sensitive to $\varepsilon$ and MinPts and struggles when clusters have very different densities.

> **Example.** With $\varepsilon = 1$ and MinPts $= 3$ (counting the point itself), points $0, 0.5, 1, 1.5$ form one cluster, while an isolated point at 5 has no neighbours and is noise.

## In one minute
- Unsupervised learning finds structure in unlabelled data: clustering and dimensionality reduction.
- A clustering is a partition: covers all data, no overlap, no empty cluster.
- Agglomerative clustering merges the closest clusters step by step; linkage = min, max or average; slow.
- k-means alternates "assign to nearest centre" and "move centre to mean", minimising the squared distances.
- k-means needs $K$, depends on initialisation, and fails on outliers and non-convex shapes.
- DBSCAN grows clusters from dense core points, finds any shape and marks noise.
