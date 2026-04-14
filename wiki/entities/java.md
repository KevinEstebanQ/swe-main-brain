---
title: Java
type: entity
tags: [java, programming-language, oop, algorithms]
sources: [algorithms-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Java

Statically typed, object-oriented language. Used in university coursework for data structures and algorithms. See [[concepts/graph-algorithms]], [[concepts/sorting-algorithms]], [[topics/algorithms]].

---

## Key Patterns (from DS&A coursework)

### Comparator Interface

Used to define custom sort order for `PriorityQueue`, `Collections.sort`, etc.

```java
class InventoryItemReversePriceComparer implements Comparator<InventoryItem> {
    public int compare(InventoryItem item1, InventoryItem item2) {
        if (item1.price > item2.price) return -1;
        if (item1.price < item2.price) return 1;
        return 0;
    }
}
```

### Swap Helper

```java
private static void swap(int[] A, int index1, int index2) {
    int temp = A[index1];
    A[index1] = A[index2];
    A[index2] = temp;
}
```

### Collections Used in Algorithms

| Collection | Use case |
|-----------|---------|
| `HashMap<K, V>` | O(1) key-value lookups; vertex maps in graphs |
| `HashSet<T>` | O(1) membership test; visited sets in BFS/DFS |
| `PriorityQueue<T>` | Min-heap; Dijkstra's, Kruskal's |
| `Stack<T>` | DFS iterative, Topological sort |
| `ArrayList<T>` | Dynamic arrays; adjacency lists |
| `LinkedList<T>` | BFS queue |

---

## Bootstrap (Django Integration)

Bootstrap 5 CSS framework for responsive UI in Django templates:

```html
<!-- In <head> -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<!-- Before </body> -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.min.js"></script>
```

Common classes: `btn btn-primary`, `container`, `row`, `col-md-6`, `table table-striped`, `navbar`, `card`.

---

> [!gap] Stub — only DS&A algorithm implementations from university coursework. No notes on: Java web frameworks (Spring Boot), Java OOP patterns, JVM internals, Maven/Gradle build tools, or Java streams/lambdas.
