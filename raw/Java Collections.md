Java Collections Framework Overview

- Collections are groups of objects used to store, retrieve, manipulate, and communicate aggregate data.
- The JCF provides a set of classes and interfaces designed for different collection needs.

Types of Collections in Java

- List: An ordered collection that allows duplicates; common implementations are ArrayList and LinkedList.
- Set: An unordered collection that disallows duplicates; common implementations are HashSet and TreeSet.
- Map: An unordered collection of unique key-value pairs; common implementations are HashMap and TreeMap.

Using Lists: ArrayList and LinkedList

- ArrayList uses a dynamic array, offering fast random access but slower insertions/removals in the middle.
- LinkedList uses a doubly linked list, allowing efficient insertions/removals but slower indexed access.

Using Sets: HashSet and TreeSet

- HashSet does not maintain order and allows null values.
- TreeSet maintains sorted order and does not allow null values.

Using Maps: HashMap and TreeMap

- HashMap allows null values and does not guarantee order.
- TreeMap maintains keys in sorted order and also allows null values.

The course item includes example code snippets demonstrating how to create and manipulate these collections in Java.

### Types of Java collections
![[Pasted image 20260426181442.png]]

1. `// Sort the ArrayList by age using a Comparator`
2. `Collections.sort(todoList, new Comparator<Task>() {`
3. `@Override`
4. `public int compare(Task t1, Task t2) {`
5. `return Integer.compare(t2.getPriority(), t1.getPriority());`
6. `}`
7. `});`
8. `System.out.println("Tasks sorted by priority (High to Low):");`
9. `todoList.forEach(task -> System.out.println(task));`
10. `}`
11. `// Exit the program if the user enters any other key`
12. `else {`
13. `break;`
14. `}`
15. `}`