Welcome to the OOPFi3 wiki!

**Weighted Graphs**
----------------------
each edge of a graph has an associated numerical value, called a weight.
Usually, the edge weights are nonnegative integers.
Weighted graphs may be either directed or undirected.
The weight of an edge is often referred to as the "cost" of the edge.
In applications, the weight may be a measure of the length of a route, the capacity of a line, the energy required to move between locations along a route, etc.

**Directed graph definition**
 -----------------------------
A directed graph is a graph, i.e., a set of objects (called vertices or nodes) that are connected together, where all the edges are directed from one vertex to another. A directed graph is sometimes called a digraph or a directed network. In contrast, a graph where the edges are bidirectional is called an undirected graph.



**Shortest Paths (SSAD)**
----------------------------------
Given a weighted graph, and a designated node S, we would like to find a path of least total weight from S to each of the other vertices in the graph.
The total weight of a path is the sum
of the weights of its edges.
We have seen that performing a DFS or BFS on the graph will produce a spanning tree, but neither of those algorithms takes edge weights into account.
There is a simple, greedy algorithm that will solve this problem

![](https://i1.wp.com/agostini.tech/wp-content/uploads/2018/07/EdgeWeightedDigraph.png?w=741&ssl=1)

Dijkstra's SSAD Algorithm*

We assume that there is a path from the source vertex s to every other vertex in the graph.
Let S be the set of vertices whose minimum distance from the source vertex has been found. Initially S contains only the source vertex.
The algorithm is iterative, adding one vertex to S on each pass.
We maintain a table D such that for each vertex v, D(v) is the minimum distance from the source vertex to v via vertices that are already in S(aside possibly from v itself).
Greed: on each iteration, add to S the vertex v not already in S for which
D(v) is minimal.



