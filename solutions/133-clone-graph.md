# 133 — Clone Graph  [Medium]

- **Pattern(s):** Graph traversal (DFS) · two-pass deep copy
- **Date solved:** 2026-06-23
- **LeetCode:** https://leetcode.com/problems/clone-graph/
- **Rating:** ⭐⭐⭐⭐  ·  **Solved unaided?** Reasoned through with coaching (cycles + object-vs-value insight), final code written independently
- **Time/Space:** O(V + E) / O(V)

## Problem (1-line)
Return a deep copy of a connected undirected graph — new `Node` objects, same structure.

## My Solution
```javascript
var cloneGraph = function(node) {
    if (!node) return
    const HISTORY = new Map()
    function replicate(node) {
        if (HISTORY.has(node)) return
        HISTORY.set(node, new Node(node.val))
        for (let neighbor of node.neighbors) replicate(neighbor)
    }
    replicate(node)
    for (let [original, copy] of HISTORY) {
        for (neighbor of original.neighbors) {
            console.log(HISTORY.get(neighbor))
            copy.neighbors.push(HISTORY.get(neighbor))
        }
    }
    return HISTORY.get(node)
};
```

## Claude's Review
**What's good:**
- Correct two-pass deep copy. Pass 1 creates a clone for every node; Pass 2 links clones to clones.
- `HISTORY` keyed by the **node object** — consistent check (`has`) and write (`set`). (Earlier drafts mismatched `node.val` vs node object.)
- Visited guard via `HISTORY.has(node)` correctly prevents infinite recursion on cycles.
- Eliminated the recurring anti-pattern of reassigning the loop variable — used a clean `for...of`.

**What to improve:**
- `for (neighbor of original.neighbors)` is **missing `const`/`let`** → implicit global (sloppy mode) or `ReferenceError` (strict mode). Always declare loop vars.
- `if (!node) return` yields `undefined`; the empty-graph case expects `return null`.
- Remove the `console.log` (runs once per edge).

**Complexity check:** O(V+E) time confirmed — Pass 1 touches each node once + each edge during recursion; Pass 2 walks each edge again (still linear). O(V) auxiliary space (map + recursion depth). Optimal.

**Cleaner / alternative approach — one-pass DFS (create + link interleaved):**
```javascript
var cloneGraph = function(node) {
    if (!node) return null;
    const cloned = new Map();             // original -> clone
    const dfs = (curr) => {
        if (cloned.has(curr)) return cloned.get(curr);
        const copy = new Node(curr.val);
        cloned.set(curr, copy);           // record BEFORE recursing → resolves cycles
        for (const nb of curr.neighbors) copy.neighbors.push(dfs(nb));
        return copy;
    };
    return dfs(node);
};
```
Trade-off: one-pass is shorter (single traversal) but the "set before recurse" ordering is subtle.
Two-pass (my solution) separates "make nodes" from "connect nodes" — more code, easier to reason about.
Both O(V+E)/O(V). Choosing two-pass for clarity is a legitimate engineering call.

## Key Takeaway
A deep copy of a graph needs a `Map<original, clone>` that does **double duty**: cycle-guard *and*
original→clone lookup. The map must hold **new `Node` objects**, not value records. Enumerating all
nodes is itself a guarded traversal — there's no shortcut around DFS/BFS + visited.

## Reinforce With
- #207 Course Schedule (topological sort / cycle detection — next up)
- #994 Rotting Oranges (multi-source BFS)
- #417 Pacific Atlantic Water Flow (reverse-flow traversal)

## Spaced Repetition
- Re-attempt on: **2026-06-30** → 2026-07-14 → 2026-08-23
