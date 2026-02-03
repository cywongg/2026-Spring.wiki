~~~
# Graph: NeetCode #200 – Number of Islands

## Problem Restatement

We have a 2D grid of cells where:
- `'1'` represents land,
- `'0'` represents water.

An **island** is a group of `'1'` cells connected horizontally or vertically (but not diagonally). We need to **count** how many distinct islands appear in the grid.

**Constraints**:
- Grid dimensions: `1 <= m, n <= 100`
- Each cell is either `'0'` or `'1'`.
- We assume the edges of the grid are water (conceptual bound).

---

### Example 1

**Input**:
```
grid = [
    ["0","1","1","1","0"],
    ["0","1","0","1","0"],
    ["1","1","0","0","0"],
    ["0","0","0","0","0"]
]
```

**Output**: 
```
1
```
Explanation: Once you walk through the grid, all `'1'` cells are connected, forming exactly one big island.

### Example 2

**Input**:
```
grid = [
    ["1","1","0","0","1"],
    ["1","1","0","0","1"],
    ["0","0","1","0","0"],
    ["0","0","0","1","1"]
]
```

**Output**:
```
4
```
Explanation: We can visually see 4 separate island regions.

---

## Approach to Explanation

We'll follow a problem-solving structure:

1. **Understanding and Visualization**
2. **Brute Force Approach**  
   - Before revealing the brute force solution, we’ll pose a few guiding questions as “hints” to help you think it through.
3. **Optimized Solutions (Multiple Methods)**  
   - We’ll explore:
     1. **Depth First Search (DFS)**
     2. **Breadth First Search (BFS)**
     3. **Disjoint Set Union (DSU) / Union-Find**
   - We’ll show the different code implementations with line-by-line commentary.
   - We’ll compare and contrast their approaches and complexities.
4. **Detailed Time Complexity Explanation**
5. **Walk-Through (with a small example)**
6. **Implementation** (with extensive comments to make it clear even for a 5-year-old mind!)
7. **Active Recall Q&A** (specific to this problem)
8. **Generalized Q&A** (common pitfalls, patterns, and recall questions)
9. **Summary** (brute force vs. optimized, key optimization steps)
10. **Q&A on the Summary**
11. **Variations / Follow-up Interview Questions** + example code adjustments
12. **Analogy Explanation (like you’re 5 years old)**
13. **Comparison with Other Graph Problems**

We’ll wrap it up with a final summary and some extra follow-up Q&A.

Let’s **dive in**.

---

## 1. Understanding and Visualization

An island is a cluster of `'1'` cells connected by their **four** edges (up, down, left, right). 

To visualize:
- Each time we see a `'1'`, we can think, “**This might be a new island**.” 
- We then visit all connected `'1'` neighbors to mark them as part of the **same** island.

A common approach is:
- Scan the entire grid from top-left to bottom-right. 
- When we see a `'1'`, we increment our island counter and then explore all connected `'1'`s from that cell to mark them in some way (so we don’t double-count them).

#### Happy Path Example (Different from the Provided Examples)

Let’s say we have a *tiny* 3x3 grid:

```
[
  ["1", "1", "0"],
  ["0", "1", "0"],
  ["1", "0", "0"]
]
```

- The first two cells in the top row (`[0][0]` and `[0][1]`) are connected. That might seem like 1 island. 
- Moving down, `[1][1]` is also adjacent to `[0][1]`, so it’s still part of the same island. 
- Then `[2][0]` is by itself (it does not connect up, left, right, or down to any other `'1'`), so that is a second distinct island.  
Hence, the result is **2** islands.

#### Edge Cases

1. **All `'0'`**: e.g., `[[0,0],[0,0]]`; the answer is 0.  
2. **All `'1'`**: e.g., `[[1,1],[1,1]]`; only 1 big island.  
3. **One row** or **one column**:
   - `["1","1","0"]` → 1 island if the `'1'`s are adjacent. 
   - `["1","0","1"]` → 2 islands if the `'1'`s are not adjacent.
4. **Non-rectangular** is not a concern here, because the grid is always `m x n`.

---

## 2. Brute Force Approach

### Hint-Based Questioning

**Hint (Questions to think about the brute force):**  
1. Could we, for every cell `'1'`, run a traversal (DFS/BFS) to see if it belongs to an existing cluster or is a new cluster?  
2. If we do a naive repeated traversal (no “marking visited”), how many times might we re-check certain `'1'`cells?

From these questions, you might realize that the naive brute force might repeatedly explore the same `'1'` cells multiple times.

#### Exact Brute Force Logic

1. For each cell that is `'1'`, do a **full BFS/DFS** from that cell to count and mark all connected `'1'`.  
2. If we never mark them or keep track of visited cells traditionally, we might re-visit the same nodes. This can lead to a big repeated exploration. 
   
This works but can be extremely inefficient because each `'1'` cell might trigger a BFS/DFS.

**Time complexity** can go up to *O((m*n)*(m*n))* in the worst case if we keep re-doing BFS/DFS from multiple un-tracked `'1'` cells.

We want to do better.

---

## 3. Optimized Solutions

Now let’s refine the approach to **avoid repeated** or **redundant** searches. The main idea is consistent: each time we discover a `'1'`, we *explore* that entire island, **mark** it as visited, and increment our island count by 1. That way, we do not recount or re-traverse those `'1'` cells again.

We have multiple ways to do this *one-time marking*:

### 3.1 Depth First Search (DFS)

**Key Insight**:
- When we see a `'1'`, we run DFS from that cell.
- Recursively visit all adjacent `'1'` cells (up, down, left, right).
- Mark them visited (often by changing `'1'` to `'0'`, or keep a separate `visited` array).
- By the time DFS finishes, we have completely traversed one full island.

**Implementation Outline**:
- Iterate over rows and columns.
- Every time we see `'1'`, 
  - `islands++`,
  - call `dfs` to wipe out that connected island from the grid or from a `visited` set.
  
We only do the DFS **once** per island.  

**Compare to Brute Force**:  
- We’re still scanning `m*n` cells, but each cell is visited at most once during a DFS call.  

### 3.2 Breadth First Search (BFS)

**Key Insight**:
- Similar logic to DFS, but we use a queue instead of recursion. 
- When we see a `'1'`, we push it into a queue, then while the queue is not empty, we pop a cell, mark it visited, and push its unvisited land neighbors.  

**Implementation Outline**:
- Iterate grid. 
- Every time we see `'1'`, increment result, do BFS from that cell to mark the entire island.

### 3.3 Disjoint Set Union (Union-Find)

**Key Insight**:
- Treat each cell as a node in a **graph**. 
- If two adjacent cells are `'1'`, we union them in the DSU structure. 
- At the end, the number of distinct parent sets is the number of islands.  

**Implementation Outline**:
- Create DSU with `m*n` elements (each cell is an element).
- For each cell that is `'1'`, union it with its `'1'` neighbors (checking boundary conditions). 
- We keep track of how many unique sets we have.  

### Comparing and Contrasting

- **DFS** vs. **BFS**: They have the same time complexity; BFS is iterative with a queue, DFS is typically recursive (or can be a stack). Both effectively do a single pass over the grid, visiting each cell a limited number of times. 
- **Union-Find (DSU)**: Another valid method that is sometimes more intuitive if you’re used to set merging. Implementation overhead can be bigger, though it’s about the same time complexity in theory.
- For simple “island” counting, DFS/BFS is usually more straightforward to code. DSU is equally feasible if you’re comfortable with Union-Find.

In practice, **DFS** and **BFS** typically have the simplest code for this problem.

---

## 4. Detailed Explanation for Time Complexity

For an `m x n` grid:
- **DFS/BFS**: We do a single pass (O(m*n)) over the grid. Each cell can be part of at most one DFS/BFS. So total time is **O(m*n)**. 
- **Space**: Up to **O(m*n)** in the worst case if all cells are `'1'` (DFS recursion stack or BFS queue could store many nodes, or DSU needs arrays of size `m*n`).

Thus, when someone says “**aim for O(m*n)**” for this problem, DFS or BFS or DSU are quite good.

---

## 5. Walk-Through

Let’s do a quick walk-through with Example 2:

```
grid = [
  ["1","1","0","0","1"],
  ["1","1","0","0","1"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
```

- Start scanning from top-left:
  - `[0][0]="1"`. Not visited → This is a new island. Island count = 1.
    - **DFS/BFS** from `[0][0]` visits `[0][0], [0][1], [1][0], [1][1]`. Mark them visited.
  - `[0][1]` is `'1'`, but we already visited it in the same island search. Skip.
  - `[0][2]` is `'0'`. Skip.
  - `[0][3]` is `'0'`. Skip.
  - `[0][4]` is `'1'`. Not visited → new island. Island count = 2. Explore `[1][4]` as well. Mark them visited.
  - `[1][0]`, `[1][1]`, `[1][4]` are visited. 
  - `[2][2]` is `'1'`. Not visited → new island. Island count = 3. Mark `[2][2]` visited.
  - `[3][3]` is `'1'`, not visited → new. Island count = 4. Mark `[3][3]` and `[3][4]` visited.
- Done. We end up with a total of 4 islands.

---

## 6. Implementation

We’ll show each approach with **line-by-line** comments. Explanation is child-friendly: imagine you’re explaining to someone who wants to know what each line does.

---

### 6.1 Depth First Search (DFS)

```java
public class Solution {
    // We'll define directions for moving up, down, left, right.
    private static final int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    
    public int numIslands(char[][] grid) {
        // Let's get how many rows and columns we have
        int ROWS = grid.length, COLS = grid[0].length;
        
        // We'll keep a count of how many islands we find
        int islands = 0;
        
        // Go through each cell in the grid
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                // If the cell is land ('1'), it means we've found a new island
                if (grid[r][c] == '1') {
                    // We call our dfs function to mark the entire island
                    dfs(grid, r, c);
                    // Increase the island count
                    islands++;
                }
            }
        }
        
        // After we've visited the whole grid, return how many islands we found
        return islands;
    }
    
    private void dfs(char[][] grid, int r, int c) {
        // If we are out of bounds, or we're on water ('0'), we stop exploring.
        if (r < 0 || c < 0 || r >= grid.length || c >= grid[0].length 
            || grid[r][c] == '0') {
            return;
        }
        
        // Mark this cell as visited by turning it into '0'
        grid[r][c] = '0';
        
        // Explore all four possible directions around this cell
        for (int[] dir : directions) {
            dfs(grid, r + dir[0], c + dir[1]);
        }
    }
}
```

