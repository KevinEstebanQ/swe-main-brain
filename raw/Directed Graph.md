[[Graphs]] | [[weighted graphs]]
A directed graph, or digraph, consists of vertices connected by directed edges. A directed edge is a connection between a starting vertex and a terminating vertex. In a directed graph, a vertex Y is adjacent to a vertex X if an edge exists from X to Y.
1. ![[Pasted image 20251129140459.png]]
	1. - A **path** is a sequence of directed edges leading from a source (starting) vertex to a destination (ending) vertex.
	2.  - A **cycle** is a path that starts and ends at the same vertex. A directed graph is cyclic if the graph contains a cycle, and acyclic if the graph does not contain a cycle.
	3. For a vertex V in a directed graph, an **outgoing** edge is an edge that has V as the starting vertex.
	4. For a vertex V in a directed graph, an **incoming** edge is an edge that has V as the terminating vertex.
	5. A vertex's degree is the number of edges containing the vertex. So in a directed graph, a vertex's degree is the sum of the number of incoming and outgoing edges.