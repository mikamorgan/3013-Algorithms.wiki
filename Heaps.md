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