#### Explanation

- **`numIslands(...)`:**  
  - We loop over all the cells in the grid. If we find `'1'`, that’s a new island.  
  - Immediately we call `dfs(...)` to mark all connected `'1'`s, so we don’t count them again.

- **`dfs(...)`:**  
  - **Base case**: If out of bounds or cell is `'0'`, just return (we can’t go there).  
  - Otherwise, set the current cell to `'0'` to mark it visited, and recursively explore neighbors.

#### Time Complexity

- We touch each cell at most once in DFS → **O(m*n)**.

#### Space Complexity

- In worst case (if almost every cell is `'1'`), the recursion stack could be O(m*n). So **O(m*n)**.

---

### 6.2 Breadth First Search (BFS)

```java
public class Solution {
    private static final int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    
    public int numIslands(char[][] grid) {
        int ROWS = grid.length, COLS = grid[0].length;
        int islands = 0;
        
        // Loop over all the cells
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                // If we found land ('1'), this is a brand new island
                if (grid[r][c] == '1') {
                    // We start BFS from here
                    bfs(grid, r, c);
                    // That means we've fully explored one island
                    islands++;
                }
            }
        }
        
        return islands;
    }
    
    private void bfs(char[][] grid, int r, int c) {
        // We'll use a queue to do BFS
        Queue<int[]> q = new LinkedList<>();
        
        // Mark this cell visited by making it '0'
        grid[r][c] = '0';
        // Put the starting cell in the queue
        q.add(new int[]{r, c});
        
        // While we have cells in the queue
        while (!q.isEmpty()) {
            // Take one cell out
            int[] node = q.poll();
            int row = node[0], col = node[1];
            
            // Check all directions from the current cell
            for (int[] dir : directions) {
                int nr = row + dir[0];
                int nc = col + dir[1];
                
                // If the neighbor is within bounds and is land ('1')
                if (nr >= 0 && nc >= 0 && nr < grid.length && nc < grid[0].length 
                    && grid[nr][nc] == '1') {
                    
                    // Mark that neighbor as '0' (visited)
                    grid[nr][nc] = '0';
                    
                    // Add it to the queue to explore further from there
                    q.add(new int[]{nr, nc});
                }
            }
        }
    }
}
```

**Core Idea**: BFS and DFS do the same job, but BFS uses a queue. 

**Time Complexity**: **O(m*n)**, each cell visited once.  
**Space Complexity**: Also up to **O(m*n)** due to queue in worst case.

---

### 6.3 Disjoint Set Union (Union-Find)

```java
public class DSU {
    // This array will tell which node is the parent of each node
    private int[] Parent;
    // This array helps us decide how to union two sets (by size or rank)
    private int[] Size;

    public DSU(int n) {
        // Initialize arrays of size n
        Parent = new int[n];
        Size = new int[n];
        
        // For every node from 0 to n-1,
        // set its parent to itself, and size to 1
        for (int i = 0; i < n; i++) {
            Parent[i] = i;
            Size[i] = 1;
        }
    }

    // Find the ultimate parent (representative) of a node
    public int find(int node) {
        // If parent[node] != node, we recursively find the parent
        // and apply path compression
        if (node != Parent[node]) {
            Parent[node] = find(Parent[node]);
        }
        return Parent[node];
    }

    // Union two sets
    public boolean union(int u, int v) {
        // Find the parents of each node
        int pu = find(u);
        int pv = find(v);
        
        // If they have the same parent, they're already connected
        if (pu == pv) return false;
        
        // Otherwise, attach smaller set to bigger set
        if (Size[pu] >= Size[pv]) {
            // Increase the size of the parent with bigger set
            Size[pu] += Size[pv];
            // Update parent pointer of smaller set
            Parent[pv] = pu;
        } else {
            // The other way around
            Size[pv] += Size[pu];
            Parent[pu] = pv;
        }
        
        return true;
    }
}

public class Solution {
    public int numIslands(char[][] grid) {
        // We read the number of rows & columns
        int ROWS = grid.length;
        int COLS = grid[0].length;
        // We'll create a DSU for all cells
        // We'll index each cell as: index = row * COLS + column
        DSU dsu = new DSU(ROWS * COLS);
        
        int[][] directions = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int islands = 0;
        
        // First, we count how many '1' cells we have
        // Each '1' is presumably a separate island to start
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (grid[r][c] == '1') {
                    islands++; 
                }
            }
        }
        
        // Next, for each land ('1'), we try to union it
        // with its neighbor if that neighbor is also '1'
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (grid[r][c] == '1') {
                    // For each direction
                    for (int[] d : directions) {
                        int nr = r + d[0];
                        int nc = c + d[1];
                        // Check if neighbor is valid and also '1'
                        if (nr >= 0 && nr < ROWS && nc >= 0 && nc < COLS 
                            && grid[nr][nc] == '1') {
                            
                            // If union is successful, it means we connected
                            // two separate components => reduce island count
                            if (dsu.union(r * COLS + c, nr * COLS + nc)) {
                                islands--;
                            }
                        }
                    }
                }
            }
        }
        
        // The final number of islands is how many separate sets remain
        return islands;
    }
}
```

**Key Points**:
- We initially treat each `'1'` cell as an individual island.
- Every time we union two `'1'` cells, we reduce the count by 1.
- At the end, the `islands` variable holds the total count.

**Time Complexity**: **O(m*n)** to iterate + union operations. The union/find operations are almost O(1) amortized.  
**Space Complexity**: O(m*n) for the DSU arrays.

---

## 7. Active Recall Q&A (Specific to Number of Islands)

1. **Q**: Why do we need to mark cells as visited (or set them to `'0'`) in DFS/BFS?  
   **A**: To avoid counting the same cells repeatedly in multiple islands.  

2. **Q**: What is the role of the queue in BFS?  
   **A**: It tracks the frontier of cells to visit next. We pop from the front, push neighboring unvisited land cells at the back.

3. **Q**: In DSU, how do we convert a 2D coordinate to a 1D index?  
   **A**: `row * numberOfCols + col`.

4. **Q**: If the grid is all water, how many islands?  
   **A**: Zero.

5. **Q**: If the grid is all land, how many islands?  
   **A**: Exactly one big island.

---

## 8. Generalized Q&A (Common Pitfalls and Patterns)

1. **Pitfall**: Forgetting to boundary-check neighbors. → Index out of range errors.  
2. **Pitfall**: Not marking visited cells → Infinite loops or double counting.  
3. **Pattern**: **“Island-based”** counting appears in countless variations: counting islands, max area of islands, number of connected components in a 2D matrix, etc.  
4. **Recall**: For any 2D grid connected-component problem, BFS/DFS are your best friends (or DSU if that’s easier).  

---

## 9. Summary of the Problem’s Category & Key Optimizations

- **Category**: Graph / 2D Grid, Connected Component search.  
- **Brute Force**: Potentially re-exploring the same cells multiple times, leading to large repeated computations.  
- **Optimized**:  
  1. **DFS/BFS**: Mark cells visited in a single pass.  
  2. **DSU**: Union-Find approach.  
- **Key**: Once you find a `'1'`, do a full search from that cell to mark the entire connected region.

---

## 10. Q&A for That Summary

1. **Q**: Is DFS always better than BFS?  
   **A**: Neither is strictly better. Both run in O(m*n). DFS can risk deep recursion, BFS uses a queue.  
2. **Q**: If we do DSU, do we have to store a visited set?  
   **A**: Not necessarily. We unify those indices in the union-find structure, but we do need to only union `'1'` cells.  

---

## 11. Variations / Follow-up Interview Questions

1. **Variation**: *What if the grid wraps around (toroidal) so the top edges connect to bottom edges?*  
   **Change**: We must union top row with bottom row if `'1'`. Implementation changes in BFS/DFS or DSU boundary checks.  
   **Code**: For BFS/DFS, also check “wrap-around” neighbors.

2. **Variation**: *What if `'1'` can connect diagonally?*  
   **Change**: Add diagonal directions. So `directions` would also have `{-1, -1}, {-1, 1}, …` etc.

Below is a quick snippet showing how we’d do BFS with diagonal checks (just to illustrate):
```java
private static final int[][] directions = {
    {1, 0}, {-1, 0}, {0, 1}, {0, -1},
    {1, 1}, {1, -1}, {-1, 1}, {-1, -1} // diagonals
};
```
Then the rest is the same BFS or DFS routine, just with more neighbors to check.

---

## 12. Analogy Explanation (Like You’re 5 Years Old)

> Imagine you have a big grid made of squares. Some squares have grass, and some have water. **We want to count how many separate patches of grass** are there.  
> If two grass squares are next to each other, that’s one patch.  
> So whenever we see new grass, we paint all the grass connected to it so we know it’s the same big patch.  
> At the end, the number of times we needed to paint a new patch is the number of islands.

---

## 13. Comparison with Other Questions

- **695. Max Area of Island**: Similar BFS/DFS approach, but we track the **size** of each connected land group.  
- **130. Surrounded Regions**: Also uses BFS/DFS from the border cells to see which `'O'` can't be captured.  
- **994. Rotting Oranges**: BFS from multiple rotten oranges.  
- **In short**: They’re all about BFS/DFS in a 2D grid to connect or transform neighbors.  

---

## Final Takeaway

- Use BFS/DFS to **visit** and **mark** connected components. 
- DSU is also an option for advanced union-find practice. 
- Each approach is **O(m*n)** time. 
- Marking or tracking visited is crucial to **avoid** extra counting or infinite loops.

---

# Additional Q&A to Reinforce Your Understanding

### Active Recall (Short)

1. **Q**: In DFS, how do we avoid re-visiting the same cell?  
   **A**: Turn `'1'` into `'0'` or keep a boolean visited array.

