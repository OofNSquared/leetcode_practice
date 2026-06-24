# LeetCode Progress & Coaching Context — `csquared`

> **Purpose:** This is the master context file Claude reads each session to coach my
> LeetCode prep. It holds the baseline snapshot, pattern map, study plan, and a running
> log of solved problems + feedback. Per-problem details live in `solutions/<id>-<slug>.md`.
>
> **How to use it:** When you solve a problem, paste me the problem + your code and say
> "log this." I'll review the solution, append an entry to the log below, and write a detailed
> `solutions/` file. Say "review my graphs progress" or "what should I do next" anytime for a
> status read against the plan.

---

## 🎯 Goals & Context
- **Target:** Interview-ready for senior-level + startup loops.
- **Strategy:** Pattern-focused mastery over raw volume. Mediums are the currency.
- **Owner:** `csquared` on LeetCode. Distributed-systems background.
- **Coaching style:** Explain trade-offs, time/space complexity, alternatives, and *why*.
  Call out patterns and anti-patterns. Suggest similar problems to reinforce.

---

## 📊 Baseline Snapshot — captured 2026-06-23

| Difficulty | Solved | Notes |
|---|---|---|
| Easy | 86 | Strong foundation, but Easy-heavy |
| Medium | 51 | **The number that matters — grow this** |
| Hard | 1 | Binary Tree Maximum Path Sum (#124) |
| **Total** | **138** | |

Raw data: `baseline_solved.json` (full list + tags), `baseline_recent.json` (last 20 AC).

### Pattern map at baseline
**Strong:** Arrays/Hashing (63/23) · Two Pointers (23) · Trees/DFS (27/25) · Sliding Window (10) · Binary Search (12)
**Moderate:** Linked List (14) · Greedy (7) · Stack (6, mostly Easy) · Backtracking (5) · DP (11, mostly Easy)
**Gaps (priority order):**
1. 🔴 **Graphs (non-grid)** — flood-fill/grid IS done (#200 Islands, #733 Flood Fill); real gap is *true* graphs: adjacency-list traversal, topological sort, cycle detection, multi-source BFS, union-find. (NOTE: `Graph Theory` tag count of 2 is misleading — grid graph work hides under Matrix/DFS/BFS tags. Always check actual solved IDs before recommending.)
2. 🔴 **Heap / Priority Queue** — only 2
3. 🔴 **Intervals** — 0
4. 🟠 **Dynamic Programming (2-D)** — shallow
5. 🟠 **Monotonic Stack** — 0
6. 🟡 Trie / Union-Find / Topological Sort — ~1 each

---

## 🗺️ Study Plan (6-week sprint, started 2026-06-23)

| Week | Focus | Target problems |
|---|---|---|
| 1–2 | **Graphs (non-grid)** | Clone Graph (#133, adjacency-list), Course Schedule (#207, topo/cycle), Course Schedule II (#210), Rotting Oranges (#994, multi-source BFS), Pacific Atlantic (#417), Number of Connected Components (#323, union-find). _Grid flood-fill already done (#200, #733)._ |
| 2–3 | **Heaps** | K Closest Points, Merge K Sorted Lists, Task Scheduler, Top K Frequent Elements |
| 3–4 | **Intervals + Monotonic Stack** | Merge Intervals, Insert Interval, Non-overlapping Intervals, Daily Temperatures, Next Greater Element |
| 4–6 | **DP ramp (1-D → 2-D)** | House Robber, Coin Change, Longest Common Subsequence, Unique Paths, Word Break |

**Numeric targets:** Mediums 51 → ~85 · Graphs/Heaps/Intervals each → 8+.

**Resources:** [NeetCode 150](https://neetcode.io/practice) · [Grokking Patterns](https://www.educative.io/courses/grokking-coding-interview) · [LC Graph Explore](https://leetcode.com/explore/learn/card/graph/)

---

## 📈 Pattern Progress Tracker
> Updated as new problems are logged. (counts = problems solved *with coaching* since baseline; baseline counts in parens)

| Pattern | Baseline | New | Target | Status |
|---|---|---|---|---|
| Graphs | 2 | 1 | 8 | 🟡 in progress (#133 ✓) |
| Heap / PQ | 2 | 0 | 8 | 🔴 not started |
| Intervals | 0 | 0 | 8 | 🔴 not started |
| DP (2-D) | ~1 | 0 | 6 | 🔴 not started |
| Monotonic Stack | 0 | 0 | 4 | 🔴 not started |
| Backtracking | 5 | 0 | 8 | 🟡 ongoing |

---

## 📒 Solve Log
> Newest first. Each row links to a detailed write-up in `solutions/`.
> Rating scale: ⭐ (works but rough) → ⭐⭐⭐⭐⭐ (optimal + clean + well-reasoned).

| Date | # | Problem | Diff | Pattern | Time/Space | Rating | Notes / file |
|---|---|---|---|---|---|---|---|
| 2026-06-23 | 133 | Clone Graph | Med | Graph / DFS (two-pass) | O(V+E) / O(V) | ⭐⭐⭐⭐ | First non-grid graph. Two-pass, solved from understanding after working through cycles + object-vs-value. [solutions/133-clone-graph.md](solutions/133-clone-graph.md) |

---

## 🔁 Spaced-Repetition Queue
> Problems to re-attempt from memory. I'll add solved problems here with a review date
> (1 week → 3 weeks → 2 months). Re-solving from scratch is how patterns stick.

| Review on | # | Problem | Pattern | Last result |
|---|---|---|---|---|
| 2026-06-30 | 133 | Clone Graph | Graph / DFS two-pass | ⭐⭐⭐⭐ first solve (2026-06-23) |

---

## 🧠 Recurring Feedback Themes
> Patterns *in your coding* I notice across problems (not algorithm patterns). Helps target habits.

- **✅ Beaten: reassigning the loop variable.** `node = node.neighbors[i]` corrupted iteration across 3 early drafts of #133; final solve used a fresh `for...of` variable. Watch it doesn't creep back.
- **⚠️ Declare loop variables.** #133 Pass 2 had `for (neighbor of ...)` with no `let`/`const` → implicit global / strict-mode error. Always `const`/`let`.
- **⚠️ Return explicit values.** Bare `return` (→ `undefined`) where `return null` was expected. Be explicit at boundaries.
- **💪 Strength: arrives at valid alternative strategies independently** (reached the two-pass clone approach unprompted). Lean into this — good design instinct.
