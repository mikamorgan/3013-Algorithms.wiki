**<span style="text-decoration:underline;">Binary Heaps</span>**

A **binary heap** is a binary tree that is:



1. a complete tree; making them well suited to store in an array.
2. either a **minimum heap** or a **maximum heap**, where all parent nodes must be the minimum (or maximum in a max heap) among all dependent nodes. As new nodes are inserted, data swaps are sometimes needed to maintain this order.

Binary heaps use a **level order** traversal. 

Binary heaps can be stored in an array using the following rules:



*   arr[0] 			is the root node
*   arr[(i - 1) / 2]		returns the parent node
*   arr[(2 * 1) + 1]		returns the left child node
*   arr[(2 * 1) + 2]		returns the right child node



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees4.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees4.png "image_tooltip")


Binary heaps can be used to implement **priority queues**, which are used in graph algorithms like Dijkstra’s Shortest Path and Prim’s Minimum Spanning Tree.

**<span style="text-decoration:underline;">Fibonacci Heaps</span>**

**Fibonacci heaps** were developed in 1984, published in 1987, and got their name from the Fibonacci sequence, which are used in their run time analysis. Fibonacci heaps are a collection of min-heap trees, where each parent is larger than its children. They are similar to binomial heaps, but not as restricted. In Fibonacci heaps, trees can have any shape, whereas they must be binomials in binomial heaps. Fibonacci heaps have better time complexity than both binary and binomial heaps, and are mainly used in Dijkstra's shortest path algorithm.

Fibonacci heaps maintain a pointer to the minimum value (the root of the tree). All tree roots are connected using a circular, doubly-linked list, so all can be accessed using a single "min" pointer. Finding the minimum of the tree takes O(1) time. The merge operation simply links two heaps; the smaller root becomes the parent of the larger root. The insert operation simply adds a new tree with a single node. Delete first decreases the key to -1, then calls extract minimum. Unlike a binomial heap, which consolidates trees after each insert, Fibonacci heap defers consolidation until the next delete-min.

[https://www.geeksforgeeks.org/binary-heap/](https://www.geeksforgeeks.org/binary-heap/)

[https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/](https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/)