2. **Q**: Name three ways to solve Number of Islands.  
   **A**: DFS, BFS, DSU.

3. **Q**: If you see a big 2D grid question about connected components, what triggers in your mind?  
   **A**: BFS/DFS approach or DSU, time complexity O(m*n), watch out for out-of-bounds checks.

### Common Pitfalls (General)

1. **Forgetting boundary checks**.  
2. **Not clearing the visited** → leads to infinite loops.  
3. **Using the same queue for BFS among all islands** incorrectly, or accidentally messing up BFS layering.

### Final Summary in a Few Bullet Points

- **Problem Category**: Graph/Connected Components in a 2D grid.  
- **Brute Force**: Could re-check the entire grid for every `'1'`, leads to O((m*n)*(m*n)).  
- **Optimized**: Use DFS/BFS/DSU once per unvisited `'1'`. Achieves O(m*n).  
- **Key Optimization**: Mark visited as you go, so you never re-traverse the same cell in future.

### Q&A for the Summary

1. **Q**: Why is DSU’s union call considered almost O(1)?  
   **A**: Path compression and union by size/rank keep the tree shallow.  
2. **Q**: Could we do diagonal checking easily?  
   **A**: Yes, just add diagonal directions in the `directions` array.

### Follow-Up Variation Code

**Example**: If an interviewer says, “Now do diagonals,” we’d add:
```java
private static final int[][] directions = {
    {1, 0}, {-1, 0}, {0, 1}, {0, -1},
    {1, 1}, {1, -1}, {-1, 1}, {-1, -1}
};
```
Everything else (DFS/BFS) remains the same. Just more neighbors to check.

---

## Done! I hope this helps you thoroughly understand and remember how to solve “Number of Islands” in multiple ways.

Feel free to revisit:
- **DFS** if recursion is straightforward for you.
- **BFS** if you prefer queue-based iteration.
- **DSU** if you like the union-find structure or want practice with it.

Happy coding and island-counting!

Below, we continue with **the same step-by-step approach** for each of the remaining problems. The structure is:

1. **Problem Restatement**  
2. **Understanding & Visualization**  
3. **Brute Force Approach** (with “hint” questions first, then a possible naive solution)  
4. **Optimized Solutions** (DFS/BFS/Union-Find/other relevant approaches)  
   - **Implementation** (line-by-line comments if helpful)  
   - **Time Complexity** Analysis  
5. **Walk-through** (sample or edge examples)  
6. **Implementation** (re-stated with clarity/explanation)  
7. **Active Recall Q&A** (specific to the problem)  
8. **Generalized Q&A** (common pitfalls, patterns)  
9. **Summary** (brute force vs optimized, key steps)  
10. **Q&A for that summary**  
11. **Variations / Follow-up**  
12. **Analogy explanation** (as for a 5-year-old)  
13. **Comparison** with other related problems (where relevant)

We’ll do our best to keep each explanation relatively concise but thorough.

---

# Graph: NeetCode #695 – Max Area of Island

## 1. Problem Restatement

You have a 2D grid of `'0'`s (water) and `'1'`s (land). An island is a group of connected `'1'`s (horizontal or vertical). The **area** of an island is the number of cells belonging to that island. Find the **maximum** area among all islands in the grid. If no island, return 0.

**Constraints**:  
- 1 <= grid.length, grid[0].length <= 50
- Cells are either 0 or 1.

## 2. Understanding & Visualization

- Similar to “Number of Islands,” except we measure the **size** of each island and keep track of the largest found.
- We can scan row-by-row:
  - When we see `1`, do a DFS/BFS to find how many connected `1`s are in that island.
  - Keep track of a global maximum.

### Simple Visualization

```
grid = [
  [0,1,1],
  [1,0,1],
  [1,1,1]
]
```
- We see multiple connected `1`s; we do one BFS/DFS from any discovered `1`. That island might have area = 6 (for instance), etc.

## 3. Brute Force Approach

### Hint Questions
1. What if we re-check from every `1` cell and do a BFS/DFS even if it’s visited? => big repetition.  
2. Could we “mark visited” so we only do one BFS/DFS per island?

**Naive**: For each `1`, run BFS/DFS without a visited set → many repeated visits. Very inefficient.

## 4. Optimized Solutions

**Key**: Mark visited cells so we only do BFS/DFS once per island.

### DFS Approach

- For each cell: if `1`, call DFS to gather the island area.
- Track maximum area.

**Time Complexity**: O(m*n).  

**Implementation (annotated)**:
```java
public class Solution {
    private static final int[][] directions = {{1,0}, {-1,0}, {0,1}, {0,-1}};

    public int maxAreaOfIsland(int[][] grid) {
        int ROWS = grid.length, COLS = grid[0].length;
        int maxArea = 0;

        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (grid[r][c] == 1) {
                    // Explore island size
                    int area = dfs(grid, r, c);
                    maxArea = Math.max(maxArea, area);
                }
            }
        }

        return maxArea;
    }

    private int dfs(int[][] grid, int r, int c) {
        // Boundary or water check
        if (r < 0 || c < 0 || r >= grid.length || c >= grid[0].length 
            || grid[r][c] == 0) {
            return 0;
        }

        // Mark visited
        grid[r][c] = 0;
        int area = 1; // count current cell

        // Explore neighbors
        for (int[] dir : directions) {
            area += dfs(grid, r + dir[0], c + dir[1]);
        }
        return area;
    }
}
```

### BFS Approach

Same logic, but we use a queue for BFS. Also O(m*n).

### Union-Find Variation

- Similar to #200, but we sum up sizes while unioning. Keep track of max component size.

## 5. Walk-through

```
[
  [0,1,1,0],
  [1,1,0,0],
  [0,1,1,1]
]
```
- Suppose we do DFS on the first discovered `1` → we get area of 4, etc. We keep track of max.  

## 6. Implementation

(See above code snippet)

## 7. Active Recall Q&A

1. **Q**: In BFS/DFS, how do we accumulate the area?  
   **A**: Add 1 for each visited cell in that island.  
2. **Q**: Could area ever exceed (m*n)?  
   **A**: Not logically, that’s the entire grid in case all are `1`.  

## 8. Generalized Q&A

- **Pitfall**: Not resetting visited → double counting or infinite loops.  
- **Pattern**: Usually same as “Number of Islands” but keep a local counter.

## 9. Summary

- “Find max area” is “Number of Islands + track largest connected component size.”  
- Brute Force: repeated BFS from each cell → O((m*n)*(m*n)) worst.  
- Optimized: Mark visited once per island → O(m*n).

## 10. Q&A on Summary

- Same BFS vs DFS considerations.

## 11. Variations

- Counting perimeter vs. area.  
- Diagonal connectivity.

## 12. Analogy (like 5 years old)

> Imagine painting connected squares. Each time we find a new patch of paint, count how many squares we color. Keep track of the biggest patch.

## 13. Comparison

- #200 “Number of Islands”: same approach, but we measure count vs. area.  

---

