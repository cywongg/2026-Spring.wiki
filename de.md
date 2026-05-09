<ul>
<li>[ ]  add an output grid to track my progress here</li>
</ul>
<p>&lt;aside&gt;
💡</p>
<ul>
<li>
<p><strong>[Grid algo decision] When DSA question is given a grid/ graph like structure, how to come up with algo?</strong></p>
<p>Need to traverse a grid/graph? ⇒ BFS / DFS algo can help to traverse a grid/graph</p>
<p><strong>How to decide BFS/ DFS?</strong></p>
<ul>
<li>ultimately, both will traverse all nodes, no matter which source you start the traversal, if you let it run until the end</li>
<li>the difference is in: HOW
<ul>
<li>BFS traverse layer by later ⇒ if you set a certain criteria, you can find the nearest one from source that matches your criteria</li>
<li>DFS ⇒ go to the deepest ⇒ backtrack
&lt;/aside&gt;</li>
</ul>
</li>
</ul>
</li>
</ul>
<p>&lt;aside&gt;
💡</p>
<ul>
<li>
<p><strong>When you know it is BFS, how you come up with the pseudocode / real code?</strong></p>
<ul>
<li><strong>What types of of BFS?</strong>
<ol>
<li>level order traversal
<ul>
<li>to get the distance from the source
<ul>
<li>⇒ count how many items in the current queue, then put a mark to it, then increment the next round’s customer by 1 minute / 1 distance</li>
</ul>
</li>
</ul>
</li>
<li>node by node traversal
<ol>
<li>have the distance in the item as a field, then increase the minute / distance one by one</li>
</ol>
</li>
</ol>
</li>
<li><strong>What is the usual BFS setup?</strong>
<ol>
<li>pre-checks
<ol>
<li>get grid dimensions
<ol>
<li>check constraints (e.g. grid size)</li>
</ol>
</li>
<li>set up return value</li>
<li>set up directions</li>
</ol>
</li>
<li>bfs preparation
<ol>
<li>set up queue</li>
<li>set up visited</li>
</ol>
</li>
<li>call bfs</li>
<li>prepare return value</li>
</ol>
</li>
<li><strong>What is the bfs structure?</strong>
<ul>
<li><strong>Analogy:</strong></li>
<li>go to a museum to visit all rooms
<ol>
<li>handle first one that we see
<ol>
<li>go to entrance</li>
<li>stick a sticker on the door</li>
<li>write it down in the book</li>
</ol>
</li>
<li>as long as there’re still items on book
<ol>
<li>cross it</li>
<li>check if there’re neighbours</li>
<li>for each neighbour
<ol>
<li>stick a sticker</li>
<li>write it down in the book</li>
</ol>
</li>
</ol>
</li>
</ol>
</li>
</ul>
</li>
</ul>

Analogy | Code | Comment/ Adaptation
-- | -- | --
• Set up the book to jot down the rooms |   |  


