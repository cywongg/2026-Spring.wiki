~~~
# Surrounded Regions - BFS vs DFS Walkthrough

Let me walk you through **LeetCode 130: Surrounded Regions** using both templates.

**Problem**: Given an m x n matrix `board` containing 'X' and 'O', capture all regions that are 4-directionally surrounded by 'X'. A region is captured by flipping all 'O's into 'X's.

**Key Insight**: Instead of finding surrounded regions (hard), find **non-surrounded** regions (easier). Any 'O' connected to the border cannot be surrounded.

---

## **BFS Solution - Step by Step**

### **Intuition**
Think of it like **flooding from the edges**:
- Start from all 'O's on the border (these are safe)
- Mark all 'O's connected to border 'O's as safe (using BFS)
- After marking, flip all unmarked 'O's to 'X' (they're surrounded)

### **Code with Template**

```python
def solve(board):
    if not board or not board[0]:
        return
    
    rows, cols = len(board), len(board[0])
    
    # ===== 1. PRE-CHECKS =====
    # Check constraints - already done above
    
    # Set up directions (4-directional: up, down, left, right)
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    
    # ===== 2. BFS PREPARATION =====
    from collections import deque
    queue = deque()
    visited = set()  # Track which 'O's are connected to border
    
    # Multi-source BFS: Add ALL border 'O's as starting points
    # Why? Because any 'O' connected to border is safe
    for r in range(rows):
        for c in range(cols):
            # Check if it's on the border AND is an 'O'
            if (r == 0 or r == rows-1 or c == 0 or c == cols-1) and board[r][c] == 'O':
                queue.append((r, c))
                visited.add((r, c))
    
    # ===== 3. CALL BFS =====
    def bfs():
        # While still have rooms in the book (queue not empty)
        while queue:
            # Cross out first room (dequeue)
            row, col = queue.popleft()
            
            # Check all 4 neighbors
            for dr, dc in directions:
                new_row, new_col = row + dr, col + dc
                
                # Check if neighbor is valid:
                # 1. Within boundaries
                # 2. Not visited yet
                # 3. Is an 'O' (not 'X')
                if (0 <= new_row < rows and 
                    0 <= new_col < cols and 
                    (new_row, new_col) not in visited and 
                    board[new_row][new_col] == 'O'):
                    
                    # Stick a sticker (mark as visited)
                    visited.add((new_row, new_col))
                    # Write in book (add to queue)
                    queue.append((new_row, new_col))
    
    bfs()
    
    # ===== 4. PREPARE RETURN VALUE =====
    # Flip all 'O's that are NOT in visited (these are surrounded)
    for r in range(rows):
        for c in range(cols):
            if board[r][c] == 'O' and (r, c) not in visited:
                board[r][c] = 'X'
```

### **BFS Walkthrough Example**

```
Original board:
X X X X
X O O X
X X O X
X O X X

Step 1: Find border O's (marked with *)
X X X X
X O O X
X X O X
X *O X X  ← This O is on border (row 3, col 1)

Step 2: BFS from border O's
- Start: queue = [(3,1)], visited = {(3,1)}
- Process (3,1): check neighbors
  - (2,1) is 'X' → skip
  - (3,0) is 'X' → skip
  - (3,2) is 'X' → skip
  - (4,1) out of bounds → skip
- Queue is now empty

Step 3: Flip unmarked O's
X X X X
X X X X  ← These O's were NOT visited → flip to X
X X X X  ← These O's were NOT visited → flip to X
X O X X  ← This O was visited → keep as O

Final result:
X X X X
X X X X
X X X X
X O X X
```

---

## **DFS Solution - Step by Step**

### **Intuition**
Same strategy, but instead of **flooding level-by-level** (BFS), we **explore one path completely** before trying another (DFS).

### **Code with Template**

```python
def solve(board):
    if not board or not board[0]:
        return
    
    rows, cols = len(board), len(board[0])
    
    # ===== 1. PRE-CHECKS =====
    # Set up directions
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    
    # ===== 2. DFS PREPARATION =====
    visited = set()  # Defined outside DFS (persists across recursive calls)
    # No queue needed!
    
    # ===== 3. CALL DFS =====
    def dfs(row, col):
        # Mark current cell as visited (stick chalk mark)
        visited.add((row, col))
        
        # Explore all 4 neighbors (try each tunnel)
        for dr, dc in directions:
            new_row, new_col = row + dr, col + dc
            
            # Check if neighbor is valid and not visited
            if (0 <= new_row < rows and 
                0 <= new_col < cols and 
                (new_row, new_col) not in visited and 
                board[new_row][new_col] == 'O'):
                
                # Go deep into this path (recurse immediately)
                dfs(new_row, new_col)
    
    # Multi-source DFS: Call DFS from all border O's
    for r in range(rows):
        for c in range(cols):
            if (r == 0 or r == rows-1 or c == 0 or c == cols-1) and board[r][c] == 'O':
                if (r, c) not in visited:  # Avoid re-processing
                    dfs(r, c)
    
    # ===== 4. PREPARE RETURN VALUE =====
    for r in range(rows):
        for c in range(cols):
            if board[r][c] == 'O' and (r, c) not in visited:
                board[r][c] = 'X'
```

### **DFS Walkthrough Example**

```
Same board:
X X X X
X O O X
X X O X
X O X X

Step 1: Find border O at (3,1)

Step 2: DFS from (3,1)
- Call dfs(3, 1)
  - Mark (3,1) as visited
  - Check neighbor (2,1) → it's 'X', skip
  - Check neighbor (3,0) → it's 'X', skip
  - Check neighbor (3,2) → it's 'X', skip
  - No valid neighbors, return

Step 3: Flip unmarked O's
- (1,1), (1,2), (2,2) were NOT visited → flip to X
- (3,1) was visited → keep as O
```

---

## **Key Differences Illustrated**

### **BFS (Level-by-level exploration)**
```
Starting from (3,1):
Level 0: (3,1)
Level 1: Check all direct neighbors of (3,1)
Level 2: Check all neighbors of Level 1 cells
...
```

### **DFS (Deep path exploration)**
```
Starting from (3,1):
- Go to (3,1)
  - Try going up to (2,1) → blocked by X
  - Try going down → out of bounds
  - Try going left to (3,0) → blocked by X
  - Try going right to (3,2) → blocked by X
  - Return back
```

---

## **When to Use Which?**

**Use BFS** when:
- You need shortest path
- You want to explore level-by-level
- Memory is okay (queue can get large)

**Use DFS** when:
- You want simpler code (recursion is often cleaner)
- Memory is constrained (only stores current path)
- You need to explore all possibilities (backtracking)

For **Surrounded Regions**, both work equally well! DFS is often preferred because it's simpler to write.

Does this clarify how both templates apply to this problem?
~~~