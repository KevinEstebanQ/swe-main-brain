[[Searching Algorithms]] | [[Programming Languages]]
1. A depth-first search (DFS) is a traversal that visits a starting vertex, then visits every vertex along each path starting from that vertex to the path's end before backtracking.
```
interface VertexVisitor {
   public void visit(Vertex vertexToVisit);
}
```
```
class PrintVertexVisitor implements VertexVisitor {
   public void visit(Vertex vertex) {
      System.out.print(vertex.label + " ");
   }
}
```

```
public void depthFirstSearch(Vertex startVertex, 
   VertexVisitor visitor) {
   Stack<Vertex> vertexStack = new Stack<Vertex>();
   HashSet<Vertex> visitedSet = new HashSet<Vertex>();
   vertexStack.push(startVertex);
   
   while (vertexStack.size() > 0) {
      Vertex curVertex = vertexStack.pop();
      if (!visitedSet.contains(curVertex)) {
         visitor.visit(curVertex);
         visitedSet.add(curVertex);
         for (Edge edge : getEdgesFrom(curVertex)) {
            vertexStack.push(edge.toVertex);
         }
      }
   }
}
```
[RECURSIVE]
```
public void recursiveDFS(Vertex startVertex, VertexVisitor visitor) {
   HashSet<Vertex> visitedSet = new HashSet<Vertex>();
   recursiveDFS(startVertex, visitor, visitedSet);
}

public void recursiveDFS(Vertex currentVertex, VertexVisitor visitor,
   HashSet<Vertex> visitedSet) {
   
   if (!visitedSet.contains(currentVertex)) {
      visitedSet.add(currentVertex);
      visitor.visit(currentVertex);
      for (Edge edge : getEdgesFrom(currentVertex)) {
         recursiveDFS(edge.toVertex, visitor, visitedSet);
      }
   }
}
```