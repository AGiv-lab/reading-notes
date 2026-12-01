# Reading 35: Implementation — Graphs

## WHY — Why Use Graphs?

Graphs help us represent relationships between different pieces of information.

For example, a transportation network connects cities through roads. Graphs allow us to represent these connections and determine possible routes between locations.

Other examples include:

- Social media connections
- Computer networks
- Airline routes
- Navigation systems

## WHAT — What Is a Graph?

A graph is a non-linear data structure consisting of vertices and edges.

### Vocabulary

- **Vertex (Node):** An individual point in a graph.
- **Edge:** A connection between two vertices.
- **Neighbor:** A vertex directly connected to another vertex.
- **Degree:** The number of edges connected to a vertex in an undirected graph.
- **Directed Graph:** A graph with connections that have a direction.
- **Undirected Graph:** A graph with connections that work in both directions.
- **Weighted Graph:** A graph whose edges contain values, such as distance, time, or cost.
- **Cycle:** A path that returns to its starting vertex without repeating other vertices.

## HOW — Transportation Network Example

Imagine four Oregon cities connected by roads.

- Portland
- Salem
- Bend
- Eugene

Each city represents a vertex, and each road connection represents an edge.

### Graph Visualization

```text
Portland
    |
  Salem ----- Bend
    |
  Eugene
```

This is a simplified example of an undirected graph.

### Adjacency List

An adjacency list identifies the neighbors connected to each vertex.

```javascript
const graph = {
  Portland: ["Salem"],
  Salem: ["Portland", "Bend", "Eugene"],
  Bend: ["Salem"],
  Eugene: ["Salem"]
};

console.log(graph.Salem);
```

Output:

```javascript
["Portland", "Bend", "Eugene"]
```

## Graph Traversal

There are two common ways to explore a graph.

### Breadth-First Search (BFS)

Visits neighboring vertices before moving farther away from the starting vertex.

### Depth-First Search (DFS)

Explores one branch as far as possible before backtracking.

Both algorithms can use a visited collection to prevent repeatedly visiting the same vertices.

## Big O

When using an adjacency list:

- BFS Time Complexity: O(V + E)
- DFS Time Complexity: O(V + E)

V represents the number of vertices.

E represents the number of edges.

## Key Takeaway

Graphs represent relationships between data. Vertices represent individual items, while edges represent their connections. Graphs can help us understand networks, explore relationships, and find possible paths.

## Resource

[Code 401 — Graphs](https://gicw.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html)