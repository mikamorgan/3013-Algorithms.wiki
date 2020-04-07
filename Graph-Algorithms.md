# Graph Algorithms

## Kruskal's Algorithm
Kruskal's algorithm is a greedy algorithm used for finding a minimum spanning tree for a **connected**, **weighted**, and **undirected** graph. Meaning that the algorithm finds the set of edges that forms a tree including every vertex and has the lowest weight possible, without any cycles.

The algorithm starts with a priority queue, with the lowest cost edge at the top of the heap. Each iteration, the "least cost" edge available is added to the minimum spanning tree, unless it would create a cycle. Any edges that cause cycles are no longer candidates for the tree.

In this example the lowest case edge is considered (highlighted in orange), if it would cause a cycle (turns red) it is rejected, otherwise it is added to the tree (turns purple). The 8 edge at the top of the tree would also be rejected for causing a cycle, although not shown.

![alt_text](https://cs.msutexas.edu/~mika/images/MST.gif)

## Dijkstra’s Shortest Path

Dijkstra’s Shortest Path algorithm finds the shortest path in a tree from a given source node to all other nodes. Two sets are maintained, one with all nodes currently in the shortest path tree (SPT) and another with all nodes not yet visited. Each step of the algorithm adds one node from the second set to the first, choosing the node with the minimum distance from the source.