Below, we’ll **revisit** each problem from **Clone Graph (#133)** onward, using the **same** detailed structure and style we used for **Number of Islands (#200)**. We'll be **super thorough**, adding line-by-line commentary, hints, Q&A, and analogies. Let’s dive in!

---

# 133. Clone Graph

## 1. Problem Restatement

We're given a reference to a node in a **connected**, **undirected** graph. Each node has:  
- An integer `val`,  
- A list of neighbors `neighbors`.

We need to **create a deep copy** of this entire graph, returning the reference to the **clone** of the given node.

### Constraints

- Number of nodes in the graph: 0 to 100
- Node values range from 1 to 100
- No duplicate edges or self-loops
- If there are 0 nodes, return null (or an empty structure).

---

## 2. Understanding & Visualization

Each node can connect to multiple neighbors. Because it’s **undirected**, if “Node A has Node B as a neighbor,” then “Node B has Node A as a neighbor.” A “deep copy” means every node must be newly created, with the same `val` and the same neighbor relationships, but no references to the original objects.

Key challenge:
- **Prevent infinite recursion** or repeated copies. If the graph has cycles (most do, since it’s not necessarily a tree), we must keep track of which nodes we’ve already cloned.

### Diagram

Imagine a triangle:

```
   A(1)
  /   \
 B(2)—C(3)
```

Nodes: A(1), B(2), C(3). Each is connected to the other two. We want to create a **new** triangle of newly allocated Node objects, each with the same connections.

---

## 3. Brute Force Approach

### Hint Questions (Without giving direct answers first)

1. *How do we ensure that if we copy Node A, we don’t accidentally copy Node B multiple times if B is also a neighbor of other nodes?*  
2. *Is there a mechanism to store a reference from the old node to the newly created node so we can reuse it next time?*

**Naive**:  
- For each node, create a new node. For each neighbor, create a new node again, etc. This leads to repeated creation. That’s obviously not good.

Hence we need a **visited** or **mapping** structure to keep track of which old nodes have been cloned.

---

## 4. Optimized Solutions

The standard approach: **DFS** or **BFS** with a **HashMap** (or dictionary) mapping `oldNode -> newNode`.

### DFS Explanation

When we first see an original node, we create a copy, store that in a map. Then for each neighbor, we recursively clone it (if not already cloned), and add that cloned neighbor to the current node’s neighbors. This ensures no duplication.

#### Time Complexity

- We visit each node **once** (since we use the map to skip repeated visits).  
- We also process each edge in the process of copying neighbors. So **O(V + E)**, where V is the number of vertices (nodes) and E is the number of edges.

#### Space Complexity

- **O(V)** for the map, plus recursion stack up to O(V).  

### BFS Variation

We can do a queue-based BFS, similarly storing the old->new mapping. 

---

## 5. Walk-through with a Small Example

Consider a simple graph:
```
Node1 (val=1) => neighbors: Node2 (val=2)
Node2 (val=2) => neighbors: Node1 (val=1), Node3 (val=3)
Node3 (val=3) => neighbors: Node2 (val=2)
```
Steps:
1. Start with Node1. Not in map → create clone1 with val=1. Put map[Node1] = clone1.  
2. Visit neighbors (Node2). Not in map → create clone2, val=2. map[Node2] = clone2. Add clone2 to clone1's neighbors. Recursively go to Node2:  
   - Node2’s neighbor (Node1) is already in map, so add clone1 to clone2’s neighbors. Next, Node3 is not in map → create clone3. Add clone3 to clone2’s neighbors, and so on…  
3. Eventually, we have all clones.  

---

## 6. Implementation (DFS) with **Line-by-Line** Comments

```java
/* 
 * class Node {
 *     public int val;
 *     public List<Node> neighbors;
 *     public Node() {
 *         val = 0;
 *         neighbors = new ArrayList<Node>();
 *     }
 *     public Node(int _val) {
 *         val = _val;
 *         neighbors = new ArrayList<Node>();
 *     }
 *     public Node(int _val, ArrayList<Node> _neighbors) {
 *         val = _val;
 *         neighbors = _neighbors;
 *     }
 * }
 */

class Solution {
    public Node cloneGraph(Node node) {
        // A HashMap to track oldNode -> newNode mapping
        Map<Node, Node> oldToNew = new HashMap<>();

        // We'll call our DFS helper, starting from 'node'
        return dfs(node, oldToNew);
    }

    private Node dfs(Node current, Map<Node, Node> oldToNew) {
        // If the original node is null, there's nothing to clone
        if (current == null) {
            return null;
        }

        // If we've already made a clone of this node, just return it
        if (oldToNew.containsKey(current)) {
            return oldToNew.get(current);
        }
        
        // Otherwise, create a new node with the current node's value
        Node copy = new Node(current.val);
        // Record this new node in the map
        oldToNew.put(current, copy);

        // Now clone all the neighbors
        for (Node neighbor : current.neighbors) {
            // Recursively clone the neighbor, attach to 'copy'
            copy.neighbors.add(dfs(neighbor, oldToNew));
        }

        // Return the cloned node
        return copy;
    }
}
```
**Explanation**:  
- `oldToNew` ensures we never clone the same node multiple times.  
- The DFS is straightforward: create, store, recurse.

---

## 7. Active Recall Q&A (Specific)

1. **Q**: If the graph has a cycle (like a square), how do we avoid infinite recursion?  
   **A**: The `oldToNew.containsKey(current)` check. If we see the node again, we return the existing clone.  
2. **Q**: If `node` is `null`, what do we return?  
   **A**: `null`. That covers the case of an empty graph.  
3. **Q**: Could BFS do the same job?  
   **A**: Yes, BFS also works with a queue.

---

## 8. Generalized Q&A

- **Q**: *What if the graph were disconnected?*  
  **A**: The prompt says it’s connected, so we’re fine. If not, we’d have to call DFS/BFS on each unvisited node.  
- **Q**: *Any pitfalls for large values of V?*  
  **A**: We only go up to 100 nodes, so recursion is safe.

---

## 9. Summary

- **Category**: Graph, cloning/copying all nodes.  
- **Key**: Use a map from original node → cloned node.  
- **Complexities**: O(V + E) time, O(V) space for the map.  

---

## 10. Q&A for That Summary

1. **Q**: Why do we store `oldToNew`?  
   **A**: So we don’t re-clone the same node, preventing infinite loops.  
2. **Q**: What if you forget to check the map?  
   **A**: Infinite recursion or repeated clones.

---

## 11. Variations / Follow-up

- *Clone a directed graph.* Slightly different adjacency representation but method is the same.  
- *Multiple disconnected components.* We’d iterate over each unvisited node.

**Possible code changes**:
```java
// For disconnected graphs:
for (Node someNodeInGraph : allNodes) {
    if (!oldToNew.containsKey(someNodeInGraph)) {
        dfs(someNodeInGraph, oldToNew);
    }
}
```

---

## 12. Analogy Explanation (Like You’re 5 Years Old)

> Imagine you have a bunch of friends. Each friend has a list of their friends. You want to make **identical** new “friend objects” so that each new friend has exactly the same friendships, but you don’t want to mix the old and new friendships. So you keep a little note that says: “I’ve already made a copy of friend #2, so if you see friend #2 again, just link to that same new copy.”

---

## 13. Comparison with Other Questions

- **#200 Number of Islands** uses BFS/DFS to explore a grid, but we’re not building a new graph—just counting or marking.  
- **#133** is about building a **structurally identical copy** of a graph. It’s still BFS/DFS, but the goal is duplication, not connected-component analysis.

---

# 286. Walls and Gates

We continue the **same** detailed style.

## 1. Problem Restatement

We have a 2D grid:
- `-1` means water cell (impassable),  
- `0` means a treasure chest,  
- `2147483647` (INF) means a traversable land cell.

We want to populate each land cell with the **distance** to its nearest treasure chest. If it cannot reach a chest because it’s blocked by `-1` cells, it stays INF.

Return the modified grid **in-place**.

### Constraints

- 1 <= m, n <= 100
- The grid can only move up/down/left/right (no diagonals).
- Multiple treasures (0s) possible.

---

## 2. Understanding & Visualization

The best approach is often **multi-source BFS**:  
- Instead of BFS from every land cell to find the nearest `0`, we start BFS from all `0` cells at once. Each BFS wave sets distance for reachable land cells.

**Example**:
```
[ [INF, -1, 0, INF],
  [INF, INF, INF, -1],
  [INF, -1, INF, -1],
  [0, -1, INF, INF] ]
```
We place each `(row, col)` with value `0` into a queue initially. Then we BFS to fill distances.

---

## 3. Brute Force Approach

### Hint Questions
1. *What if for each `INF` cell, we do BFS to find nearest `0`?* => O((m*n)*(m*n)) in worst case.  
2. *Is there a more efficient way?* => Multi-source BFS from all `0`s simultaneously.

**Naive**: BFS from each land cell => large overhead.

---

## 4. Optimized: Multi-source BFS

**Algorithm**:
1. Enqueue all `0` cells (treasures).  
2. While queue not empty, pop cell → try neighbors. If a neighbor is INF, set it to current distance + 1, push into queue.

**Time Complexity**: O(m*n). We process each cell once at most.

**Space Complexity**: O(m*n) in worst case for queue.

---

## 5. Walk-through

Using the example above:
- Start queue with positions of `0` (say `(0,2)` and `(3,0)`).  
- Step BFS outward, setting distances.  
- Eventually we fill in the correct minimal distances for each reachable land cell.

---

## 6. Implementation with **Line-by-Line**

```java
public class Solution {
    public void wallsAndGates(int[][] rooms) {
        // rooms is the grid
        int m = rooms.length, n = rooms[0].length;
        
        // We'll keep a queue of cells (row, col)
        Queue<int[]> q = new LinkedList<>();
        
        // 1) Put all treasure-chest cells (0) into q
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (rooms[r][c] == 0) {
                    q.offer(new int[]{r, c}); 
                }
            }
        }
        
        // Directions array for up, down, left, right
        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        
        // 2) BFS
        while (!q.isEmpty()) {
            int[] cell = q.poll();
            int row = cell[0], col = cell[1];
            
            // Explore neighbors
            for (int[] d : dirs) {
                int nr = row + d[0];
                int nc = col + d[1];
                
                // Check bounds and if we can travel this cell
                if (nr < 0 || nr >= m || nc < 0 || nc >= n) {
                    continue; // out of bounds
                }
                if (rooms[nr][nc] == -1) {
                    continue; // water cell, can't pass
                }
                // If it's an INF cell, we can fill the distance
                if (rooms[nr][nc] == 2147483647) {
                    // distance is 1 + parent's distance
                    rooms[nr][nc] = rooms[row][col] + 1;
                    // push new cell into queue
                    q.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

**Explanation**: 
- We only set distance for `INF` neighbors. The BFS wave from each `0` expands outward, guaranteeing shortest distance in a grid.

---

## 7. Active Recall Q&A

1. **Q**: Why do we add **all** gates (0) to queue initially?  
   **A**: So BFS expands from every treasure simultaneously -> single pass.  
2. **Q**: If a cell is unreachable, do we change it from INF?  
   **A**: No, it remains INF (the BFS never reaches it).

---

## 8. Generalized Q&A

- **Q**: *Could we run BFS from each INF cell?*  
  **A**: That’s brute force, O((m*n)^2). We prefer multi-source BFS.  

---

## 9. Summary

- This is a **Multi-Source BFS** problem: start from key points (`0`).  
- **Time**: O(m*n).  

---

## 10. Q&A for That Summary

- **Q**: *Is the BFS guaranteed to find the shortest distance?*  
  **A**: Yes, BFS in an unweighted grid is the typical approach for shortest path.  

---

## 11. Variations / Follow-up Interview Questions

- Possibly consider diagonal moves. Then add diagonal directions.  

**Example code changes**:
```java
int[][] dirs = {
    {1,0},{-1,0},{0,1},{0,-1},
    {1,1},{-1,-1},{1,-1},{-1,1} // for diagonal
};
```

---

## 12. Analogy (5-year-old)

> Imagine you have “treasure boxes” as starting points, and you release magical waves from them. Each minute, the wave goes to neighboring land cells. The wave’s distance number is how many steps away from a treasure. You keep updating all the land squares with how many steps it took.

---

## 13. Comparison with Other BFS Problems

- Similar to **#994 Rotting Oranges**: multi-source BFS from rotten fruit.  
- Similar to **#417 Pacific Atlantic**: BFS from edges.

---

# 994. Rotting Oranges

## 1. Problem Restatement

We’ve got a grid:
- `0` = empty  
- `1` = fresh fruit  
- `2` = rotten fruit

Each **minute**, fresh fruit adjacent (up,down,left,right) to any rotten fruit also becomes rotten. We want the **minimum** minutes until all fresh fruit become rotten, or `-1` if impossible.

---

## 2. Understanding & Visualization

Essentially, it’s again **multi-source BFS** from all initially rotten fruits. We expand outwards level by level. Each level is 1 minute.

---

## 3. Brute Force Approach

### Hint

1. *What if we do BFS from each fresh fruit?* => inefficient.  
2. *Better to do BFS from all rotten fruits simultaneously?*

**Naive**: BFS for each fresh fruit to find the nearest rotten fruit => large complexity.

---

## 4. Optimized: BFS from all rotten cells

**Algorithm**:
1. Put all `(r,c)` with `grid[r][c] == 2` into a queue.  
2. Track how many fresh fruits remain.  
3. BFS expansions in layers. Each layer is 1 minute. Each fresh fruit that’s adjacent to the rotten becomes rotten. Decrease fresh count.  
4. If at the end, fresh is 0 => return minutes. Else -1.

**Time**: O(m*n).  

---

## 5. Walk-through

```
grid = [
 [1,1,0],
 [0,1,1],
 [0,1,2]
]
```
- Put `(2,2) [i.e. row=2, col=2]` in queue initially because that’s rotten. BFS wave each minute.  
- After BFS finishes, if fresh > 0 => -1 else the number of BFS layers.

---

## 6. Implementation (Line-by-Line)

```java
public class Solution {
    public int orangesRotting(int[][] grid) {
        int m = grid.length, n = grid[0].length;
        
        Queue<int[]> q = new LinkedList<>();
        int fresh = 0; // count fresh oranges
        
        // 1) gather initial rotten and count fresh
        for(int r=0; r<m; r++){
            for(int c=0; c<n; c++){
                if(grid[r][c] == 1) {
                    fresh++;
                } else if(grid[r][c] == 2) {
                    q.offer(new int[]{r,c});
                }
            }
        }
        
        // If no fresh at start, time=0
        if(fresh == 0) return 0;
        
        int time = 0; // minute counter
        int[][] dirs = {{1,0},{-1,0},{0,1},{0,-1}};
        
        // 2) BFS
        while(!q.isEmpty()) {
            int size = q.size();
            // We'll process all currently rotten in one "wave" => 1 minute
            for(int i=0; i<size; i++){
                int[] cell = q.poll();
                int row = cell[0], col = cell[1];
                
                // check neighbors
                for(int[] d : dirs){
                    int nr = row + d[0], nc = col + d[1];
                    if(nr<0 || nr>=m || nc<0 || nc>=n) continue; // out of bounds
                    if(grid[nr][nc] == 1){
                        // it becomes rotten
                        grid[nr][nc] = 2;
                        fresh--;
                        q.offer(new int[]{nr,nc});
                    }
                }
            }
            time++; // finished 1 wave
            if(fresh==0) return time; // if no more fresh, we can stop earlier
        }
        
        // if we exit loop with fresh > 0 => not all can rot
        return -1;
    }
}
```

**Explanation**:  
- Each BFS layer represents 1 minute.  
- Each fresh fruit that’s adjacent to rotten becomes rotten in the next layer.

---

## 7. Active Recall Q&A

1. **Q**: Why do we track `fresh`?  
   **A**: So we know if/when we’re done.  
2. **Q**: If `fresh` never hits 0, what do we return?  
   **A**: `-1`.

---

## 8. General Q&A

- **Q**: If no rotten to start with, can we rot anything?  
  **A**: No, it’s impossible => likely -1 if there's at least 1 fresh.  

---

## 9. Summary

- Multi-source BFS from all rotten oranges. O(m*n).

---

## 10. Q&A for That Summary

- **Q**: Why BFS layering?  
  **A**: Because each minute is one BFS layer.

---

## 11. Variations / Follow-up

- Possibly count how many steps for each orange to become rotten individually. That’s effectively the same BFS but keeping track of each cell’s time.

---

## 12. Analogy (5-year-old)

> Imagine a bad smell that spreads from rotten fruit each minute. All fruit next to a smelly one becomes smelly themselves in a minute. We check how many minutes until everything is smelly or if some fruit never gets smelly at all.

---

## 13. Comparison

- **Walls and Gates (#286)**: also multi-source BFS, from gates instead of rotten oranges.  
- Both have the same BFS approach.  

---

# 417. Pacific Atlantic Water Flow

## 1. Problem Restatement

We have a matrix `heights[r][c]`. Water flows from a cell to **neighboring** cells with **lower or equal** height. The island borders:  
- Top/left => Pacific Ocean  
- Bottom/right => Atlantic Ocean  

We want all `(r,c)` from which water can eventually **reach** both oceans.

---

## 2. Understanding & Visualization

**Key**: Water flows “downhill” or same-level. So from a cell `heights[r][c]`, it can move to `heights[nr][nc]` if `heights[nr][nc] <= heights[r][c]`.  
But an easier approach is to **reverse** the logic: if from `(nr, nc)` you can move to `(r, c)` when `heights[r][c] <= heights[nr][nc]`. So we can do this by **starting** BFS/DFS from the ocean edges inward.

---

## 3. Brute Force Approach

### Hint Questions

1. If we do a DFS from each cell to see if it can reach the Pacific and Atlantic, that’s O(m*n*(m+n)).  
2. Instead, can we do a **reverse** from the borders?

**Naive**: Check each cell’s path to edges => repeated computations.

---

## 4. Optimized

- **Reverse BFS/DFS** from the borders. Maintain two boolean grids: `pacific[][]`, `atlantic[][]`.  
- For pacific, start from top row + left column, run DFS for all reachable cells. Mark them in `pacific[]`.  
- For atlantic, start from bottom row + right column, similarly.  
- The overlapping cells in `pacific[]` and `atlantic[]` are cells that can flow to both oceans in forward direction.

**Time**: O(m*n).  
**Space**: O(m*n).

---

## 5. Walk-through

Simple example:

```
heights = [
  [4,2,7],
  [7,4,6],
  [6,3,5]
]
```
- Let’s do DFS from top and left edges → fill `pacific[][]`.  
- Then DFS from bottom and right edges → fill `atlantic[][]`.  
- Intersection => answer.

---

## 6. Implementation (DFS) with Detailed Comments

```java
public class Solution {
    private static final int[][] DIRS = {{1,0},{-1,0},{0,1},{0,-1}};
    
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        int m = heights.length, n = heights[0].length;
        boolean[][] pac = new boolean[m][n]; // can reach Pacific
        boolean[][] atl = new boolean[m][n]; // can reach Atlantic
        
        // 1) For the pacific side: top row and left col
        for(int c=0; c<n; c++){
            dfs(0, c, pac, heights);       // top row
            dfs(m-1, c, atl, heights);    // bottom row => Atlantic
        }
        for(int r=0; r<m; r++){
            dfs(r, 0, pac, heights);      // left col => Pacific
            dfs(r, n-1, atl, heights);    // right col => Atlantic
        }
        
        // 2) gather cells that can reach both
        List<List<Integer>> res = new ArrayList<>();
        for(int r=0; r<m; r++){
            for(int c=0; c<n; c++){
                if(pac[r][c] && atl[r][c]){
                    res.add(Arrays.asList(r,c));
                }
            }
        }
        return res;
    }
    
    private void dfs(int r, int c, boolean[][] visited, int[][] heights) {
        // Mark visited for this ocean
        visited[r][c] = true;
        int m = heights.length, n = heights[0].length;
        
        // Explore neighbors
        for(int[] d : DIRS){
            int nr = r + d[0], nc = c + d[1];
            // check bounds
            if(nr<0 || nr>=m || nc<0 || nc>=n) continue;
            // if not visited AND heights[nr][nc] >= heights[r][c]
            // meaning water can flow from [nr][nc] to [r][c] in forward,
            // so in reverse, we move from [r][c] to [nr][nc].
            if(!visited[nr][nc] && heights[nr][nc] >= heights[r][c]){
                dfs(nr,nc, visited, heights);
            }
        }
    }
}
```

---

## 7. Active Recall Q&A

1. **Q**: Why do we do `heights[nr][nc] >= heights[r][c]`?  
   **A**: Because forward flow is from high -> low or equal, so reverse means we can step from [r,c] to [nr,nc] if [nr,nc] is >= [r,c].  
2. **Q**: If a cell is visited in the `pacific` array, what does that imply?  
   **A**: It means water can reach the Pacific from that cell in forward direction.

---

## 8. General Q&A

- **Q**: *Could we do BFS instead?*  
  **A**: Yes, BFS is also feasible using a queue from the borders.

---

## 9. Summary

- BFS/DFS from borders. Mark reachable cells. Then find overlap. O(m*n).

---

## 10. Q&A for That Summary

- **Q**: *What if the matrix is 1 row or 1 col?*  
  **A**: Then each cell automatically touches both left/right or top/bottom?

---

## 11. Variations

- Diagonal flow? Then we add diagonal directions.  

---

## 12. Analogy (5-year-old)

> Water can slide downhill. If you can “slide” your water from the top edge, that means you can eventually drain into the Pacific. If you can do the same from the bottom edge, you can get to the Atlantic. If you can do both, congratulations, you’re in the final answer.

---

## 13. Comparison

- Similar approach to other “reverse BFS/DFS from borders” problems (#130 Surrounded Regions, #286 Walls and Gates from gates).

---

# 130. Surrounded Regions

## 1. Problem Restatement

We have a board of `'X'` and `'O'`. If an `'O'` region (connected horizontally or vertically) is **completely** surrounded by `'X'`, it becomes `'X'`. However, any `'O'` touching the border (or connected to a border `'O'`) remains `'O'`. We do this **in-place**.

---

## 2. Understanding & Visualization

The trick:  
- `'O'` connected to the border `'O'` is **not** flipped.  
- Other `'O'` is flipped.

---

## 3. Brute Force Approach

### Hint

1. For each `'O'`, BFS to see if it touches border => big overhead.  

**Naive**: BFS from each `'O'` inward.

---

## 4. Optimized

- **Reverse** BFS/DFS for `'O'` on the border. Mark them as safe (e.g. `'T'`).  
- Then flip all unmarked `'O'` to `'X'`, and flip `'T'` back to `'O'`.

**Time**: O(m*n).

---

## 5. Walk-through

Simple example:

```
[
 ["X","X","X"],
 ["X","O","X"],
 ["X","X","X"]
]
```
- The `'O'` in the middle is fully surrounded => flips to `'X'`.

---

## 6. Implementation (DFS) with Detailed Comments

```java
public class Solution {
    public void solve(char[][] board) {
        int m = board.length, n = board[0].length;
        
        // 1) Mark 'O' connected to border with 'T'
        for(int c=0; c<n; c++){
            dfs(board, 0, c);         // top row
            dfs(board, m-1, c);      // bottom row
        }
        for(int r=0; r<m; r++){
            dfs(board, r, 0);        // left col
            dfs(board, r, n-1);      // right col
        }
        
        // 2) flip the rest
        for(int r=0; r<m; r++){
            for(int c=0; c<n; c++){
                if(board[r][c] == 'O') {
                    board[r][c] = 'X';  // not connected to border => flip
                } else if(board[r][c] == 'T') {
                    board[r][c] = 'O';  // restore
                }
            }
        }
    }
    