<p>mark given node as visited</p>
<p>for each neighbour of the given node, call dfs |  |
|  |  |  |
|  |  |  |</p>
</li>
</ul>
</li>
</ul>
<p>&lt;/aside&gt;</p>
<h1><strong>Reverse BFS/ DFS</strong></h1>
<h2><strong>417. Pacific Atlantic Water Flow</strong></h2>
<ol>
<li>
<p><strong>Problem Statement</strong></p>
<p>We have a matrix <code>heights[r][c]</code>. Water flows from a cell to <strong>neighboring</strong> cells with <strong>lower or equal</strong> height. The island borders:</p>
<ul>
<li>Top/left =&gt; Pacific Ocean</li>
<li>Bottom/right =&gt; Atlantic Ocean</li>
</ul>
<p>We want all <code>(r,c)</code> from which water can eventually <strong>reach</strong> both oceans.</p>
</li>
</ol>
<ul>
<li>
<p><strong>Understand</strong></p>
<ul>
<li>
<p>clarify inputs / outputs?</p>
<p><strong>Input:</strong> A 2D grid (list of lists) where <code>heights[r][c]</code> represents the height at position (r, c)</p>
<p><strong>Output:</strong> A list of coordinates <code>[[r1, c1], [r2, c2], ...]</code> representing cells that can reach both oceans</p>
</li>
<li>
<p>edge cases - no grid / only 1 block?</p>
<ul>
<li>not impossible to have no grid given the question constraint</li>
<li>only 1 block will be handled by normal algo</li>
</ul>
</li>
<li>
<p>happy path?</p>
<ul>
<li>Given a valid grid with varying heights, we find all positions where rainwater could theoretically flow to both the Pacific (top/left borders) and Atlantic (bottom/right borders) oceans.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Match</strong></p>
<ul>
<li>
<blockquote>
<p>grid ⇒ <strong>naive</strong>: bfs/dfs for traversal</p>
</blockquote>
<p>&lt;aside&gt;
💡</p>
<ul>
<li>BFS/DFS needs a starting point. Two options:
<ol>
<li><strong>From each cell (source)</strong> → Check if that cell can reach both oceans</li>
<li><strong>From ocean borders (destinations)</strong> → Check which cells each ocean can reach
&lt;/aside&gt;</li>
</ol>
</li>
</ul>
<p>&lt;aside&gt;
💡</p>
<p><strong>Why start from edges (Option 2)?</strong></p>
<ul>
<li>
<p><strong>Avoids redundancy:</strong> Starting from each cell means exploring the same paths multiple times across different starting points → O((m×n)²)</p>
</li>
<li>
<p><strong>Single traversal per ocean:</strong> Starting from all ocean borders at once (multi-source) visits each cell at most once per ocean → O(m×n)</p>
</li>
<li>
<p><strong>Natural visited tracking:</strong> Mark cells as ocean-reachable when first encountered, preventing double counting
&lt;/aside&gt;</p>
</li>
<li>
<p>original explanation:</p>
<p>&lt;aside&gt;
💡</p>
<ul>
<li>
<p>bfs/dfs need to decide: from which point to start? (always want to get from one place to another)</p>
<p>2 options:</p>
<ol>
<li>from source</li>
<li>from destination
&lt;/aside&gt;</li>
</ol>
</li>
<li>
<p>easier from edge, otherwise from cell it’ll double count (because there could be many path go get from one to another)</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Plan</strong></p>
<ul>
<li>
<blockquote>
<p>DFS ⇒ pull out DFS template, fill out the missing/ moving parts</p>
</blockquote>
<ol>
<li>initial checks
<ul>
<li>Get dimensions</li>
</ul>
</li>
<li>set up return value
<ul>
<li><code>pacific[][]</code>, <code>atlantic[][]</code> matrices</li>
<li><code>result = []</code> list</li>
</ul>
</li>
<li>algo
<ol>
<li>how to set starting point
<ul>
<li><strong>Starting points:</strong> All border cells in queues (multi-source)</li>
</ul>
</li>
<li>how to set neighbour
<ol>
<li><strong>Neighbors:</strong> 4 directions, check <code>neighbor_height &gt;= current_height</code> (reverse flow!)</li>
</ol>
</li>
</ol>
<ul>
<li><strong>BFS logic:</strong> Mark visited, explore neighbors, repeat</li>
</ul>
</li>
<li>finalize return value
<ul>
<li>Intersection loop</li>
<li>Return coordinate list</li>
</ul>
</li>
</ol>
</li>
</ul>
<p>&lt;aside&gt;
💡</p>
<p><strong>Is BFS or DFS better in this case?</strong></p>
<ul>
<li><strong>No recursion depth issues</strong> on large grids</li>
<li><strong>Multi-source BFS is cleaner</strong> - all borders spread simultaneously like waves</li>
<li><strong>More intuitive</strong> for &quot;flooding from borders&quot; concept</li>
<li>Both have same O(m×n) complexity, but BFS is safer
&lt;/aside&gt;</li>
</ul>
</li>
<li>
<p><strong>Implement</strong></p>
<pre><code class="language-java">from collections import deque
from typing import List

class Solution:
    def pacificAtlantic(self, heights: List[List[int]]) -&gt; List[List[int]]:
        
        # ========== 1. INITIAL CHECKS ==========
        # Check if grid is empty or has no columns
        if not heights or not heights[0]:
            return []
        
        # Get grid dimensions
        rows = len(heights)
        cols = len(heights[0])
        
        # Define 4 directions for neighbor exploration: right, left, down, up
        directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
        
        # ========== 2. SET UP RETURN VALUE ==========
        # Create two visited matrices to track which ocean can reach each cell
        pacific = [[False] * cols for _ in range(rows)]
        atlantic = [[False] * cols for _ in range(rows)]
        
        # Initialize result list to store coordinates
        result = []
        
        # ========== 3. ALGORITHM ==========
        
        # BFS helper function to flood from ocean borders
        def bfs(queue, visited):
            &quot;&quot;&quot;
            Performs BFS from multiple starting points (ocean borders)
            Marks all cells that the ocean can reach
            &quot;&quot;&quot;
            # Mark all starting border cells as visited before BFS begins
            for r, c in queue:
                visited[r][c] = True
            
            # BFS traversal: process cells level by level
            while queue:
                # Dequeue current cell
                curr_row, curr_col = queue.popleft()
                
                # Explore all 4 neighbors of current cell
                for dr, dc in directions:
                    # Calculate neighbor coordinates
                    new_row = curr_row + dr
                    new_col = curr_col + dc
                    
                    # Check if neighbor is valid:
                    # 1. In bounds (within grid boundaries)
                    if (0 &lt;= new_row &lt; rows and 
                        0 &lt;= new_col &lt; cols and
                        # 2. Not already visited (avoid reprocessing)
                        not visited[new_row][new_col] and
                        # 3. Can flow uphill (neighbor height &gt;= current height)
                        # This is REVERSE flow: ocean flooding inland
                        heights[new_row][new_col] &gt;= heights[curr_row][curr_col]):
                        
                        # Add valid neighbor to queue for processing
                        queue.append((new_row, new_col))
                        # Mark neighbor as visited immediately to prevent duplicates
                        visited[new_row][new_col] = True
        
        
        # ========== 3a. HOW TO SET STARTING POINTS ==========
        # Initialize queues for multi-source BFS
        pacific_queue = deque()
        atlantic_queue = deque()
        
        # Add Pacific border cells (top row and left column)
        # Top row: all cells in row 0
        for c in range(cols):
            pacific_queue.append((0, c))
        # Left column: all cells in column 0 (skip (0,0) to avoid duplicate)
        for r in range(1, rows):
            pacific_queue.append((r, 0))
        
        # Add Atlantic border cells (bottom row and right column)
        # Bottom row: all cells in last row
        for c in range(cols):
            atlantic_queue.append((rows - 1, c))
        # Right column: all cells in last column (skip bottom-right corner to avoid duplicate)
        for r in range(rows - 1):
            atlantic_queue.append((r, cols - 1))
        
        
        # ========== 3b. RUN BFS FROM BOTH OCEANS ==========
        # Run BFS from Pacific ocean borders
        # This marks all cells that Pacific can reach
        bfs(pacific_queue, pacific)
        
        # Run BFS from Atlantic ocean borders
        # This marks all cells that Atlantic can reach
        bfs(atlantic_queue, atlantic)
        
        
        # ========== 4. FINALIZE RETURN VALUE ==========
        # Find intersection: cells reachable by BOTH oceans
        # Iterate through every cell in the grid
        for r in range(rows):
            for c in range(cols):
                # If cell is marked True in both matrices, add to result
                if pacific[r][c] and atlantic[r][c]:
                    result.append([r, c])
        
        # Return list of coordinates that can reach both oceans
        return result
