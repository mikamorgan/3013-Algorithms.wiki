**<span style="text-decoration:underline;">Basic Overview: What are Binary Trees?</span>**

Unlike linear data structures such as arrays, stacks, and queues, trees are hierarchical in nature. 

Trees are comprised of connected nodes, which contain data and pointers to other nodes. The topmost node of a tree is the “root” and the bottommost nodes are the “leaves”. In this example, 5 is the root node and 1, 4, 6, and 9 are leaf nodes.

The nodes directly connected below a node are considered its “children” and the node directly connected above is a “parent”. For example,8 is a parent node, 6 is its left child, and 9 is its right child.

Each inner node with a left and right child is a subtree of the binary tree.

A binary tree is a tree where each node is restricted to two children, usually called the left and right children. Binary trees allow for quick searching, inserting, and deleting of sorted data, and s[elf-balancing search trees ](http://en.wikipedia.org/wiki/Self-balancing_binary_search_tree)like [AVL](http://en.wikipedia.org/wiki/AVL_tree) and [Red-Black trees](http://en.wikipedia.org/wiki/Red-black_tree) guarantee an upper bound search complexity of O(log(n)).

In C++, you can create binary trees using structs and pointers:

struct node

{

	int data;

	struct node *left;

	struct node *right;

};



**<span style="text-decoration:underline;">Types of Binary Trees and Definitions</span>**



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees0.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees0.png "image_tooltip")


A **full,** or **proper,** binary tree is when every node has 0 or 2 children. 

In a **complete** binary tree every level except the last is full, and all nodes on the last level are as far left as possible.

A** degenerate** binary tree is when each parent node only has one child. This tree will behave like a linked list data structure.

A **perfect** binary tree is when all interior nodes have two children and all leaves have the same depth, or level.

A** balanced** binary tree is when the left and right subtrees of every node differ in height by no more than one.



**<span style="text-decoration:underline;">Binary Tree Traversals</span>**

**Depth First Traversals: **In depth first traversals, nodes of the left or right subtree are followed down all the way to the leaves before traversing back up and to the other subtree. The three types of depth first traversals (DFT) are preorder, inorder, and postorder.

In **preorder traversals** nodes are visited Root -> Left -> Right, which can be used to get node values in prefix expression for prefix notation. A preorder traversal of the following binary tree would return 

[5, 3, 1, 4, 8, 6, 9], as shown below. Blue nodes are added to the array, while yellow nodes are simply visited.



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees1.gif). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees1.gif "image_tooltip")


In **inorder traversals**, nodes are visited Left -> Root -> Right, returning node values in increasing order.  A preorder traversal of the following binary tree would return [1, 3, 4, 5, 6, 8, 9], as shown below.



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees2.gif). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees2.gif "image_tooltip")


In **postorder traversals** nodes are visited Left -> Right -> Node, which can be used to get node values in postfix expression for postfix notation and also to delete binary trees. A postorder traversal of the following binary tree would return [1, 4, 3, 6, 9, 8, 5], as shown below. Blue nodes are added to the array, while yellow nodes are simply visited.

**Breadth First (Level Order) Traversals: **In breadth first traversals, nodes are visited from left to right across each level (starting with the root) before moving down to a lower level. A level order traversal of the following binary tree would return [5, 3, 8, 1, 4, 6, 9], as shown below.



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees3.gif). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees3.gif "image_tooltip")




**<span style="text-decoration:underline;">Binary Heaps</span>**

A **binary heap** is a binary tree that is:



1. a complete tree; making them well suited to store in an array.
2. either a **minimum heap** or a **maximum heap**, where all parent nodes must be the minimum (or maximum in a max heap) among all dependent nodes. As new nodes are inserted, data swaps are sometimes needed to maintain this order.

Binary heaps use a** level order** traversal. 

Binary heaps can be stored in an array using the following rules:



*   arr[0] 			is the root node
*   arr[(i - 1) / 2]		returns the parent node
*   arr[(2 * 1) + 1]		returns the left child node
*   arr[(2 * 1) + 2]		returns the right child node



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/Binary-Trees4.png). Store image on your image server and adjust path/filename if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/Binary-Trees4.png "image_tooltip")


Binary heaps can be used to implement **priority queues**, which are used in graph algorithms like Dijkstra’s Shortest Path and Prim’s Minimum Spanning Tree.

Graph Algorithms

Dijkstra’s Shortest Path

Dijkstra’s Shortest Path algorithm finds the shortest path in a tree from a given source node to all other nodes. Two sets are maintained, one with all nodes currently in the shortest path tree (SPT) and another with all nodes not yet visited. Each step of the algorithm adds one node from the second set to the first, choosing the node with the minimum distance from the source.



[http://cslibrary.stanford.edu/110/BinaryTrees.html](http://cslibrary.stanford.edu/110/BinaryTrees.html)

[https://www.geeksforgeeks.org/binary-tree-data-structure/](https://www.geeksforgeeks.org/binary-tree-data-structure/)

[https://en.wikipedia.org/wiki/Binary_tree#Types_of_binary_trees](https://en.wikipedia.org/wiki/Binary_tree#Types_of_binary_trees)

[https://www.geeksforgeeks.org/binary-heap/](https://www.geeksforgeeks.org/binary-heap/)

[https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/](https://www.geeksforgeeks.org/dijkstras-shortest-path-algorithm-greedy-algo-7/)


<!-- Docs to Markdown version 1.0β19 -->