    private void dfs(char[][] board, int r, int c){
        int m = board.length, n = board[0].length;
        // boundary check or if not 'O'
        if(r<0 || c<0 || r>=m || c>=n || board[r][c] != 'O') return;
        
        // mark as 'T' temporarily
        board[r][c] = 'T';
        
        // continue DFS
        dfs(board, r+1, c);
        dfs(board, r-1, c);
        dfs(board, r, c+1);
        dfs(board, r, c-1);
    }
}
```

---

## 7. Active Recall Q&A

1. **Q**: Why do we rename `'O'` to `'T'`?  
   **A**: Temporarily mark them so we recall they’re safe.  
2. **Q**: Then how do we recover them?  
   **A**: The second pass flips `'T'` back to `'O'`.

---

## 8. Generalized Q&A

- **Q**: *If the board is all `'O'` and it’s big, how many DFS calls?*  
  **A**: Potentially O(m*n), still manageable.

---

## 9. Summary

- BFS/DFS from border `'O'` to mark safe. Then flip the rest to `'X'`.

---

## 10. Q&A for That Summary

- **Q**: *What is the time complexity?*  
  **A**: O(m*n). We only run DFS a limited number of times, but effectively each cell is visited once or so.

---

## 11. Variations

- Diagonal adjacency => we would have more directions.

---

## 12. Analogy (Like 5-year-old)

> The edges are like fences. If an `'O'` touches the fence, it’s safe. Everything else gets replaced with `'X'`.

---

## 13. Comparison

- Similar style to #417, #286 (reverse BFS/DFS from edges).

---

# 207. Course Schedule

## 1. Problem Restatement

We have `numCourses` labeled 0 to numCourses-1, plus a list of prerequisites `[a, b]` meaning “to take course a, you must first take b.” We return `true` if we can finish all courses, i.e. there’s no cycle, otherwise `false`.

---

## 2. Understanding & Visualization

It’s a **directed** graph cycle detection. If a cycle exists, you cannot complete the courses.

---

## 3. Brute Force Approach

### Hint

1. You might do a DFS from each course, checking if we can detect a cycle. But repeated visits might cause big overhead if not memoized.

**Naive**: repeated DFS from scratch each time.

---

## 4. Optimized Approaches

1. **DFS** with a visited set and a recursion set (to detect cycles).  
2. **Kahn’s Algorithm** (topological sort BFS). If we can do topological ordering over all nodes => no cycle => return true.

**Time**: O(V + E).

---

## 5. Walk-through

`numCourses=2, prerequisites=[[0,1]]` => no cycle => true.  
`[[0,1],[1,0]]` => cycle => false.

---

## 6. Implementation (DFS) with Detailed Comments

```java
public class Solution {
    // adjacency: for each course => list of prereq
    Map<Integer, List<Integer>> graph = new HashMap<>();
    // set of currently exploring nodes (to detect cycle)
    Set<Integer> visiting = new HashSet<>();

