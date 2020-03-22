# Graph Algorithms

## Kruskal's Algorithm
Kruskal's algorithm is a greedy algorithm used for finding a minimum spanning tree for a **connected**, **weighted**, and **undirected** graph. Meaning that the algorithm finds the set of edges that forms a tree including every vertex and has the lowest weight possible, without any cycles.

Starting off we have a priority queue with least cost on top of the heap. (Summarize/shorten step description here)

**Insert gif here**


## Dijkstra’s Shortest Path

Dijkstra’s Shortest Path algorithm finds the shortest path in a tree from a given source node to all other nodes. Two sets are maintained, one with all nodes currently in the shortest path tree (SPT) and another with all nodes not yet visited. Each step of the algorithm adds one node from the second set to the first, choosing the node with the minimum distance from the source.