</code></pre>
</li>
<li>
<p><strong>Review</strong></p>
<pre><code class="language-java">&quot;Let me verify with a 2×2 grid:

[Draw grid quickly]

heights = [[1,2], [3,4]]

Pacific BFS from top/left borders:
- Starts at (0,0), (0,1), (1,0)
- (1,1) gets added because 4 &gt;= 2
- All 4 cells reach Pacific ✓

Atlantic BFS from bottom/right borders:
- Starts at (1,0), (1,1), (0,1)
- (0,0) cannot be reached: 1 &lt; 4 (can't flow uphill)
- Only 3 cells reach Atlantic ✓

Intersection: (0,0) excluded, others included
Result: [[0,1], [1,0], [1,1]]

Edge cases: empty grid, single cell, all equal - all handled &quot;
</code></pre>
</li>
<li>
<p><strong>Evaluate</strong></p>
<ul>
<li><strong>Why BFS over DFS?</strong>
<ul>
<li>BFS uses a queue (iterative) → no stack overflow risk</li>
<li>DFS uses recursion → could overflow on 1000×1000 grid</li>
<li>Both are O(m×n) time, but BFS is safer for production</li>
</ul>
</li>
<li><strong>Time Complexity: O(m × n)?</strong>
<ul>
<li>Each cell visited <strong>once per ocean</strong> (twice total)</li>
<li>Not once per cell-pair (which would be quadratic)</li>
<li>BFS ensures no duplicate processing via <code>visited</code> array</li>
<li>This is <strong>optimal</strong> - we must examine every cell at least once</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>Recommended answer structure</h2>
<p><strong>UMPIRE Method:</strong></p>
<ul>
<li><strong>Understand</strong>
<ul>
<li>Ask clarifying questions and use examples to understand what the interviewer wants out of this problem.</li>
<li>Choose a “happy path” test input, different than the one provided, and a few edge case inputs.</li>
<li>Verify that you and the interviewer are aligned on the expected inputs and outputs.</li>
</ul>
</li>
<li><strong>Match</strong>
<ul>
<li>See if this problem matches a problem category (e.g. Strings/Arrays) and strategies or patterns within the category</li>
</ul>
</li>
<li><strong>Plan</strong>
<ul>
<li>Sketch visualizations and write pseudocode</li>
<li>Walk through a high level implementation with an existing diagram</li>
</ul>
</li>
<li><strong>Implement</strong>
<ul>
<li>Implement the solution (make sure to know what level of detail the interviewer wants)</li>
</ul>
</li>
<li><strong>Review</strong>
<ul>
<li>Re-check that your algorithm solves the problem by running through important examples</li>
<li>Go through it as if you are debugging it, assuming there is a bug</li>
</ul>
</li>
<li><strong>Evaluate</strong>
<ul>
<li>Finish by giving space and run-time complexity</li>
<li>Discuss any pros and cons of the solution</li>
</ul>
</li>
</ul>
<p>e.g.</p>
<p><strong>Understand (happy path):</strong> Human explanation - &quot;what are we looking for?&quot;</p>
<p><strong>Match:</strong> Technical pattern - &quot;this is a multi-source BFS problem&quot;</p>
<p><strong>Plan:</strong> Algorithm details - &quot;start BFS from borders, mark visited, find intersection&quot;</p>
<!-- notionvc: a7ef3edc-4a18-49b3-9b53-e33a3adad8e0 -->