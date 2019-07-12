# Graphs

- A graph is a non-linear data structure that can be looked at as a collection of **verticies** (nodes) potentially connected by line segments called **edges**

_Common Terminology_
1. Vertex - Also called a 'node', is a data object that can have zero or more adjacent verticies
2. Edge - A connection between two nodes
3. Neighbor - The neighbors of a node are its adjacent nodes (connected via an edge)
4. Degree - The degree of a vertex is the number of edges connected to that vertex

### Undirected Graphs
- Each edge us _undirected_ or __bi-directional__. This means that the graph does not move in any direction. 

### Directed Graphs (Digraph)
- A graph where every edge is directed
- Has __direction__ which means each vertex (node) is directed at another node with a specific requirement of what node should come next

### Other Types of Graphs
- Complete Graphs
- Connected Graphs
- Disconnected Graphs
- Acyclic Graphs
- Cyclic Graphs

### Graph Representation
There are two ways we represent graphs:

#### 1. Adjacency Matrix
- 2-dimensional array
- If there are n vertices, then we are looking at an n x n Boolean matrix
- Each row and column represents each vertex of the graph
- Elements of both the column and the row must add up to 1 if there is an edge that connects the two, or zero if there isn’t a connection.

#### 2. Adjacency List
- **Most common way to represent graphs**
- A collection of linked lists or array that lists all the verticies that are connected to a certain vertex