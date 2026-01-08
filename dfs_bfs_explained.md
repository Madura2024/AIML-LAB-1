# DFS vs BFS Visualization

## The Graph
Let's consider a simple tree-like graph for comparison:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
    C --- G((G))
```

## Depth First Search (DFS)
DFS explores as far as possible along each branch before backtracking. It dives **deep** into the graph.

**Traversal Order:** A -> B -> D -> E -> C -> F -> G

```mermaid
graph TD
    subgraph DFS Traversal
    A1((1. A)) --> B1((2. B))
    B1 --> D1((3. D))
    D1 -.-> E1((4. E))
    E1 -.-> C1((5. C))
    C1 --> F1((6. F))
    F1 -.-> G1((7. G))
    end
    style A1 fill:#f9f,stroke:#333
    style B1 fill:#f9f,stroke:#333
    style D1 fill:#f9f,stroke:#333
```

## Breadth First Search (BFS)
BFS explores all neighbor nodes at the present depth prior to moving on to the nodes at the next depth level. It spreads **wide** across the graph.

**Traversal Order:** A -> B -> C -> D -> E -> F -> G

```mermaid
graph TD
    subgraph BFS Traversal
    A2((1. A)) --> B2((2. B))
    A2 --> C2((3. C))
    B2 --> D2((4. D))
    B2 --> E2((5. E))
    C2 --> F2((6. F))
    C2 --> G2((7. G))
    end
    style A2 fill:#bbf,stroke:#333
    style B2 fill:#bbf,stroke:#333
    style C2 fill:#bbf,stroke:#333
```
