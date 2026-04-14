[[Graphs]] | [[Programming Languages]]
1. A graph's minimum spanning tree is a subset of the graph's edges that connect all vertices in the graph together with the minimum sum of edge weights. The graph must be weighted and connected. A connected graph contains a path between every pair of vertices.
2. ![[Pasted image 20251130140147.png]]
3. ```
   class EdgeComparator implements Comparator<Edge> {
   public int compare(Edge edge1, Edge edge2) {
      if (edge1.weight > edge2.weight) {
         return 1;
      }
      else if (edge1.weight < edge2.weight) {
         return -1;
      }
      return 0;
   }
}
   ```
   // Stores a collection of vertex sets that collectively store all vertices in a 
// graph. Each vertex is in only one set.
class VertexSetCollection {
   private HashMap<Vertex, HashSet<Vertex>> vertexMap;
   
   public VertexSetCollection(Collection<Vertex> allVertices) {
      vertexMap = new HashMap<Vertex, HashSet<Vertex>>();
      for (Vertex vertex : allVertices) {
         HashSet<Vertex> vertexSet = new HashSet<Vertex>();
         vertexSet.add(vertex);
         vertexMap.put(vertex, vertexSet);
      }
   }
   
   // Gets the set containing the specified vertex
   public HashSet<Vertex> getSet(Vertex vertex) {
      return vertexMap.get(vertex);
   }
   
   // Merges two distinct sets from the collection. Remaps each vertex from the 
   // two sets to the merged set.
   public void merge(HashSet<Vertex> vertexSet1, HashSet<Vertex> vertexSet2) {
      // First create the union
      HashSet<Vertex> mergedSet = new HashSet<Vertex>(vertexSet1);
      mergedSet.addAll(vertexSet2);
      
      // Now remap all vertices in the merged set
      for (Vertex vertex : mergedSet) {
         vertexMap.put(vertex, mergedSet);
      }
   }
}

```
Kruskal's minimum spanning tree algorithm determines the subset of a graph's edges that connect all the graph's vertices with the minimum possible sum of edge weights. Kruskal's minimum spanning tree algorithm uses three collections:

- `edgeQueue`: A priority queue of edges, initially containing all graph edges. Edge weights are priorities.
- `resultList`: An ArrayList of edges comprising the minimum spanning tree, initially empty.
- `vertexSets`: A collection of vertex sets. Each set represents vertices connected by edges in `resultList`. Initially, `vertexSets` contains one set for each vertex.
-The algorithm executes while `edgeQueue` has at least one edge. In each iteration, the edge with the lowest weight is removed from the edge queue. If the removed edge connects two different vertex sets, then the edge is added to the resulting minimum spanning tree, and the two vertex sets are merged.

```
public List<Edge> minimumSpanningTree() {
   Collection<Edge> allEdges = getEdges();
   PriorityQueue<Edge> edgeQueue = new PriorityQueue<Edge>(
      allEdges.size(), new EdgeComparator());
   edgeQueue.addAll(allEdges);
   VertexSetCollection vertexSets = new VertexSetCollection(
      getVertices());
   ArrayList<Edge> resultList = new ArrayList<Edge>();
   
   while (edgeQueue.size() > 0) {
      Edge nextEdge = edgeQueue.remove();
      var set1 = vertexSets.getSet(nextEdge.fromVertex);
      var set2 = vertexSets.getSet(nextEdge.toVertex);
      if (set1 != set2) {
         resultList.add(nextEdge);
         vertexSets.merge(set1, set2);
      }
   }   
   return resultList;
}
```