    public boolean canFinish(int numCourses, int[][] prerequisites) {
        // build adjacency
        for(int i=0; i<numCourses; i++){
            graph.put(i, new ArrayList<>());
        }
        for(int[] pre : prerequisites){
            // we interpret [a,b] => b is a prereq for a
            // but in many solutions, we do adjacency[a].add(b). It's just a matter of consistency
            // We'll do adjacency[course] = list of courses that must come before it
            graph.get(pre[0]).add(pre[1]);
        }

        // check each course
        for(int c=0; c<numCourses; c++){
            if(!dfs(c)) return false; // if cycle => false
        }
        return true;
    }

    private boolean dfs(int course) {
        // if we are currently visiting it => cycle
        if(visiting.contains(course)) {
            return false;
        }
        // if no prereqs
        if(graph.get(course).isEmpty()) {
            return true;
        }
        
        visiting.add(course);

        for(int pre : graph.get(course)) {
            if(!dfs(pre)) {
                return false;
            }
        }
        visiting.remove(course);
        // optional optimization to empty out the list so we don't re-check
        graph.put(course, new ArrayList<>());
        return true;
    }
}
```

---

## 7. Active Recall Q&A

1. **Q**: If `visiting` contains a node, what does it mean?  
   **A**: We’re in the recursion stack for that node. If we see it again => cycle.  
2. **Q**: If we finish exploring a node, why do we do `graph.put(course, new ArrayList<>());`?  
   **A**: So future calls know it’s fully processed (prereqs are done).

---

## 8. Generalized Q&A

- **Q**: *What about using Kahn’s Algorithm?*  
  **A**: Also valid. Build indegree, pick nodes with indegree=0, remove edges, etc.

---

## 9. Summary

- Graph cycle detection => if cycle => can’t finish.

---

## 10. Q&A for That Summary

- **Q**: *Time complexity?*  
  **A**: O(V+E). We only DFS each node once effectively.

---

## 11. Variations

- Weighted edges => doesn’t apply here.  
- Course Schedule with actual ordering => #210.

---

## 12. Analogy

> If you need to do chore B before chore A, but also A before B, you’re stuck in a loop! You can’t do them. That’s a cycle => impossible.

---

## 13. Comparison

- #210 is the version that returns an ordering if possible.

---

# 210. Course Schedule II

## 1. Problem Restatement

Same concept, but now we want an actual ordering of courses if possible. Return an empty array if not possible.

---

## 2. Understanding

We do a **topological sort** on the directed graph. If a cycle exists => return `[]`.

---

## 3. Brute Force Approach

### Hint

1. Repeatedly find a course with no prerequisites, remove from graph => large overhead if not done carefully.

---

## 4. Optimized: Kahn’s Algorithm or DFS

**Kahn’s**:  
1. Compute `indegree` of each node.  
2. Enqueue all nodes with indegree=0.  
3. Pop from queue, append to result. For each neighbor, reduce indegree. If any becomes 0, enqueue.  
4. If we process all nodes => success. Otherwise => cycle => return empty.

**Time**: O(V+E).

---

## 5. Walk-through

`numCourses=3, prereqs=[[1,0],[2,1]]` => ordering could be `[0,1,2]`.

---

## 6. Implementation (Kahn’s) with Detailed Comments

```java
public class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        // adjacency list
        List<List<Integer>> adj = new ArrayList<>();
        for(int i=0; i<numCourses; i++){
            adj.add(new ArrayList<>());
        }
        // indegree array
        int[] indegree = new int[numCourses];

        // build graph
        for(int[] pre : prerequisites){
            int course = pre[0], preCourse = pre[1];
            // course depends on preCourse
            // edge preCourse -> course
            adj.get(preCourse).add(course);
            indegree[course]++;
        }

        // queue for nodes with indegree=0
        Queue<Integer> q = new LinkedList<>();
        // fill initial
        for(int i=0; i<numCourses; i++){
            if(indegree[i] == 0) q.offer(i);
        }

        int[] res = new int[numCourses];
        int idx=0; // to place in res

        // BFS
        while(!q.isEmpty()){
            int cur = q.poll();
            // put it in output
            res[idx++] = cur;

            // for each neighbor of cur
            for(int neighbor : adj.get(cur)){
                // remove edge cur->neighbor => indegree--
                indegree[neighbor]--;
                if(indegree[neighbor] == 0){
                    q.offer(neighbor);
                }
            }
        }

        // if we processed all nodes => idx==numCourses
        if(idx == numCourses) return res;
        return new int[0];
    }
}
```

---

## 7. Active Recall Q&A

1. **Q**: If there’s a cycle, how do we detect it in code?  
   **A**: We never get `indegree=0` for some cycle node => `idx < numCourses`.  
2. **Q**: Could DFS also produce a valid topological order?  
   **A**: Yes, by postorder collecting.

---

## 8. General Q&A

- **Q**: *What if multiple valid orders exist?*  
  **A**: We can return any valid order.

---

## 9. Summary

- A topological sort problem.  
- If successful => return order, else empty.

---

## 10. Q&A for That Summary

- **Q**: *Time complexity?*  
  **A**: O(V+E). Standard topological sort.

---

## 11. Variations

- Return all possible valid orders => more complicated backtracking approach.

---

## 12. Analogy

> We have tasks that must be done in a dependency order. We pick tasks that have no prerequisites first. Then remove them from the list until we can do everything or find we’re stuck.

---

## 13. Comparison

- #207 only returns boolean, #210 returns the ordering.

---

Below, we revisit each problem from **Graph Valid Tree (#261)** **onward** in the **same style** as how we explained **Number of Islands (#200)**—thoroughly, with hints, brute force vs. optimized strategies, line-by-line code commentary, Q&A, analogies, and more. Sit back, and let’s dive in step by step!

---

# 261. Graph Valid Tree

## 1. Problem Restatement

You are given:
- **n** nodes labeled from **0** to **n-1**.
- A list of undirected edges (pairs `[u, v]`).

We must determine if these edges form a **valid tree**.  
A **tree** in an undirected graph means:
1. No cycles.
2. Exactly one connected component (i.e., all nodes are reachable from each other).

If the graph meets both conditions, return **true**; otherwise, **false**.

### Constraints

- 1 <= n <= 100
- 0 <= edges.length <= n*(n-1)/2
- No duplicate edges. Edges `[u, v]` and `[v, u]` represent the same edge in an undirected graph.

---

## 2. Understanding & Visualization

**Key**: For an undirected graph to be a tree, we need **n-1 edges** and the graph must be **fully connected** (only 1 component). If you have:
- More than **n-1** edges -> must have a cycle -> not a tree.
- Fewer than **n-1** edges -> cannot be fully connected -> not a tree.
- Exactly **n-1** edges -> *might* be a tree if it has no cycle and is connected.

Graph representation might look like:
```
n = 5
edges = [[0,1], [0,2], [0,3], [1,4]]
```
We suspect it’s a tree if there’s a single connected group and no cycle.

---

## 3. Brute Force Approach

### Hint-Based Questions

1. **Hint Q1**: How can we check for a cycle in an undirected graph? Could we do a DFS from each node, or do we store visited?  
2. **Hint Q2**: How can we verify it’s only 1 connected component?

**Naive**:  
- We might do a DFS from every single node, repeatedly verifying connectivity/cycle. That’s potentially more re-computation than needed.

---

## 4. Optimized Solutions

Common approaches:

1. **DFS/BFS**:
   - First, check if `edges.length == n-1`. If not, return false immediately.
   - Build adjacency from edges.
   - Start a DFS/BFS from node 0. If we ever revisit a node (that’s not the parent), that’s a cycle. If after the DFS, we visited all nodes, it’s connected → valid tree.
2. **Disjoint Set (Union-Find)**:
   - Also straightforward. If `union(u, v)` fails at any point → cycle. In the end, if exactly one component remains, it’s a tree.

Either way is **O(n)** or **O(V+E)**.

---

### **DFS Approach** – Step by Step

1. If `edges.length != n-1` → return false.  
2. Build adjacency list.  
3. Keep a visited set to track visited nodes.  
4. Do a DFS from node 0 (assuming 0..n-1 are the node labels).  
   - If we try to visit a node that’s already visited but is **not** the parent -> cycle → false.  
5. After DFS, if visited.size == n → connected => true. Otherwise => false.

**Time Complexity**: O(V + E) = O(n + (n-1)) = O(n).  
**Space Complexity**: O(n) adjacency plus visited set.

---

## 5. Walk-through Example

Let’s take `n=5` and `edges=[[0,1],[0,2],[0,3],[1,4]]`.  
- `edges.length = 4`, which is `n-1`. Good sign.  
- Build adjacency:
  ```
  0 -> [1,2,3]
  1 -> [0,4]
  2 -> [0]
  3 -> [0]
  4 -> [1]
  ```
- Start DFS at node 0:
  - Visit 0, neighbors are 1,2,3.  
  - Visit 1 (unvisited), neighbors=0,4. 0 is parent, skip. Then 4.  
    - Visit 4, neighbors=1, so skip the parent 1 → no cycle.  
  - Return to 0 → visit 2
    - 2’s only neighbor is 0 (parent), skip → no cycle.  
  - Return to 0 → visit 3
    - 3’s only neighbor is 0 (parent), skip → no cycle.  
- End DFS with visited={0,1,2,3,4} → five nodes => connected, no cycle => `true`.

---

## 6. Implementation (DFS) with Comments

```java
public class Solution {
    public boolean validTree(int n, int[][] edges) {
        // Quick check
        if (edges.length != n - 1) return false;

        // Build adjacency
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);
        }

        Set<Integer> visited = new HashSet<>();
        // Perform DFS from node 0, parent=-1 (no parent)
        if (!dfs(0, -1, visited, adj)) {
            return false; // found a cycle
        }

        // Check if all nodes visited
        return (visited.size() == n);
    }

    private boolean dfs(int node, int parent, Set<Integer> visited, List<List<Integer>> adj) {
        // If we revisit a node => cycle
        if (visited.contains(node)) return false;

        visited.add(node);

        for (int nei : adj.get(node)) {
            if (nei == parent) {
                // This is the node we came from, skip
                continue;
            }
            // If dfs returns false => cycle found
            if (!dfs(nei, node, visited, adj)) {
                return false;
            }
        }
        return true;
    }
}
```

Line-by-line:
- We check the edge count.
- Build adjacency for undirected graph.
- `dfs()` returns false if a cycle is found.
- Finally, ensure we *visited all nodes* (connected).

---

## 7. Active Recall Q&A (Specific)

1. **Q**: Why do we do `edges.length != n-1` check first?  
   **A**: A tree with n nodes must have exactly n-1 edges. Otherwise not a tree.  
2. **Q**: In DFS, how do we detect a cycle in an undirected graph?  
   **A**: If we see a neighbor that’s already visited and it’s not the parent, that’s a cycle.  

---

## 8. Generalized Q&A

- **Q**: *Could we also use BFS?*  
  **A**: Yes, BFS with a queue. We do a similar check for re-visiting nodes.  
- **Q**: *What if we prefer union-find?*  
  **A**: Also valid. If `union(u, v)` ever fails, we have a cycle.

---

## 9. Summary

- **Category**: Graph, checking if undirected edges form a tree.  
- **Key**: A tree has n-1 edges, no cycle, fully connected.  
- **Solution**: Either DFS or Union-Find. Both O(n).  

---

## 10. Q&A for That Summary

1. **Q**: How do you check connectivity in DFS approach?  
   **A**: After DFS, see if visited.size == n.  
2. **Q**: If a cycle is found early, do we stop?  
   **A**: Yes, we return false immediately.

---

## 11. Variations / Follow-up

- A similar question might add extra edges or ask for the “extra” edge that forms a cycle (like #684).  

---

## 12. Analogy Explanation (5-year-old)

> Think of these nodes like houses, and each edge is a walkway. A “tree” means you can visit every house exactly once if you walk around—there are no loops or missing houses.

---

## 13. Comparison with Other Questions

- **#323 Number of Connected Components**: Instead of requiring 1 connected component, #323 just counts how many there are.  
- **#684 Redundant Connection**: It’s basically adding one extra edge to a tree, making it no longer valid.

---

# 323. Number of Connected Components in an Undirected Graph

## 1. Problem Restatement

- We have **n** nodes labeled from 0..n-1 and an array of edges.  
- We want the **count** of connected components in this undirected graph.

**A connected component** is a set of nodes such that each node is reachable from any other node in the same set.

### Constraints

- 1 <= n <= 100
- 0 <= edges.length <= n*(n-1)/2

---

## 2. Understanding & Visualization

We must see how many distinct “groups” or “islands” are in this unweighted, undirected graph.

For example, if:
```
n=6
edges=[[0,1],[1,2],[2,3],[4,5]]
```
We have:  
- Component #1: 0-1-2-3  
- Component #2: 4-5  
Hence, the answer is **2**.

---

## 3. Brute Force Approach

### Hint Questions

1. **Hint Q1**: Could we do a BFS/DFS from **every** node regardless of visited?  
2. **Hint Q2**: How do we avoid re-counting the same component?

**Naive**: We might re-check from each node and do a BFS for every single node. But that’s not too bad, as we can mark visited. The time complexity is still O(n + e).

---

## 4. Optimized Solutions

- A typical approach:  
  1. Build adjacency list.  
  2. Keep a `visited` array.  
  3. For each node, if not visited, do BFS/DFS, marking everything in that connected component. Then increment `count`.  
  4. Return `count`.

**Union-Find** is also an option. Each edge `u,v` we union sets. The final number of disjoint sets is the answer.

**Time**: O(V+E).  

---

## 5. Walk-through Example

Using the example `n=6`, `edges=[[0,1],[1,2],[2,3],[4,5]]`:  
- adjacency might be:
  ```
  0 -> [1]
  1 -> [0,2]
  2 -> [1,3]
  3 -> [2]
  4 -> [5]
  5 -> [4]
  ```
- visited = [false,false,false,false,false,false] initially.  
- i=0 => not visited => DFS => mark 0,1,2,3 => visited = [true,true,true,true,false,false]. `count=1`.  
- i=1 => visited => skip  
- i=2 => visited => skip  
- i=3 => visited => skip  
- i=4 => not visited => new DFS => marks 4,5 => visited= [true,true,true,true,true,true]. `count=2`.  
- i=5 => visited => skip.  

Answer => `2`.

---

## 6. Implementation (DFS) with Comments

```java
public class Solution {
    public int countComponents(int n, int[][] edges) {
        // Build adjacency
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }
        for (int[] e : edges) {
            adj.get(e[0]).add(e[1]);
            adj.get(e[1]).add(e[0]);
        }

