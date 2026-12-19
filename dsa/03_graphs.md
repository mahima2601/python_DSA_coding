# 03 — Graphs

Representations · BFS/DFS · Cycles · Topological sort · Union-Find · Shortest paths · MST

> **Highest-value chapter for an SRE.** Service dependency graphs, DAG-ordered deploys,
> network reachability, blast-radius analysis, latency routing — that's all this file.
> Your deployment agent's ordering problem *is* topological sort.

---

# 1. Terminology

| Term | Meaning |
|---|---|
| Vertex / node | an entity (a server, a task, a city) |
| Edge | a connection between two vertices |
| Directed | edges have direction (A→B ≠ B→A); e.g. "A depends on B" |
| Undirected | edges go both ways; e.g. "A is networked with B" |
| Weighted | edges carry a cost (latency, distance, price) |
| Degree | number of edges on a vertex (in-degree / out-degree if directed) |
| Path / cycle | sequence of vertices; a cycle returns to its start |
| **DAG** | Directed Acyclic Graph — dependencies, build systems, schedulers |
| Connected component | a maximal group of mutually reachable vertices |
| Dense / sparse | E ≈ V² / E ≈ V |

A **tree is a special graph**: connected, undirected, acyclic, V−1 edges.

---

# 2. Representations 🔥 (pick the right one out loud)

Given V vertices and E edges:

### Adjacency list — the default
```python
from collections import defaultdict
g = defaultdict(list)
g[u].append(v)                 # directed
# g[v].append(u)               # add this line for undirected
```
Space **O(V + E)**. Iterating a node's neighbours is O(degree). Best for **sparse** graphs,
which is almost every real graph.

### Adjacency matrix
```python
m = [[0] * V for _ in range(V)]
m[u][v] = 1                    # or the weight
```
Space **O(V²)**. Edge existence check is **O(1)**, but listing a node's neighbours is O(V).
Use when the graph is **dense**, tiny, or you need constant-time edge lookups
(and Floyd–Warshall needs it anyway).

### Edge list
```python
edges = [(w, u, v), ...]
```
Space O(E). Useless for traversal, perfect for **Kruskal's MST** and **Bellman-Ford**, which
just want to iterate over all edges.

| | Adjacency list | Adjacency matrix |
|---|---|---|
| Space | O(V+E) ✅ | O(V²) |
| Is edge (u,v) present? | O(degree) | **O(1)** ✅ |
| Iterate neighbours of u | **O(degree)** ✅ | O(V) |
| Best for | sparse (most real graphs) | dense, small V |

### 🔥 A 2-D grid *is* a graph
Half of all "graph" interview questions are grids in disguise. The cell `(r, c)` is a vertex;
its neighbours are the four adjacent cells:
```python
DIRS = [(0, 1), (1, 0), (0, -1), (-1, 0)]        # add diagonals for 8-directional
for dr, dc in DIRS:
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
        ...
```
If you see *"islands"*, *"regions"*, *"flood fill"*, *"rotting oranges"*, *"shortest path in a
maze"* — it's a graph traversal on a grid.

---

# 3. BFS vs DFS 🔥

Both visit every vertex once: **O(V + E)** time, O(V) space. The difference is *order*, and
it decides which problems they solve.

### BFS — queue, level by level
```python
from collections import deque

def bfs(start, graph):
    visited = {start}                     # mark on ENQUEUE, not on dequeue ⚠️
    q = deque([start])
    steps = 0
    while q:
        for _ in range(len(q)):           # one full level
            node = q.popleft()
            for nb in graph[node]:
                if nb not in visited:
                    visited.add(nb)
                    q.append(nb)
        steps += 1                        # distance in EDGES from start
    return visited
```
> ⚠️ Mark visited when you **enqueue**. Marking on dequeue lets a node get queued many times
> and blows up to exponential work — a very common bug.

### DFS — stack or recursion, go deep first
```python
def dfs(node, graph, visited):
    if node in visited: return
    visited.add(node)
    for nb in graph[node]:
        dfs(nb, graph, visited)

def dfs_iterative(start, graph):          # when depth could exceed ~1000
    visited, stack = set(), [start]
    while stack:
        node = stack.pop()
        if node in visited: continue
        visited.add(node)
        stack.extend(graph[node])
```

