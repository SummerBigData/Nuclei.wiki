In an attempt to separate overlapping masks, I am attempting to implement the following method:

1. Find the boundary of the mask
2. Find the boundary of the convex hull of the mask
3. Find all points on the mask boundary that are off of the hull boundary
4. Cluster those points using DBSCAN clustering
5. Find the two closest points from different clusters and separate the mask along a curve between those points

## Clustering
Here is a visualization of the mask, convex hull, and the clusters of differing points on the boundaries. On the left is the image of the mask with the clusters of differing points visualized in different colors. On the right is the convex hull of the mask along with the boundaries of the mask and the hull.

[[/images/dbscan1.png|d1]]
[[/images/dbscan2.png|d2]]
[[/images/dbscan3.png|d3]]
[[/images/dbscan4.png|d4]]
[[/images/dbscan5.png|d5]]

## Splitting
Once the concave points have been clustered, I fit a polynomial to two sets of points, one from each cluster. Some of the results are promising:

[[/images/splitting1.png|s1]]
[[/images/splitting4.png|s4]]

while the nature of the polynomial leads to "interesting" results when the cut is close to vertical:

[[/images/splitting2.png|s2]]
[[/images/splitting3.png|s3]]