[[Shortest path]] | [[Java]]
1. determines the shortest path from a start vertex to each vertex in a graph. For each vertex, the Bellman-Ford algorithm determines the vertex's distance and predecessor. A vertex's distance is the shortest path distance from the start vertex. A vertex's predecessor references the previous vertex along the shortest path from the start vertex.
2. ```
   class PathVertexInfo {
   public Vertex vertex;
   public double distance;
   public Vertex predecessor;
   
   public PathVertexInfo(Vertex vertex) {
      this.vertex = vertex;
      distance = Double.POSITIVE_INFINITY;
      predecessor = null;
   }
}
   ```
   HashMap<Vertex, PathVertexInfo> bellmanFord(Vertex startVertex) {
   HashMap<Vertex, PathVertexInfo> info = new HashMap<>();
   for (Vertex currentVertex : getVertices()) {
      info.put(currentVertex, new PathVertexInfo(currentVertex));
   }
   
   // startVertex has a distance of 0 from itself
   info.get(startVertex).distance = 0.0;
   
   for (int i = 0; i < info.size() - 1; i++) {      // Main loop
      for (Vertex currentVertex : getVertices()) { 
         for (Edge edge : getEdgesFrom(currentVertex)) {
            Vertex adjacentVertex = edge.toVertex;
            double alternativePathDistance = 
               info.get(currentVertex).distance + edge.weight;
            
            PathVertexInfo adjacentInfo = info.get(adjacentVertex);
            if (alternativePathDistance < adjacentInfo.distance) {
               adjacentInfo.distance = alternativePathDistance;
               adjacentInfo.predecessor = currentVertex;
            }
         }
      }
   }
   
   // Check for a negative edge weight cycle (omitted)
}

// Check for a negative edge weight cycle
for (Vertex currentVertex : getVertices()) {
   for (Edge edge : getEdgesFrom(currentVertex)) {
      Vertex adjacentVertex = edge.toVertex;
      double altDistance = 
         info.get(currentVertex).distance + edge.weight;
      
      // If a shorter path to adjacentVertex is still 
      // found then a negative edge weight cycle exists
      if (altDistance < info.get(adjacentVertex).distance) {
         return null;
      }
   }
}

return info;