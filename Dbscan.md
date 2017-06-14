## 1 DBSCAN 

___DBSCAN___ is a density-based clustering algorithm, introduced in Ester et al. 1996, which can be used to identify clusters of any shape in data set containing noise and outliers. ___DBSCAN___ stands for __Density-Based Spatial Clustering and Application with Noise__.

The advantages of ___DBSCAN___ are:


Unlike K-means, DBSCAN does not require the user to specify the number of clusters to be generated
DBSCAN can find any shape of clusters. The cluster doesn’t have to be circular.
DBSCAN can identify outliers

The basic idea behind density-based clustering approach is derived from a human intuitive clustering method. For instance, by looking at the figure below, one can easily identify four clusters along with several points of noise, because of the differences in the density of points.

|          |
|:---------:|
|![](https://d3vv6lp55qjaqc.cloudfront.net/items/0h2m220H0U3i3h1B3e2a/dbscan-idea2.jpg?X-CloudApp-Visitor-Id=1094421)|
| Density based clustering basic idea (From Ester et al. 1996)|

As illustrated in the figure above, clusters are dense regions in the data space, separated by regions of lower density of points. In other words, the density of points in a cluster is considerably higher than the density of points outside the cluster (“areas of noise”).

DBSCAN is based on this intuitive notion of “clusters” and “noise”. The key idea is that for each point of a cluster, the neighborhood of a given radius has to contain at least a minimum number of points.

## 2 Algorithm of DBSCAN

The goal is to identify dense regions, which can be measured by the number of objects close to a given point.

Two important parameters are required for DBSCAN: epsilon (“eps”) and minimum points (“MinPts”). The parameter eps defines the radius of neighborhood around a point x. It’s called called the ϵϵ-neighborhood of x. The parameter MinPts is the minimum number of neighbors within “eps” radius.

Any point x in the dataset, with a neighbor count greater than or equal to MinPts, is marked as a core point. We say that x is border point, if the number of its neighbors is less than MinPts, but it belongs to the ϵϵ-neighborhood of some core point z. Finally, if a point is neither a core nor a border point, then it is called a noise point or an outlier.

The figure below shows the different types of points (core, border and outlier points) using MinPts = 6. Here x is a core point because neighboursϵ(x)=6neighboursϵ(x)=6, y is a border point because neighboursϵ(y)<MinPtsneighboursϵ(y)<MinPts, but it belongs to the ϵϵ-neighborhood of the core point x. Finally, z is a noise point.

Density based clustering basic idea - minimal point and epsilon

![](https://d3vv6lp55qjaqc.cloudfront.net/items/0H0h3i2w1v0z3e160l1F/dbscan-principle.png?X-CloudApp-Visitor-Id=1094421)

We define 3 terms, required for understanding the DBSCAN algorithm:

- **Direct density reachable**: A point “A” is directly density reachable from another point “B” if: i) “A” is in the ϵϵ-neighborhood of “B” and ii) “B” is a core point.
- **Density reachable**: A point “A” is density reachable from “B” if there are a set of core points leading from “B” to “A.
- **Density connected**: Two points “A” and “B” are density connected if there are a core point “C”, such that both “A” and “B” are density reachable from “C”.


![](https://d3vv6lp55qjaqc.cloudfront.net/items/1Q1R2s2e0i0927170H3e/dbscandefinitions.jpg?X-CloudApp-Visitor-Id=1094421)

A **density-based cluster** is defined as a group of density connected points. The algorithm of density-based clustering (DBSCAN) works as follows:
>
>1. For each point ___x___<sub>___i___</sub>, compute the distance between ___x___<sub>___i___</sub> and the other points. Finds all neighbor points within distance **eps** of the starting point (___x___<sub>___i___</sub>). Each point, with a neighbor count greater than or equal to **MinPts**, is marked as core point or visited.
>2. For each **core point**, if it’s not already assigned to a cluster, create a new cluster. Find recursively all its density connected points and assign them to the same cluster as the core point.
>3. Iterate through the remaining unvisited points in the dataset.
>Those points that do not belong to any cluster are treated as outliers or noise.

```python
# -*- coding: utf-8 -*-

# A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise
# Martin Ester, Hans-Peter Kriegel, Jörg Sander, Xiaowei Xu
# dbscan: density based spatial clustering of applications with noise

# Source: https://github.com/choffstein/dbscan

import numpy as np
import math

UNCLASSIFIED = False
NOISE = None

def _dist(p,q):
	return math.sqrt(np.power(p-q,2).sum())

def _eps_neighborhood(p,q,eps):
	return _dist(p,q) < eps

def _region_query(m, point_id, eps):
    n_points = m.shape[1]
    seeds = []
    for i in range(0, n_points):
        if _eps_neighborhood(m[:,point_id], m[:,i], eps):
            seeds.append(i)
    return seeds

def _expand_cluster(m, classifications, point_id, cluster_id, eps, min_points):
    seeds = _region_query(m, point_id, eps)
    if len(seeds) < min_points:
        classifications[point_id] = NOISE
        return False
    else:
        classifications[point_id] = cluster_id
        for seed_id in seeds:
            classifications[seed_id] = cluster_id
            
        while len(seeds) > 0:
            current_point = seeds[0]
            results = _region_query(m, current_point, eps)
            if len(results) >= min_points:
                for i in range(0, len(results)):
                    result_point = results[i]
                    if classifications[result_point] == UNCLASSIFIED or \
                       classifications[result_point] == NOISE:
                        if classifications[result_point] == UNCLASSIFIED:
                            seeds.append(result_point)
                        classifications[result_point] = cluster_id
            seeds = seeds[1:]
        return True
        
def dbscan(m, eps, min_points):
    """Implementation of Density Based Spatial Clustering of Applications with Noise
    See https://en.wikipedia.org/wiki/DBSCAN
    
    scikit-learn probably has a better implementation
    
    Uses Euclidean Distance as the measure
    
    Inputs:
    m - A matrix whose columns are feature vectors
    eps - Maximum distance two points can be to be regionally related
    min_points - The minimum number of points to make a cluster
    
    Outputs:
    An array with either a cluster id number or dbscan.NOISE (None) for each
    column vector in m.
    """
    cluster_id = 1
    n_points = m.shape[1]
    classifications = [UNCLASSIFIED] * n_points
    for point_id in range(0, n_points):
        point = m[:,point_id]
        if classifications[point_id] == UNCLASSIFIED:
            if _expand_cluster(m, classifications, point_id, cluster_id, eps, min_points):
                cluster_id = cluster_id + 1
    return classifications

def test_dbscan():
    m = np.matrix('1 1.2 0.8 3.7 3.9 3.6 10; 1.1 0.8 1 4 3.9 4.1 10')
    eps = 0.5
    min_points = 2
    assert dbscan(m, eps, min_points) == [1, 1, 1, 2, 2, 2, None]
```

- <sub>sources:</sub> 
    - <sub>[sthda.com - dbscan](http://www.sthda.com/english/wiki/dbscan-density-based-clustering-for-discovering-clusters-in-large-datasets-with-noise-unsupervised-machine-learning)<sub> 
    - <sub>[Choffstein-dbscan](https://github.com/choffstein/dbscan)</sub>
