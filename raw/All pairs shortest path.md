[[Shortest path]] | [[Java]]
1. An all pairs shortest path algorithm determines the shortest path between all possible pairs of vertices in a graph. For a graph with V vertices, a V x V matrix represents the shortest path lengths between all vertex pairs in the graph. Each row corresponds to a start vertex, and each column in the matrix corresponds to a terminating vertex for each path. Ex: The matrix entry at row F and column T represents the shortest path length from vertex F to vertex T.
```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;

// Represents a square matrix that stores a shortest path length for every
// possible (Vertex, Vertex) pair.
class ShortestPathMatrix {
   private HashMap<Vertex, HashMap<Vertex, Double>> matrix;
   private ArrayList<Vertex> vertices;
   
   public ShortestPathMatrix(Collection<Vertex> allVertices) {
      
      // Create an ArrayList from the collection of vertices
      vertices = new ArrayList(allVertices);
      
      // Sort vertices by label so that print()'s output is easy to read
      vertices.sort((Vertex v1, Vertex v2) -> v1.label.compareTo(v2.label));
      
      matrix = new HashMap<>();
      
      // Initialize matrix entries to infinity
      for (Vertex fromVertex : allVertices) {
         HashMap<Vertex, Double> row = new HashMap<>();
         for (Vertex toVertex : allVertices) {
            row.put(toVertex, Double.POSITIVE_INFINITY);
         }
         
         matrix.put(fromVertex, row);
      }
   }
   
   public double get(Vertex fromVertex, Vertex toVertex) {
      return matrix.get(fromVertex).get(toVertex);
   }
   
   public void set(Vertex fromVertex, Vertex toVertex, double distance) {
      matrix.get(fromVertex).put(toVertex, distance);
   }
}
```
	1. `Floyd-Warshall algorithm
1. The Floyd-Warshall all-pairs shortest path algorithm generates a V x V matrix of values representing the shortest path lengths between all vertex pairs in a graph. Graphs with cycles and negative edge weights are supported, but the graph must not have any negative cycles. A negative cycle is a cycle with edge weights that sum to a negative value. Because a negative cycle could be traversed repeatedly, lowering the path length each time, determining a shortest path between two vertices in a negative cycle is not possible.

The Floyd-Warshall algorithm initializes the shortest path lengths matrix in three steps.

1. Every entry is assigned with infinity.
2. Each entry representing the path from a vertex to itself is assigned with 0.
3. For each edge from X to Y in the graph, the matrix entry for the path from X to Y is initialized with the edge's weight.

The algorithm then iterates through every vertex in the graph. For each vertex X, the shortest path lengths for all vertex pairs are recomputed by considering vertex X as an intermediate vertex. For each matrix entry representing A to B, existing matrix entries are used to compute the length of the path from A through X to B. If this path length is less than the current shortest path length, then the corresponding matrix entry is updated.
```java
public ShortestPathMatrix allPairsShortestPath() {
   Collection<Vertex> allVertices = getVertices();
   Collection<Edge> allEdges = getEdges();
   
   // Initialize the matrix
   ShortestPathMatrix distMatrix = new ShortestPathMatrix(allVertices);
      
   // Set each distance for vertex to same vertex to 0
   for (Vertex vertex : allVertices) {
      distMatrix.set(vertex, vertex, 0.0);
   }
      
   // Finish matrix initialization
   for (Edge edge : allEdges) {
      distMatrix.set(edge.fromVertex, edge.toVertex, edge.weight);
   }
      
   // Loop through vertices
   for (Vertex kVertex : allVertices) { // main loop
      for (Vertex fromVertex : allVertices) {
         for (Vertex toVertex : allVertices) {
            double currentLength = distMatrix.get(fromVertex, toVertex);
            double possibleLength = distMatrix.get(fromVertex, kVertex) +
               distMatrix.get(kVertex, toVertex);
            if (possibleLength < currentLength) {
               distMatrix.set(fromVertex, toVertex, possibleLength);
            }
         }
      }
   }

   return distMatrix;
}
public List<Edge> reconstructPath(Vertex startVertex, Vertex endVertex, 
   ShortestPathMatrix matrix) {
      
   ArrayList<Edge> path = new ArrayList<Edge>();
   
   Vertex currentVertex = endVertex;
   while (currentVertex != startVertex) {
      Collection<Edge> incomingEdges = getEdgesTo(currentVertex);
      
      boolean foundNext = false;
      for (Edge currentEdge : incomingEdges) {
         double expected = matrix.get(startVertex, currentVertex) - currentEdge.weight;
         double actual = matrix.get(startVertex, currentEdge.fromVertex);
         if (expected == actual) {
            // Update current vertex
            currentVertex = currentEdge.fromVertex;
            
            // Append currentEdge to path. The normal algorithm prepends, but
            // appending also works, provided the path is reversed before returning.
            path.add(currentEdge);
            
            // The next vertex in the path was found
            foundNext = true;
            
            // The correct incoming edge was found, so break the inner loop
            break;
         }
      }
      
      if (!foundNext) {
         // Return an empty list
         path.clear();
         return path;
      }
   }
   
   // Edges were append in reverse, so reverse path before returning     
   Collections.reverse(path);
   
   return path;
}
```