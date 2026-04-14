---
title: Graph Algorithms
type: concept
tags: [algorithms, graphs, bfs, dfs, dijkstra, bellman-ford, java, dsa]
sources: [algorithms-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Graph Algorithms

From university coursework (Java). See [[topics/algorithms]], [[concepts/sorting-algorithms]].

---

## Graph Fundamentals

- **Vertex (node)** — item in the graph
- **Edge** — connection between two vertices
- **Adjacent** — two vertices connected by an edge
- **Path** — sequence of directed edges from source to destination
- **Cycle** — path that starts and ends at the same vertex; cyclic vs. acyclic
- **Distance** — number of edges on the shortest path
- **Weighted graph** — edges have numerical costs; path length = sum of edge weights
- **Directed graph (digraph)** — edges have direction; vertex Y is adjacent to X if edge exists from X→Y
- **Outgoing edge** — edge with V as starting vertex; **Incoming edge** — edge with V as terminating vertex
- **Vertex degree** — sum of incoming + outgoing edges

**Representation: Adjacency List** — each vertex stores a list of adjacent vertices. Java implementation uses two `HashMap<Vertex, ArrayList<Edge>>`: `fromEdges` and `toEdges`.

```java
class Vertex { public String label; }
class Edge { public Vertex fromVertex, toVertex; public double weight; }

// Graph stores fromEdges (outgoing) and toEdges (incoming) maps
// addDirectedEdge(from, to, weight) — adds to both maps
// addUndirectedEdge(a, b, weight) — calls addDirectedEdge twice
```

---

## BFS — Breadth-First Search

Visits vertices in order of distance from start: distance 1, then 2, then 3, etc. Uses a queue (implicit in level-by-level traversal).

> Visits all vertices at distance d before any vertex at distance d+1.

Use case: shortest path in unweighted graphs.

---

## DFS — Depth-First Search

Follows each path to its end before backtracking. Uses a stack (or recursion).

```java
// Iterative (stack)
void depthFirstSearch(Vertex start, VertexVisitor visitor) {
    Stack<Vertex> stack = new Stack<>();
    HashSet<Vertex> visited = new HashSet<>();
    stack.push(start);
    while (stack.size() > 0) {
        Vertex cur = stack.pop();
        if (!visited.contains(cur)) {
            visitor.visit(cur);
            visited.add(cur);
            for (Edge edge : getEdgesFrom(cur)) {
                stack.push(edge.toVertex);
            }
        }
    }
}

// Recursive
void recursiveDFS(Vertex cur, VertexVisitor visitor, HashSet<Vertex> visited) {
    if (!visited.contains(cur)) {
        visited.add(cur);
        visitor.visit(cur);
        for (Edge edge : getEdgesFrom(cur)) {
            recursiveDFS(edge.toVertex, visitor, visited);
        }
    }
}
```

---

## Dijkstra's Shortest Path

Finds shortest path from a start vertex to every other vertex in a **weighted, non-negative** graph. Uses a priority queue (min-heap by distance).

**Algorithm:** Initialize all distances to ∞, start vertex to 0. Each iteration: pop the unvisited vertex with smallest distance, relax its neighbors.

```java
// Uses PriorityQueue<PathVertexInfo> where PathVertexInfo implements Comparable by distance
info.get(startVertex).distance = 0.0;
while (!unvisited.isEmpty()) {
    PathVertexInfo cur = unvisited.poll();
    for (Edge edge : getEdgesFrom(cur.vertex)) {
        double alt = cur.distance + edge.weight;
        if (alt < info.get(edge.toVertex).distance) {
            // update distance + predecessor, re-add to queue
        }
    }
}
```

**Time complexity:** O((V + E) log V) with a binary heap.

> [!warning] Dijkstra fails with negative edge weights. Use Bellman-Ford instead.

---

## Bellman-Ford

Shortest path for graphs that **may have negative edge weights**. Detects negative cycles (returns null if found). Slower than Dijkstra: O(VE).

**Algorithm:** Relax all edges V-1 times. A V-th pass finding a shorter path means a negative cycle exists.

```java
info.get(startVertex).distance = 0.0;
for (int i = 0; i < info.size() - 1; i++) {        // V-1 passes
    for (Vertex v : getVertices()) {
        for (Edge edge : getEdgesFrom(v)) {
            double alt = info.get(v).distance + edge.weight;
            if (alt < info.get(edge.toVertex).distance) {
                info.get(edge.toVertex).distance = alt;
                info.get(edge.toVertex).predecessor = v;
            }
        }
    }
}
// Check for negative cycle: one more pass finds shorter path = negative cycle
```

---

## Comparison

| | BFS | DFS | Dijkstra | Bellman-Ford |
|--|-----|-----|----------|--------------|
| Graph type | Unweighted | Any | Weighted (non-neg) | Weighted (any) |
| Data structure | Queue | Stack/Recursion | Priority Queue | None |
| Time | O(V+E) | O(V+E) | O((V+E) log V) | O(VE) |
| Shortest path | Yes (unweighted) | No | Yes | Yes |
| Neg. weights | N/A | N/A | No | Yes |

---

---

## Topological Sort

Produces a linear ordering of vertices in a **directed acyclic graph (DAG)** such that for every edge X→Y, X appears before Y in the result.

**Algorithm (Kahn's):** Use incoming-edge counts. Push all zero-incoming-edge vertices to a stack. Each iteration: pop a vertex, add to result, decrement all its successors' counts; push any that reach 0.

```java
public List<Vertex> topologicalSort() {
    Stack<Vertex> noIncoming = new Stack<>();
    HashMap<Vertex, Integer> incomingCount = new HashMap<>();

    for (Map.Entry<Vertex, ArrayList<Edge>> entry : toEdges.entrySet()) {
        Vertex v = entry.getKey();
        int count = entry.getValue().size();
        incomingCount.put(v, count);
        if (count == 0) noIncoming.push(v);
    }

    ArrayList<Vertex> result = new ArrayList<>();
    while (!noIncoming.isEmpty()) {
        Vertex cur = noIncoming.pop();
        result.add(cur);
        for (Edge edge : fromEdges.get(cur)) {
            int newCount = incomingCount.get(edge.toVertex) - 1;
            incomingCount.put(edge.toVertex, newCount);
            if (newCount == 0) noIncoming.push(edge.toVertex);
        }
    }
    return result;
}
```

> [!note] Works only on DAGs. If the graph has a cycle, not all vertices will appear in the result.

---

## All-Pairs Shortest Path — Floyd-Warshall

Finds shortest paths between **all pairs** of vertices. Supports negative edge weights; does not support negative cycles.

**V×V matrix:** initialized with ∞ for all pairs, 0 on diagonal, edge weights where edges exist. Then iterate each vertex as an intermediate — if going through it improves a path, update the matrix.

```java
public ShortestPathMatrix allPairsShortestPath() {
    ShortestPathMatrix dist = new ShortestPathMatrix(getVertices());
    for (Vertex v : getVertices()) dist.set(v, v, 0.0);
    for (Edge e : getEdges()) dist.set(e.fromVertex, e.toVertex, e.weight);

    for (Vertex k : getVertices()) {                     // intermediate
        for (Vertex from : getVertices()) {
            for (Vertex to : getVertices()) {
                double via = dist.get(from, k) + dist.get(k, to);
                if (via < dist.get(from, to)) dist.set(from, to, via);
            }
        }
    }
    return dist;
}
```

**Time:** O(V³). ShortestPathMatrix is a `HashMap<Vertex, HashMap<Vertex, Double>>`.

---

## Minimum Spanning Tree — Kruskal's

Finds the subset of edges connecting all vertices with **minimum total weight**. Graph must be weighted and connected.

Uses a priority queue of edges (by weight) and a disjoint-set (union-find) of vertex sets. Pop the lowest-weight edge; if it connects two different sets, add it to the result and merge the sets.

```java
public List<Edge> minimumSpanningTree() {
    PriorityQueue<Edge> edgeQueue = new PriorityQueue<>(
        allEdges.size(), (e1, e2) -> Double.compare(e1.weight, e2.weight));
    edgeQueue.addAll(getEdges());
    VertexSetCollection vertexSets = new VertexSetCollection(getVertices());
    ArrayList<Edge> result = new ArrayList<>();

    while (!edgeQueue.isEmpty()) {
        Edge next = edgeQueue.remove();
        var set1 = vertexSets.getSet(next.fromVertex);
        var set2 = vertexSets.getSet(next.toVertex);
        if (set1 != set2) {
            result.add(next);
            vertexSets.merge(set1, set2);
        }
    }
    return result;
}
```

**Time:** O(E log E). `VertexSetCollection` maps each vertex to its current set; `merge()` remaps all vertices in both sets to the union.

---

## Comparison

| | BFS | DFS | Dijkstra | Bellman-Ford | Topo Sort | Floyd-Warshall | Kruskal's |
|--|-----|-----|----------|--------------|-----------|---------------|-----------|
| Graph type | Unweighted | Any | Weighted (≥0) | Weighted (any) | DAG | Weighted (any) | Weighted |
| Data structure | Queue | Stack | Priority Queue | None | Stack | Matrix | Priority Queue |
| Time | O(V+E) | O(V+E) | O((V+E)logV) | O(VE) | O(V+E) | O(V³) | O(E log E) |
| Shortest path | Yes (unweighted) | No | Yes (single src) | Yes (single src) | No | Yes (all pairs) | N/A |
| Neg. weights | N/A | N/A | No | Yes | N/A | Yes (no neg cycles) | N/A |

---

> [!gap] No notes on: Prim's MST algorithm, A* search, or graph cycle detection algorithms.
