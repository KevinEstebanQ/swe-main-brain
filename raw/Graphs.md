[[Java]] | [[Programming Languages]]
[[Graph-Code]]
[[Searching]]

1. A graph is a data structure for representing connections among items, and consists of vertices connected by edges.
	1. - A **vertex** (or node) represents an item in a graph.
	2. - An **edge** represents a connection between two vertices in a graph.
	3. - Two vertices are **adjacent** if connected by an edge.
	4.  A **path** is a sequence of edges leading from a source (starting) vertex to a destination (ending) vertex. The path length is the number of edges in the path.
	5. The **distance** between two vertices is the number of edges on the shortest path between those vertices.
2. ![[Pasted image 20251129123632.png]]
3. [ADJACENCY LIST]
	1. Various approaches exist for representing a graph data structure. One common approach is an adjacency list. Recall that two vertices are adjacent if connected by an edge. In an adjacency list graph representation, each vertex has a list of adjacent vertices, each list item representing an edge.
	2. ![[Pasted image 20251129131330.png]]
	3. 1. Each vertex has a list of adjacent vertices. The edge connecting A and B yields two list entries: B in A's list and A in B's list.
	4. Each additional edge also yields two list entries.
	5. ![[Pasted image 20251129134633.png]]
4. [[Directed Graph]]
5. [[weighted graphs]]
6. [[minimum spanning tree]]