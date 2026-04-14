[[Java]] | [[Sorting Algorithms]]
1. A topological sort of a directed, acyclic graph produces a list of the graph's vertices such that for every edge from a vertex X to a vertex Y, X comes before Y in the list.
2. ```java
   public List<Vertex> topologicalSort() {
   // Initialize the result
   ArrayList<Vertex> result = new ArrayList<Vertex>();
      
   // Initialize a stack of vertices with no unprocessed incoming edges
   Stack<Vertex> noIncoming = new Stack<Vertex>();
      
   // Make a map: vertex => remaining incoming edge count
   HashMap<Vertex, Integer> incomingCountMap = new HashMap<>();
   for (Map.Entry<Vertex, ArrayList<Edge>> entry : toEdges.entrySet()) {
      // Add to the map
      Vertex vertex = entry.getKey();
      int inCount = entry.getValue().size();
      incomingCountMap.put(vertex, inCount);
         
      // If no incoming edges, also add to noIncoming
      if (0 == inCount) {
         noIncoming.push(vertex);
      }
   }
      
   // Iterate while 1 or more vertices remain in noIncoming
   while (noIncoming.size() > 0) {
      Vertex currentVertex = noIncoming.pop();
      result.add(currentVertex);
         
      // Get currentVertex's outgoing edges
      ArrayList<Edge> outgoing = fromEdges.get(currentVertex);
         
      // For each outgoing edge, decrement to-vertex's incoming count
      for (Edge edge : outgoing) {
         Vertex toVertex = edge.toVertex;
         int newCount = incomingCountMap.get(toVertex) - 1;
         incomingCountMap.put(toVertex, newCount);
            
         // If newCount is 0, add vertex to noIncoming
         if (0 == newCount) {
            noIncoming.push(toVertex);
         }
      }
   }
      
   return result;
}
   ```