### When to use which
| Use **BFS** when | Use **DFS** when |
|---|---|
| **shortest path in an UNWEIGHTED graph** ⭐ | exploring all paths / combinations |
| level-by-level processing | cycle detection in a directed graph |
| "minimum number of steps/moves" | topological sort |
| the answer is likely near the start | connected components (either works) |
| multi-source spread (rotting oranges, fire) | backtracking problems |
| | the recursion is simply easier to write |

**Memorise:** *"Shortest path, unweighted → BFS. Weighted → Dijkstra."* That one sentence
answers a huge share of graph questions.

**Multi-source BFS** — push *all* starting points into the queue before the loop. That's the
whole trick for "rotting oranges" and "distance to nearest X".

---

# 4. Cycle detection

### Undirected graph
DFS carrying the parent; if you meet a visited node that isn't your parent, that's a cycle.
(Or use union-find: an edge joining two vertices already in the same set closes a cycle.)

### Directed graph — needs three states 🔥
```python
WHITE, GRAY, BLACK = 0, 1, 2          # unvisited, in-progress, finished

def has_cycle(graph, n):
    state = [WHITE] * n
    def dfs(u):
        state[u] = GRAY
        for v in graph[u]:
            if state[v] == GRAY: return True      # back edge → cycle
            if state[v] == WHITE and dfs(v): return True
        state[u] = BLACK
        return False
    return any(state[u] == WHITE and dfs(u) for u in range(n))
```
The GRAY state means "on the current recursion path". Hitting GRAY = you looped back on
yourself. Hitting BLACK is fine — that branch is already fully explored.

**Real-world framing:** this is exactly *"is there a circular dependency between services?"*

---

# 5. 🔥 Topological Sort (DAGs)

A linear ordering where every edge u→v puts u before v. **Only exists if there's no cycle.**
This is dependency resolution: build systems, package managers, task schedulers, course
prerequisites — and **your deployment agent deciding service start order**.

### Kahn's algorithm (BFS-based) — also detects cycles
```python
from collections import deque, defaultdict

def topo_sort(n, edges):                     # edges: [(u, v)] meaning u before v
    graph = defaultdict(list)
    indegree = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1

    q = deque([i for i in range(n) if indegree[i] == 0])   # no dependencies
    order = []
    while q:
        node = q.popleft()
        order.append(node)
        for nb in graph[node]:
            indegree[nb] -= 1                # "dependency satisfied"
            if indegree[nb] == 0:
                q.append(nb)

    return order if len(order) == n else []  # short ⇒ a cycle exists
```
**O(V + E).** The `len(order) != n` check is the cycle detection — say that explicitly.

**DFS version:** run DFS, push each node onto a list *after* exploring all its descendants
(postorder), then reverse. Same complexity; Kahn's is easier to explain and gives cycle
detection for free.

**Bonus:** each "level" popped from the queue is a set of tasks with no remaining
dependencies — i.e. **things you can deploy in parallel**. That framing lands well in an SRE
interview.

---

# 6. 🔥 Union-Find / Disjoint Set Union (DSU)

### What it is
Tracks a partition of elements into disjoint sets, answering *"are these two in the same
group?"* and merging groups — both in near-O(1).