        boolean[] visited = new boolean[n];
        int count = 0;

        // For each node, if not visited => new component
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                count++;
                dfs(i, adj, visited);
            }
        }
        return count;
    }

    private void dfs(int node, List<List<Integer>> adj, boolean[] visited) {
        // Mark visited
        visited[node] = true;
        for (int nei : adj.get(node)) {
            if (!visited[nei]) {
                dfs(nei, adj, visited);
            }
        }
    }
}
```

---

## 7. Active Recall Q&A (Specific)

1. **Q**: Each time we find an unvisited node, why do we increment `count`?  
   **A**: Because that indicates a brand-new connected component.  
2. **Q**: Could BFS do the same job?  
   **A**: Yes, BFS is equally valid.

---

## 8. Generalized Q&A

- **Q**: *How do we handle an edge case if no edges?*  
  **A**: Then each node is its own component => count = n.

---

## 9. Summary

- We do a DFS/BFS or DSU approach to count how many separate connected groups exist.  
- Time complexity: O(n + e).

---

## 10. Q&A for That Summary

1. **Q**: Why do we skip visited nodes?  
   **A**: Because they belong to a previously discovered component.  
2. **Q**: If edges are large, is it still feasible?  
   **A**: Yes, up to n*(n-1)/2 edges is fine for n=100 (the constraints).

---

## 11. Variations / Follow-up

- Weighted edges => typically not relevant if we only care about connected components.  
- Directed graph => then we care about strongly connected components, which is a different approach (Kosaraju or Tarjan).

---

## 12. Analogy Explanation (5-year-old)

> Imagine you’re grouping your toys into boxes, where each box is a connected piece. You pick an unvisited toy, see all the toys attached to it, and that’s one group. Then you take another unvisited toy, that’s a new group, and so on.

---

## 13. Comparison with Other Questions

- **#261 Valid Tree**: That’s specifically checking if there’s exactly **1** connected component *and* no cycles.  
- Here we just count how many components, ignoring cycles.

---

# 684. Redundant Connection

## 1. Problem Restatement

We have `n` nodes labeled 1..n forming an **initial tree** with `n-1` edges. Then 1 extra edge was added, forming a cycle. The graph is now of length `n` edges. We want to **return** the extra edge that forms a cycle. If multiple answers, return the **last** edge in the input that forms a cycle.

### Constraints

- 3 <= n <= 100
- The input edges always form a connected graph with exactly 1 cycle after the extra edge is added.

---

## 2. Understanding & Visualization

Originally, with `n-1` edges, we had no cycles (like a tree). The new edge introduced the first cycle. So we want to find that “redundant” edge.

---

## 3. Brute Force Approach

### Hint Questions

1. **Hint Q1**: If we add edges one by one, how do we detect if adding the current edge forms a cycle?  
2. **Hint Q2**: Could we do a DFS each time we add an edge to see if it merges two already-connected nodes?

**Naive** approach:  
- For each edge in the list (in order), temporarily add it to the graph, run a DFS to see if a cycle is formed. This leads to O(E*(V+E)) time.

---

## 4. Optimized Solutions

**Union-Find** (Disjoint Set Union) is a very standard approach:
- Keep track of parent sets.  
- For each edge `(u,v)` in the input order, do `union(u,v)`.  
  - If `u` and `v` are already in the same set, that edge is forming a cycle → that’s the redundant edge.  
  - We return that edge immediately.

**Time**: O(n α(n)) ~ O(n).  
**Space**: O(n) for DSU arrays.

---

## 5. Walk-through Example

Edges: `[[1,2],[1,3],[2,3]]`, n=3.  
- Step1: union(1,2) => okay, no cycle.  
- Step2: union(1,3) => okay, no cycle.  
- Step3: union(2,3) => 2,3 already have same root => cycle => return `[2,3]`.

---

## 6. Implementation (Union-Find) with Detailed Comments

```java
public class Solution {
    public int[] findRedundantConnection(int[][] edges) {
        int n = edges.length; 
        DSU dsu = new DSU(n+1); // because nodes labeled 1..n

        for(int[] edge : edges) {
            int u = edge[0], v = edge[1];
            // If union returns false => already in same set => cycle
            if(!dsu.union(u, v)) {
                return edge; // this is the redundant edge
            }
        }
        // theoretically never gets here if input is valid
        return new int[0];
    }

