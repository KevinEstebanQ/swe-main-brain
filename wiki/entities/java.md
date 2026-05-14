---
title: Java
type: entity
tags: [java, programming-language, oop, jvm, jdbc, algorithms, collections]
sources: [algorithms-notes, java-coursework-notes, java-collections-notes, java-spring-notes]
created: 2026-04-14
updated: 2026-05-13
---

# Java

Statically typed, object-oriented language. Compiles to platform-independent bytecode executed by the [[JVM]]. Core ecosystem: JDK → JRE → JVM. See [[concepts/java-oop]] for OOP patterns, [[concepts/graph-algorithms]], [[concepts/sorting-algorithms]], [[topics/algorithms]], [[entities/spring]] for the Spring framework ecosystem.

---

## Ecosystem: JDK / JRE / JVM

| Component | Contains | Use |
|-----------|---------|-----|
| **JDK** (Java Development Kit) | JRE + `javac` compiler + debugger + APIs | Building and compiling Java apps |
| **JRE** (Java Runtime Environment) | JVM + core libraries | Running apps without development tools |
| **JVM** (Java Virtual Machine) | Bytecode interpreter + garbage collector | Platform-independent execution; manages heap memory |

- JVM converts bytecode → machine code; handles garbage collection automatically.
- JRE is the "furnished room": runs programs, no tools to build them.

Supporting ecosystem: build tools (**Maven**, **Gradle**) automate compile/package/dependency; IDEs: IntelliJ IDEA, Eclipse, NetBeans; frameworks: Spring Boot (enterprise web), Hibernate (ORM); app servers: Tomcat, JBoss; test frameworks: JUnit, TestNG.

---

## Development Workflow

```bash
# Compile Java file to a destination folder
javac -d <dest_folder> <File.java>

# Add current working directory's classes/ to CLASSPATH
export CLASSPATH=$CLASSPATH:/$PWD/classes

# Run a compiled class
java ClassName

# Bash alias shortcut
alias setClassPath='export CLASSPATH=$CLASSPATH:/$PWD/classes'
```

---

## Code Structure & Packages

- Each public class lives in its own `.java` file named exactly after the class.
- `package` declaration at top of file; must match the folder structure.
- Packages group related classes, prevent naming conflicts, and control visibility.
- Convention: reverse-domain naming (`com.company.module`).
- `import` to include classes; prefer specific imports over wildcards.

### Common Standard Library Packages

| Package | Contents |
|---------|---------|
| `java.lang` | `String`, `Math`, `System` — auto-imported |
| `java.util` | `ArrayList`, `HashMap`, `Collections` |
| `java.io` | File I/O classes |
| `java.net` | Networking |
| `java.sql` | JDBC database connectivity |
| `java.time` | Modern date/time API |

---

## Exception Handling

Three categories:
- **Checked exceptions** — verified at compile time; must be declared (`throws`) or caught. Example: `IOException`, `InterruptedException`.
- **Unchecked exceptions** — not checked at compile time; indicate programming bugs. Example: `NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`.
- **Errors** — serious JVM-level conditions; generally don't catch. Example: `OutOfMemoryError`, `StackOverflowError`.

```java
try {
    // code that may throw
} catch (SpecificException e) {
    // handle
} catch (AnotherException | YetAnother e) {  // multi-catch block
    // handle both types the same way
} finally {
    // always executes — use for resource cleanup
}
```

Custom exceptions: extend an existing exception class (checked or unchecked) to represent app-specific conditions.

---

## JDBC (Database Connectivity)

JDBC lives in `java.sql`. Always close connections in `finally` (or use try-with-resources). See [[concepts/sql]] for SQL query patterns.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DatabaseExample {
    public static void main(String[] args) {
        Connection connection = null;
        try {
            connection = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/mydb", "user", "password");
            // Perform database operations
        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        } finally {
            try {
                if (connection != null) {
                    connection.close();
                }
            } catch (SQLException e) {
                System.out.println("Error closing connection: " + e.getMessage());
            }
        }
    }
}
```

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

## Java Collections Framework (JCF)

`java.util` — groups of objects for storing, retrieving, manipulating aggregate data.

### Core Interfaces

| Interface | Ordered? | Duplicates? | Common Implementations |
|-----------|----------|-------------|----------------------|
| `List` | Yes | Yes | `ArrayList`, `LinkedList` |
| `Set` | No | No | `HashSet`, `TreeSet` |
| `Map` | No (keys unique) | Values yes | `HashMap`, `TreeMap` |

### List: ArrayList vs LinkedList

| | `ArrayList` | `LinkedList` |
|-|------------|-------------|
| Backing structure | Dynamic array | Doubly linked list |
| Random access `get(i)` | O(1) fast | O(n) slow |
| Insert/remove (middle) | O(n) slow | O(1) fast |
| Use when | Index access dominant | Frequent insert/remove at ends |

### Set: HashSet vs TreeSet

| | `HashSet` | `TreeSet` |
|-|-----------|-----------|
| Order | Unordered | Sorted (natural order) |
| Null values | Allowed | Not allowed |

### Map: HashMap vs TreeMap

| | `HashMap` | `TreeMap` |
|-|-----------|-----------|
| Key order | Unordered | Keys sorted |
| Null keys | Allowed | Not allowed |

### Sorting a Collection

```java
// Sort with a Comparator (e.g., tasks by priority descending)
Collections.sort(todoList, new Comparator<Task>() {
    @Override
    public int compare(Task t1, Task t2) {
        return Integer.compare(t2.getPriority(), t1.getPriority());
    }
});

// Lambda shorthand (Java 8+)
todoList.sort((t1, t2) -> Integer.compare(t2.getPriority(), t1.getPriority()));
```

---

> [!gap] Remaining gaps: Maven/Gradle build config, Java streams + lambdas, Java concurrency (threads, synchronized, ExecutorService), Java generics deep-dive, try-with-resources pattern. Spring covered in [[entities/spring]].
