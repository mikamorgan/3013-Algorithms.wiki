Graph Algorithms

Dijkstra’s Shortest Path

Dijkstra’s Shortest Path algorithm finds the shortest path in a tree from a given source node to all other nodes. Two sets are maintained, one with all nodes currently in the shortest path tree (SPT) and another with all nodes not yet visited. Each step of the algorithm adds one node from the second set to the first, choosing the node with the minimum distance from the source.