    class DSU {
        int[] parent, rank;

        public DSU(int size) {
            parent = new int[size];
            rank = new int[size];
            // initialize
            for(int i=0; i<size; i++){
                parent[i] = i;
                rank[i] = 1;
            }
        }
        public int find(int x) {
            if(parent[x] != x) {
                parent[x] = find(parent[x]);
            }
            return parent[x];
        }
        public boolean union(int a, int b) {
            int pa = find(a), pb = find(b);
            if(pa == pb) {
                return false; // same set => cycle if we union
            }
            // union by rank 
            if(rank[pa] > rank[pb]) {
                parent[pb] = pa;
                rank[pa] += rank[pb];
            } else {
                parent[pa] = pb;
                rank[pb] += rank[pa];
            }
            return true;
        }
    }
}
```

Step by step, each edge is tested for cycle. The first time union fails, that’s the extra edge.

---

## 7. Active Recall Q&A (Specific)

1. **Q**: Why do we do `n+1` in DSU?  
   **A**: Nodes can be 1..n, so we need an array that goes up to index n.  
2. **Q**: If union returns false, that indicates what?  
   **A**: That means a cycle is formed because the two nodes share the same parent.

---

## 8. Generalized Q&A

- **Q**: *Could we do a DFS approach each time we add an edge?*  
  **A**: Yes, but it’s less efficient. DSU is simpler here.

---

## 9. Summary

- We keep adding edges. The moment we add an edge connecting two nodes already in the same set => that’s the redundant edge forming a cycle.  
- Time complexity ~ O(n).

---

## 10. Q&A for That Summary

1. **Q**: If there’s more than one possible redundant edge, which do we select?  
   **A**: The problem states we return the last such edge found in the input order.

---

## 11. Variations / Follow-up

- Weighted edges => not relevant for detecting cycles.  
- If the graph was 0-indexed, we’d just adjust DSU range.

---

## 12. Analogy (5-year-old)

> You have a chain ring of n links that was all connected in a line. If you add one extra link connecting two rings that are already connected, you get a loop. That’s the “redundant link.”

---

## 13. Comparison with Other Questions

- **#261**: checks if a graph is a tree. #684 extends that by adding an extra edge, so we identify which edge breaks the tree property.

---

# 127. Word Ladder

## 1. Problem Restatement

Given:
- A `beginWord`
- An `endWord`
- A list of valid words (`wordList`)

At each step, you can transform the current word into another word in `wordList` by changing *exactly one letter*, provided the rest of the letters match. Return the **length** of the shortest such transformation sequence from `beginWord` to `endWord`. If no sequence is possible, return 0.

### Constraints

- All words in `wordList` are the same length as `beginWord` and contain only lowercase letters.
- The dictionary size can be up to ~1000 in many variations (here up to 100 in your examples).
- `endWord` might not even be in `wordList` => immediate return 0 if so.

---

## 2. Understanding & Visualization

We can view each word as a node in a graph. Two words are connected if they differ by exactly 1 letter. Then we do a **BFS** from `beginWord` to find the **shortest path** to `endWord`.

For example:
```
beginWord = "hit"
endWord   = "cog"
wordList  = ["hot","dot","dog","lot","log","cog"]
```
One shortest transformation is: `hit -> hot -> dot -> dog -> cog`, which has length = 5.

---

## 3. Brute Force Approach

### Hint Questions

1. **Hint Q1**: Could we just compare every pair of words to see if they differ by 1 letter, build a big adjacency?  
2. **Hint Q2**: How do we handle BFS so we don’t visit a word multiple times?

**Naive**:  
- We do pairwise comparison for adjacency => O(n^2 * m) if n is the number of words, m is the word length. Then BFS => O(n + e). Might be feasible for smaller constraints.

---

## 4. Optimized Strategies

We can use:
1. **On-the-fly BFS**: Generate neighbors by changing each letter (from 'a' to 'z') and checking if the new word is in `wordList`.  
2. **Precompute wildcard patterns** (like “h*t” => “hot”, “hat”, etc.). This speeds up adjacency.  

**Either way** BFS is the main approach, as BFS finds the shortest path in an unweighted graph.

---

## 5. Walk-through

Let’s do `beginWord="hit", endWord="cog"`.  
- Start BFS queue: `["hit"]`, step=1.  
- For each word we pop, we generate all possible 1-letter transformations that exist in wordList.  
- Mark them visited so we don’t revisit.  
- Continue until we find `endWord`.

---

## 6. Implementation (Typical BFS) with Comments

```java
public class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        // if endWord not in the list, no solution
        if (!wordSet.contains(endWord)) return 0;

        Queue<String> q = new LinkedList<>();
        q.offer(beginWord);
        int steps = 1; // counting the start word as step 1

        while (!q.isEmpty()) {
            int size = q.size();

            for (int i = 0; i < size; i++) {
                String current = q.poll();
                // if we've reached endWord
                if (current.equals(endWord)) {
                    return steps;
                }

                // Explore neighbors by changing each letter
                for (int pos = 0; pos < current.length(); pos++) {
                    char[] arr = current.toCharArray();
                    char orig = arr[pos];

                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == orig) continue; // no change
                        arr[pos] = c;
                        String newWord = new String(arr);

                        if (wordSet.contains(newWord)) {
                            wordSet.remove(newWord); // mark visited
                            q.offer(newWord);
                        }
                    }
                    // restore
                    arr[pos] = orig;
                }
            }
            // after exploring one entire level => steps++
            steps++;
        }
        // can't reach endWord
        return 0;
    }
}
```

---

## 7. Active Recall Q&A (Specific)

1. **Q**: Why do we remove `newWord` from `wordSet`?  
   **A**: To prevent revisiting. Once used, no need to queue again.  
2. **Q**: Why BFS?  
   **A**: BFS is perfect for shortest path in an unweighted scenario.

---

## 8. Generalized Q&A

- **Q**: *What if there are multiple shortest transformations?*  
  **A**: BFS finds one valid shortest distance. That’s enough.  

---

## 9. Summary

- **Category**: Graph BFS on words.  
- **Key**: We treat transformations as edges, find min steps with BFS.  
- **Complexity**: O(m*n*26) ~ O(m*n).

---

## 10. Q&A for That Summary

1. **Q**: If `endWord` is missing, immediate answer is 0, why?  
   **A**: Because we can’t reach a word that’s not in the dictionary.  
2. **Q**: Could a DFS approach find the shortest path?  
   **A**: Typically BFS is more straightforward for shortest path in an unweighted graph. DFS would need to try all paths.

---

## 11. Variations / Follow-up

- **Bi-directional BFS** can speed up the search.  
- Return the actual path, not just length => we’d track parents.

---

## 12. Analogy Explanation (5-year-old)

> Imagine each word as a stepping stone across a river. You can only jump to another stone if it differs by one letter. BFS is like exploring all possible jumps level by level, so we find the shortest path to the final stone.

---

## 13. Comparison with Other Questions

- Similar BFS pattern as **Rotting Oranges** (#994) or **Walls and Gates** (#286), but the graph structure is different (words vs. grid).

---

## Final Note

We’ve now thoroughly (re)explained each question from **Graph Valid Tree (#261)** onward with the same depth and structure as **Number of Islands (#200)**. Each has:
- Understanding/Visualization
- Hints for brute force
- A well-detailed optimized approach (DFS/BFS/Union-Find)
- Time/Space complexities
- Walk-through examples
- Full code with line-by-line commentary
- Specific & generalized Q&A
- Summaries, analogies, comparisons

**We hope this comprehensive explanation helps** you see the consistent patterns of BFS, DFS, and Union-Find across these graph problems, and how each problem’s twist changes the specifics of the approach or the checks we do. Good luck and happy studying!
~~~