### How it works
Each set is a tree; every element points to a parent, and the root identifies the set.
Two optimisations make it fast:
- **Path compression** — during `find`, repoint every node directly at the root.
- **Union by rank/size** — always attach the smaller tree under the larger, keeping trees flat.

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n                       # number of components

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]   # path compression
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                     # already connected ⇒ this edge makes a cycle
        if self.rank[ra] < self.rank[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        if self.rank[ra] == self.rank[rb]:
            self.rank[ra] += 1
        self.count -= 1
        return True
```

**Complexity:** O(α(n)) amortised per operation — α is the inverse Ackermann function, which
is ≤ 4 for any input you'll ever see. Effectively constant.

### When to use
- Counting **connected components** in an undirected graph.
- **Cycle detection** in an undirected graph (a union that returns False closes a cycle).
- **Kruskal's MST.**
- Dynamic connectivity: "are these two hosts in the same network partition *now*?"
- Grid problems where regions merge (number of islands II, accounts merge, redundant connection).

### DSU vs BFS/DFS for components
Both find components. **DFS/BFS needs the whole graph up front; DSU handles edges arriving
one at a time (streaming/dynamic).** That's the distinguishing answer.

---

# 7. Shortest paths — pick the right algorithm 🔥

| Algorithm | Graph | Complexity | Use when |
|---|---|---|---|
| **BFS** | unweighted | O(V+E) | all edges cost the same ⭐ |
| **Dijkstra** | weighted, **non-negative** | O((V+E) log V) with a heap | the standard "cheapest/fastest route" ⭐ |
| **Bellman–Ford** | weighted, **negative edges OK** | O(V·E) | negative weights, or **detecting negative cycles** |
| **Floyd–Warshall** | weighted, all pairs | O(V³) | small V (≤ ~400), need *every* pair |
| **A\*** | weighted + heuristic | ≤ Dijkstra | you have a distance estimate (maps, games) |
| **Topological + DP** | **DAG** only | O(V+E) | DAGs — beats Dijkstra, handles negatives |

### Dijkstra
```python
import heapq
def dijkstra(graph, start, n):              # graph: u -> [(v, weight)]
    dist = [float('inf')] * n
    dist[start] = 0
    pq = [(0, start)]                       # (distance, node)
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:                     # stale entry — skip (lazy deletion)
            continue
        for v, w in graph[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist
```
**Why non-negative only:** Dijkstra finalises a node the first time it's popped, assuming no
later path can be cheaper. A negative edge could make one cheaper afterwards, breaking that
assumption. That's the standard interview answer — know it verbatim.

**SRE framing:** Dijkstra over a latency-weighted graph = choosing the lowest-latency route.
Bellman–Ford's negative-cycle detection = arbitrage/loop detection in routing.

---

# 8. Minimum Spanning Tree (MST)

Connect **all** vertices with the minimum total edge weight, no cycles (V−1 edges).
Real-world: laying cable/network links at minimum cost, clustering.

| | Kruskal | Prim |
|---|---|---|
| Idea | sort all edges, greedily add any that doesn't form a cycle (**DSU**) | grow one tree, always take the cheapest edge leaving it (**heap**) |
| Complexity | O(E log E) | O(E log V) |
| Best for | **sparse** graphs, edge list given | **dense** graphs |

```python
def kruskal(n, edges):                       # edges: [(weight, u, v)]
    dsu, total, used = DSU(n), 0, 0
    for w, u, v in sorted(edges):
        if dsu.union(u, v):                  # False ⇒ would create a cycle
            total += w
            used += 1
            if used == n - 1: break
    return total if used == n - 1 else -1    # -1 ⇒ graph is disconnected
```

---

# 9. Recognising graph problems

If you see any of these, it's a graph:

| Phrase in the problem | Technique |
|---|---|
| "connected", "reachable", "network", "friend circles" | DFS/BFS or DSU |
| "shortest path", "minimum steps/moves" (unweighted) | **BFS** |
| "cheapest/fastest path" with costs | **Dijkstra** |
| "order of tasks", "prerequisites", "dependencies", "build order" | **topological sort** |
| "is there a circular dependency" | cycle detection (GRAY/BLACK, or Kahn's short output) |
| "number of islands/regions/provinces" | DFS/BFS on a grid, or DSU |
| "spread over time", "rot", "infect", "distance to nearest" | **multi-source BFS** |
| "merge accounts/groups as edges arrive" | **union-find** |
| "connect everything at minimum cost" | **MST** |
| "all pairs" with small V | Floyd–Warshall |

### Interview questions
- *BFS vs DFS — when each?* (know the table in §3)
- *Detect a cycle in a directed vs undirected graph* — three-colour DFS vs parent-tracking/DSU.
- *Course Schedule I & II* — cycle detection, then topological order.
- *Number of Islands* — the canonical grid DFS/BFS.
- *Clone Graph* — DFS + a hash map from old node to new node.
- *Why does Dijkstra fail with negative weights?*
- *Adjacency list vs matrix — which and why?*
- *How would you detect a circular dependency between microservices?* — say topological sort
  out loud; it's the answer they want and it shows you connect theory to the job.
