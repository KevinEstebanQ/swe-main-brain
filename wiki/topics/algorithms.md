---
title: Algorithms & Data Structures
type: topic
tags: [algorithms, dsa, sorting, graphs, searching]
sources: [algorithms-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Algorithms & Data Structures

Hub page. All algorithm notes are from university coursework (Java). See [[topics/python]] for Python-side implementations (currently absent — gap).

> [!warning] Per profile: dynamic programming and recursive thinking are a known weak area. This topic should be an active study thread, especially for job interviews.

---

## Subtopics

- [[concepts/sorting-algorithms]] — Selection, Insertion, Merge, Quick Sort with Java code + complexity table
- [[concepts/graph-algorithms]] — BFS, DFS, Dijkstra's, Bellman-Ford with Java code

---

## Complexity Quick Reference

| Algorithm | Time (avg) | Space | Notes |
|-----------|-----------|-------|-------|
| Selection Sort | O(n²) | O(1) | Always n² comparisons |
| Insertion Sort | O(n²) | O(1) | O(n) best on nearly-sorted |
| Merge Sort | O(n log n) | O(n) | Stable; always n log n |
| Quick Sort | O(n log n) | O(log n) | In-place; O(n²) worst case |
| BFS | O(V+E) | O(V) | Shortest path unweighted |
| DFS | O(V+E) | O(V) | Cycle detection, topological sort |
| Dijkstra | O((V+E) log V) | O(V) | Non-negative weights only |
| Bellman-Ford | O(VE) | O(V) | Handles negative weights |

---

## Gaps (Priority Order for Interview Prep)

> [!gap] **Dynamic Programming** — no coverage. Critical for interviews. Common patterns: 0/1 knapsack, longest common subsequence, coin change, edit distance, fibonacci with memoization.

> [!gap] **Recursion fundamentals** — no dedicated notes. Base cases, recursive tree visualization, tail recursion.

> [!gap] **Data structures** — no notes on: hash maps (collision resolution), heaps/priority queues, tries, segment trees, union-find. All appear in interview problems.

> [!gap] **Python implementations** — all algorithm notes are Java. Need Python versions for practical interview use (`leetcode` problems in Python).

> [!gap] **Remaining graph algorithms not yet integrated:** Topological Sort, All-Pairs Shortest Path (Floyd-Warshall), Minimum Spanning Tree (Prim's/Kruskal's) — all in raw sources.
