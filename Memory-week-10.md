~~~
*Thinking...*

> The user wants me to explain all the slides from Module 10 on Memory Management Architecture in a specific order, with:
> 1. Intuitive explanations with all details
> 2. Tables and emojis where helpful
> 3. Headings as questions for active recall
> 4. Tricky exam points
> 5. Hierarchical organization
> 6. Show how concepts relate to each other
> 
> Let me organize this comprehensively following the requested order.

# 🧠 Module 10: Memory Management Architecture — The Complete Guide

---

## 🗺️ Big Picture: How Do All These Concepts Fit Together?

Think of it like running a restaurant kitchen 🍳:

| Analogy | Actual Concept |
|---------|---------------|
| The recipe book (all dishes you *could* make) | **Virtual Memory** (entire address space) |
| Your small kitchen counter (limited workspace) | **Physical Memory / RAM** (page frames) |
| The pantry in the back (slower to access) | **Swap File on Disk** |
| The recipe index telling you where each ingredient is | **Page Table** |
| A sticky note on the counter with your most-used items | **TLB** (Translation Lookaside Buffer) |
| Deciding which dish to put away when counter is full | **Page Replacement Algorithm** |
| Breaking recipes into fixed-size cards | **Paging** (dividing memory into pages) |

The flow is: **CPU generates virtual address → MMU translates it (via TLB or Page Table) → Physical address found → Data accessed from RAM (or page fault triggers disk access)**

---

# 📘 PART 1: Virtual Memory Architecture

---

## ❓ What Is Virtual Memory and Why Do We Need It?

Every process gets its own **virtual address space** — a private, isolated view of memory. This is "virtual" because at creation, it doesn't correspond to actual physical locations yet. The OS creates a standardized layout for every process with four segments: **Code, Data, Heap, and Stack**.

**Key benefits:**
- **Isolation** 🔒: Process A can't touch Process B's memory because they each have their own virtual address space
- **Abstraction**: Programs don't need to worry about where they physically live in RAM
- **Flexibility**: The mapping between virtual and physical can change during execution
- **Overcommitment**: Virtual memory can be *larger* than physical memory — infrequently used parts get stored on disk (swap file)

The **Memory Management Unit (MMU)** is the hardware component that performs the translation from virtual addresses to physical addresses. It sits between the CPU and physical memory.

## ❓ How Are Virtual Addresses Organized?

On modern systems, virtual addresses are typically 32 or 64 bits wide. A 32-bit address gives each process \(2^{32}\) bytes = **4 GB** of virtual memory. A 64-bit address gives \(2^{64}\) bytes — an astronomically large space.

Physical memory is usually **much smaller** than this. That's the whole point — virtual memory gives the *illusion* of large memory while the OS juggles what's actually in RAM.

There are two ways to organize virtual addresses: **Paging** (fixed-size chunks) and **Segmentation** (variable-size logical units like code, stack, heap, data). Modern systems primarily use paging.

## ❓ What Does the Paging Architecture Look Like?

The architecture involves:

```
CPU → generates virtual address
  ↓
MMU → translates to physical address (using page table, TLB)
  ↓
Physical Memory Frames ←→ Disk Controller ←→ Swap File (via I/O Bus)
```

When the CPU executes an instruction like `MOV R, M`, M is a virtual address. The MMU translates it to a physical address to actually fetch/store data.

> 🎯 **Exam Trap**: Virtual address spaces of different processes are **distinct**. Two processes can both use virtual address `0x1000` but they map to completely different physical locations.

---

# 📘 PART 2: Paging

---

## ❓ What Are Pages and Page Frames, and How Do They Relate?

Physical memory is divided into fixed-size chunks called **page frames** (or just frames). Virtual memory is divided into equal-sized chunks called **pages**. The crucial rule: **page size = frame size** (typically 4KB on Linux).

| Property | Virtual Page | Page Frame |
|----------|-------------|------------|
| Lives in | Virtual address space | Physical RAM |
| Size | Fixed (e.g., 4KB) | Fixed (same as page) |
| Count (32-bit, 4KB pages) | \(2^{20}\) ≈ 1 million pages | Depends on RAM size |
| Managed by | OS + MMU | OS |

On a 32-bit machine with 4KB pages: the 32-bit address splits into 20 bits for the **page number** and 12 bits for the **offset** within the page (\(2^{12} = 4096 = 4\text{KB}\)).

## ❓ How Does a Virtual Address Break Down Into Page Number and Offset?

A virtual address is really a pair **(p, o)** where:
- **p** = page number (high-order bits) — this gets **translated** to a frame number
- **o** = offset within the page (low-order bits) — this stays the **same** after translation

Example: 16-bit virtual address, 1KB pages → 10 bits for offset (\(2^{10} = 1024\)), 6 bits for page number.

```
|  6 bits (page #)  |  10 bits (offset)  |
```

> 🎯 **Exam Trap**: The offset is **never translated**. It's copied directly from the virtual address to the physical address. Only the page number changes to a frame number.

## ❓ How Do Virtual Pages Map to Physical Frames?

Within a page/frame, addresses map to a **contiguous** block. But the frames themselves can be **anywhere** in physical memory — out of order, interleaved with other processes' pages. This is the beauty of paging: no external fragmentation!

The mapping from the slide example:

| Virtual Page (0K-4K) → Frame 2 (8K-12K) |
| Virtual Page (4K-8K) → Frame 1 (4K-8K) |
| Virtual Page (8K-12K) → Frame 6 (24K-28K) |

Pages marked with **X** in the slide are not currently in physical memory — they're either on disk or unallocated.

## ❓ How Does Paging + Offset Translation Work End-to-End?

1. CPU generates virtual address = (Virtual Page Number, Offset)
2. Virtual Page Number is used to **index into the page table**
3. Page table returns the **frame number**
4. Physical address = (Frame Number, same Offset)
5. Access RAM at that physical address

---

# 📘 PART 3: Page Table

---

## ❓ What Is the Page Table and Who Manages It?

The page table is a per-process data structure stored in **physical memory** (in the OS/kernel space). Each process has its own page table. The **Process Control Block (PCB)** contains a pointer to the process's page table.

The MMU uses the page table to translate virtual page numbers → physical frame numbers.

## ❓ How Does the MMU Use the Page Table for Translation?

From the slide's example with 16 virtual pages of 4KB each:

Incoming virtual address **8196** in binary: `0010 000000000100`
- Top 4 bits = `0010` = page 2
- Bottom 12 bits = `000000000100` = offset 4

Look up page 2 in the page table → frame **110** (binary) = frame 6
Physical address = `110 000000000100` = **24580**

The **present/absent bit** (validity bit) tells us whether the page is in RAM. If it's 0, accessing that page causes a **page fault**.

## ❓ What Information Does Each Page Table Entry Store?

| Field | Purpose | Key Detail |
|-------|---------|------------|
| **Validity bit** | Is the page allocated/in-memory? | 1 = in memory, 0 = not |
| **Frame number** | Which physical frame | Bits depend on physical memory size |
| **Block number** | Where on disk (if swapped) | Points to swap file location |
| **Protection bits** | Access permissions | Read / Write / Execute |
| **Reference bit (R)** | Was page recently accessed? | Set to 1 on access; cleared periodically by OS |
| **Modified bit (M / Dirty)** | Has page been written to? | Set to 1 on write; determines if page must be written back to disk on eviction |

> 🎯 **Exam Trap**: The modified (dirty) bit is critical for performance. If a page hasn't been modified (dirty bit = 0), the OS can simply **discard** it on eviction rather than writing it back to disk — saving an expensive disk write!

> 🎯 **Exam Trap**: In practice, the validity bit is best used to indicate whether a page is **allocated** (not just whether it's in memory), because you can infer whether it's in memory from the frame field.

## ❓ Where Are Page Tables Stored in the OS?

Page tables live in the **kernel's portion of physical memory**. The OS maintains a table of processes (PCBs), and each PCB points to that process's page table. When the OS context-switches to a new process, the MMU is told to use the new process's page table.

---

# 📘 PART 4: Swap Files

---

## ❓ What Is the Swap File and How Does It Work?

The swap file is space on the **hard disk** that acts as an extension of RAM. When physical memory is full and a new page needs to be loaded, the OS evicts a page from RAM and writes it to the swap file.

Key characteristics:
- Starts off **empty** — created on demand as pages are spilled
- Each swapped page is dynamically assigned a **block number** in the swap file
- When pages are freed, **holes** appear in the swap file
- A **bitmap** tracks which blocks are free for recycling

## ❓ How Do the Page Tables and Swap File Work Together?

From the slide's example with processes A0 and A1:

**A0's Page Table:**

| Page # | In Memory? | Frame # | Disk Block # |
|--------|-----------|---------|-------------|
| 0 | Yes ✅ | 0 | — |
| 1 | No ❌ | — | B1 |
| 2 | Yes ✅ | 4 | — |
| 3 | No ❌ | — | B0 |

**A1's Page Table:**

| Page # | In Memory? | Frame # | Disk Block # |
|--------|-----------|---------|-------------|
| 0 | Yes ✅ | 5 | — |
| 1 | No ❌ | — | B3 |
| 2 | Yes ✅ | 1 | — |
| 3 | Yes ✅ | 2 | — |

The swap file bitmap is **1101** meaning blocks B0, B1, B3 are used and B2 is free.

> 🎯 **Exam Trap**: A page either has a frame number (in RAM) OR a disk block number (on disk), **not both simultaneously**. When a page is swapped in, the frame number is populated; when swapped out, the block number is used.

---

# 📘 PART 5: Advanced Page Tables — Part 1 (Multi-Level Paging)

---

## ❓ Why Can't We Just Use a Single Flat Page Table?

A single page table with \(2^{20}\) entries (32-bit machine, 4KB pages) is already huge. On a **64-bit** machine, you'd need \(2^{52}\) entries — impossibly large! And you need **one per process**.

**Solution**: Make page tables **hierarchical** — only load the parts you actually need.

## ❓ How Does Multi-Level Paging Work?

Break the virtual page number into chunks (e.g., 10-bit pieces):

**Two-Level Example (32-bit, 4KB pages):**

```
| 10 bits (L1 index) | 10 bits (L2 index) | 12 bits (offset) |
```

1. First 10 bits index into a **top-level page table** T1 (1024 entries)
2. Each entry in T1 points to a **second-level page table** (also 1024 entries)
3. Next 10 bits index into the selected second-level table
4. That entry gives you the frame number
5. Combine with offset → physical address

**Why this saves memory**: There are 1024 *potential* second-level tables, but most are unused! If a process uses only 16 MB of virtual memory, that's only 4 second-level tables needed (since each covers 4 MB = 1024 pages × 4KB).

## ❓ How Many Levels Do Real Systems Use?

| System | Levels |
|--------|--------|
| Classic 32-bit | 2 levels |
| Three-level paging | 3 levels (Directory → Middle → Page) |
| **Linux** | **4 levels** (Global Dir → Upper Dir → Middle Dir → Page Table) |

Linux uses four levels: **Page Global Directory → Page Upper Directory → Page Middle Directory → Page Table → Frame**.

> 🎯 **Exam Trap**: Multi-level paging **saves memory** for page tables but makes each translation **slower** (more memory accesses needed to walk through the levels). This is exactly why the TLB is so critical!

---

# 📘 PART 6: Advanced Page Tables — Part 2 (TLB & Inverted Page Tables)

---

## ❓ What Is the TLB and Why Is It Essential?

Page tables are stored in **main memory**, which is ~10x slower than a CPU clock cycle (~10ns vs ~1ns). With multi-level paging, translating one address might require 2-4 memory accesses just to walk the page table levels. This is unacceptable.

The **Translation Lookaside Buffer (TLB)** is a small, fast hardware cache inside the MMU that stores recent (page number → frame number) mappings.

| Property | TLB |
|----------|-----|
| Location | Inside MMU hardware |
| Size | Small (e.g., 64 entries) |
| Type | **Associative memory** (content-addressable) |
| Lookup | Parallel comparison of all entries simultaneously |
| Speed | Very fast (≈ CPU speed) |
| Contains | Page #, Frame #, Reference bit, Modified bit, Protection bits |

**How it works**: When the MMU gets a virtual address, it first checks the TLB. If found (**TLB hit**), it immediately gets the frame number. If not found (**TLB miss**), it walks the page table in main memory, then updates the TLB.

The TLB must stay in sync with the page table. Modified and reference bits can be updated in the TLB first for performance, then **propagated** back to the page table in memory.

## ❓ What Are Inverted Page Tables and When Are They Used?

On 64-bit machines, virtual memory is *vastly* larger than physical memory. For example: 4KB pages, 256 MB RAM → only 64K frames, but \(2^{52}\) virtual pages! Storing a regular page table with \(2^{52}\) entries is impossible.

**Inverted page tables** flip the mapping: instead of indexing by virtual page, they index by **physical frame**:

| Entry Format | (Frame #, Process ID, Page #) |
|--------------|-------------------------------|
| Size | Bounded by **physical memory** (e.g., 64K entries) |
| Lookup | Use a **hash table** to find the frame for a given page |

> 🎯 **Exam Trap**: Inverted page tables are efficient for **space** but make lookups harder — you can't just index by page number. A hash function is used, with collision handling.

## ❓ What Are the Complete Steps in Paging (Putting It All Together)?

1. **Input to MMU**: virtual address = (page p, offset o)
2. **Check TLB**: Is there a (p, f) entry? → *fastest path*
3. **TLB Hit**: Physical address = (f, o) ✅
4. **TLB Miss**: Look up page table in main memory (multiple accesses for multi-level) → *medium cost*
5. **Page present in memory**: Compute physical address (f, o), update TLB
6. **Page NOT present** (validity bit = 0): **Page fault!** Trap to OS kernel → *most expensive path*
7. OS loads page from disk, possibly evicting another page
8. **Update** TLB and page table entries (reference bit, modified bit, etc.)

**Cost hierarchy**: TLB lookup ≪ Page table lookup ≪ Disk access 🐌

---

# 📘 PART 7: Page Replacement — Part 1 (Fundamentals)

---

## ❓ When Does a Page Fault Occur and What Happens?

A **page fault** occurs when a process tries to access a page that is **not currently in physical memory**. This triggers a **trap to the kernel**. Two scenarios cause page faults:
1. A process is **allocating new memory**
2. A process accesses memory that was **previously swapped out** to disk

## ❓ How Does the OS Handle a Page Fault?

**If there are free frames**: Simply load the page from disk into a free frame. Easy! ✅

**If there are NO free frames** (memory is full): The OS must:
1. **Select a victim page** using the page replacement algorithm
2. Check the **dirty bit**:
   - Dirty bit = 1 → Must **write** victim page back to swap file first 🐌
   - Dirty bit = 0 → Just **evict** it (no write needed, faster!) ⚡
3. Load the new page into the freed frame
4. Update page tables for both the evicted and loaded pages
5. The process is **blocked** during disk I/O

## ❓ What Makes a Good Page Replacement Policy?

The goal is to minimize page faults. The **Optimal (OPT)** algorithm replaces the page that will be accessed **farthest in the future** — but this requires knowing the future, so it's impossible to implement. It serves as a **theoretical benchmark**.

$$
\text{Competitive Ratio} = \frac{\text{page faults by optimal policy}}{\text{actual page faults}}
$$

Real algorithms try to approximate OPT by using the **past to predict the future**.

## ❓ What Is a Reference String?

A reference string is the sequence of pages accessed by a process:

$$
w = r_1\, r_2\, \ldots\, r_k\, \ldots\, r_T
$$

where \(r_k \in N\) is the page referenced on the \(k\)-th memory access.

Example: \(w = 0, 0, 3, 4, 5, 5, 5, 2, 2, 2, 1, 2, 2, 2, 1, 1, 0, 0\)

This is used to evaluate page replacement algorithms.

## ❓ How Does FIFO Page Replacement Work?

**FIFO** = Replace the **longest-resident** page (the one that has been in memory the longest).

Example: 5 pages, 3 frames, reference string: `w = 1 2 3 4 1 2 5 1 2 3 4 5`

| | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|------|---|---|---|---|---|---|---|---|---|---|---|---|
| PF1 | 1 | 1 | 1 | **4** | 4 | 4 | **5** | 5 | 5 | 5 | 5 | 5 |
| PF2 | | 2 | 2 | 2 | **1** | 1 | 1 | 1 | 1 | **3** | 3 | 3 |
| PF3 | | | 3 | 3 | 3 | **2** | 2 | 2 | 2 | 2 | **4** | 4 |
| Fault? | F | F | F | F | F | F | F | ✅ | ✅ | F | F | ✅ |

(F = fault, ✅ = hit)

9 page faults total. FIFO is simple but ignores **how recently** a page was used.

---

# 📘 PART 8: Page Replacement — Part 2 (Second Chance & Clock)

---

## ❓ How Do We Improve on Basic FIFO?

FIFO's problem: it might evict a frequently-used page just because it arrived early. We can use the **reference bit (R)** and **modified bit (M)** to make smarter decisions.

**Priority for replacement** (from most preferred victim to least):
1. R=0, M=0 — Not recently used, not modified → **best victim** 🎯
2. R=0, M=1 — Not recently used, but modified
3. R=1, M=0 — Recently used, not modified
4. R=1, M=1 — Recently used AND modified → **worst victim** ❌

The reference bit is **cleared on every clock interrupt** (~40ms), so "recently used" means "used within the last clock cycle."

## ❓ What Is the Second Chance Algorithm?

Pages are maintained in a FIFO queue. When you need to replace:
1. Look at the **front** of the queue (oldest page)
2. If its R bit is **0** → Replace it ✅
3. If its R bit is **1** → Set R to 0, move it to the **back** of the queue, try again

This effectively finds the oldest page with R=0. If ALL pages have R=1, it cycles through everyone, resets all to 0, and replaces the original front page.

Example from slide:
```
Before: [A(R=1)] → [B(R=1)] → [C(R=0)] → [D(R=1)] → [E(R=0)]
- A has R=1 → move to back, set R=0
- B has R=1 → move to back, set R=0  
- C has R=0 → REPLACE C! ✅
After:  [D(R=1)] → [E(R=0)] → [A(R=0)] → [B(R=0)] → [Free]
```

**Problem**: Moving elements in a linked list is **slow**!

## ❓ What Is the Clock Algorithm and How Does It Improve Second Chance?

The Clock algorithm is an optimization of Second Chance. Instead of a linear queue, use a **circular list** with a "current" pointer (like a clock hand 🕐):

1. If the page at the current pointer has R=0 → **Replace it** ✅
2. If R=1 → Set R to 0, advance the pointer
3. Repeat

This avoids expensive list rearrangements. Same result as Second Chance but **much faster**.

> 🎯 **Exam Trap**: Second Chance and Clock produce the **same replacement decisions** — Clock is just an implementation optimization of Second Chance.

---

# 📘 PART 9: Page Replacement — Part 3 (LRU & Approximations)

---

## ❓ What Is LRU and Why Is It Good?

**Least Recently Used (LRU)**: Replace the page that has been **unused for the longest time**. The assumption is that pages used recently will be used again soon (temporal locality).

LRU is excellent in practice but has **significant overhead**:
- Needs a **timestamp** updated on **every** memory access
- Needs a **sorted list** of pages by timestamp

## ❓ How Can LRU Be Implemented?

Two approaches:

**Counter-based**: Maintain a global counter incremented on each memory access. Copy counter value into the page table entry on each access. On page fault, evict the page with the **lowest counter**.

**List-based**: Maintain a doubly-linked list. On every memory access, move the accessed page to the **tail**. On page fault, evict from the **head**.

Both require bookkeeping on **every single memory access** — too expensive in practice!

## ❓ How Does the Aging Algorithm Approximate LRU?

Since true LRU is too expensive, we approximate it using the **Aging** algorithm:

Each page has an **8-bit counter**. On every clock interrupt (~40ms), for each page in memory:
1. **Right-shift** the counter by 1 bit
2. Copy the **R bit** into the **high-order (leftmost) bit** of the counter
3. **Clear R bit**

On page fault, evict the page with the **lowest counter value**.

**Example — One page's counter over time:**

| Clock Tick | R bit | Counter Before | Counter After |
|-----------|-------|---------------|--------------|
| 1 | 1 | 00000000 | **1**0000000 |
| 2 | 1 | 10000000 | **1**1000000 |
| 3 | 0 | 11000000 | **0**1100000 |
| 4 | 1 | 01100000 | **1**0110000 |
| 5 | 0 | 10110000 | **0**1011000 |

**Intuition**: The high-order bit represents the most recent clock cycle. A page accessed recently has a **larger counter value**. The counter decays over time (right-shifts), giving preference to recently accessed pages.

**Limitations**:
- Only 1 bit of information per clock cycle (can't distinguish between 1 access and 1000 accesses within one cycle)
- History beyond 8 clock cycles is **lost**
- Ties are possible and hard to break

> 🎯 **Exam Trap**: Aging is NOT exactly LRU — it's an *approximation*. Within a single clock tick, it can't distinguish the order of accesses. LRU would know the exact order.

## ❓ What Is the Stack Property and Why Does It Matter?

An algorithm A is a **stack algorithm** if for all reference strings r and all frame counts m:

$$
P(r, m, A) \subseteq P(r, m+1, A)
$$

This means: the set of pages kept in memory with m frames is always a **subset** of the pages kept with m+1 frames.

**Consequence**: For stack algorithms, adding more frames **can never increase** page faults. This is the **stack property**: \(F(r, m+1, A) \leq F(r, m, A)\).

**LRU is a stack algorithm** ✅ — the m most recently used pages with m frames are always a subset of the m+1 most recently used pages with m+1 frames.

## ❓ What Is Belady's Anomaly?

**Belady's Anomaly**: For some algorithms (notably FIFO), adding more frames can actually **increase** page faults! 😱

$$
F(r, m, A) < F(r, m+1, A) \text{ is possible!}
$$

**FIFO is NOT a stack algorithm**, so it can exhibit Belady's Anomaly.

**Implication**: With FIFO, buying more RAM doesn't *guarantee* better performance for all workloads.

> 🎯 **Exam Trap**: LRU and OPT **never** exhibit Belady's Anomaly (they are stack algorithms). FIFO **can** exhibit it. This is a very common exam question!

---

# 📘 PART 10: Page Replacement — Part 4 (Thrashing & Linux)

---

## ❓ What Is Thrashing and When Does It Happen?

**Thrashing** occurs when the system spends more time **swapping pages** than actually **executing** processes.

As you increase the **degree of multiprogramming** (number of processes):
- Initially: CPU utilization **increases** ↗️ (more processes = less idle time)
- Past a point: CPU utilization **drops** ↘️ (each process has too few frames, constant page faults, everyone is waiting for disk I/O)

```
CPU Utilization
    ↑
    |     /‾‾\
    |    /    \
    |   /      \
    |  /        \
    | /          \
    +—————————————→ Degree of Multiprogramming
```

> 🎯 **Exam Trap**: Low CPU utilization can be caused by either **too few** processes (CPU is idle) or **too many** processes (thrashing). The solution for thrashing is to **reduce** the number of processes, not add more!

## ❓ How Does Linux Implement Paging?

Linux uses a **demand-paged** system (no pre-paging — pages are loaded only when actually accessed). It uses **four-level page tables** and a **page daemon** (process 2) for managing paging.

Linux classifies pages into 4 types for replacement:

| Type | Description | Replacement Priority |
|------|------------|---------------------|
| **Unreclaimable** | Reserved, locked, kernel stack | ❌ Never evicted |
| **Swappable** | User-level pages (heap, stack) | Written to swap area |
| **Syncable** | Memory-mapped files | Written to disk if dirty |
| **Discardable** | Unused pages | ✅ Evicted first (no write needed) |

Linux tries to evict **discardable** pages first, then **swappable** pages that haven't been referenced recently.

## ❓ How Does Linux's Page Replacement Policy Work?

Linux maintains **two LRU lists**: **Active** and **Inactive**.

The system uses two flags per page: **PG_active** and **PG_reference**.

| State | PG_active | PG_reference | List |
|-------|-----------|-------------|------|
| Fresh/unused | 0 | 0 | Inactive |
| Referenced once | 0 | 1 | Inactive |
| Active, unreferenced recently | 1 | 0 | Active |
| Active, recently referenced | 1 | 1 | Active |

**Transitions**:
- Page is accessed → Set PG_reference = 1
- Accessed **again** → Move to Active list (requires **two** accesses to become active!)
- Timeout with no access → PG_reference cleared
- Two timeouts with no access → Move to Inactive list
- Pages are **reclaimed from the Inactive list first**

> 🎯 **Exam Trap**: Linux requires **two** accesses to promote a page to the active list. A single access only sets the reference flag. This prevents one-time accesses from polluting the active list.

---

# 🔥 Summary: Key Relationships Between Concepts

```
Virtual Address
    │
    ▼
┌─────────┐    Hit     ┌─────────────────┐
│   TLB   │ ────────── │ Physical Address │
└────┬────┘            └─────────────────┘
     │ Miss
     ▼
┌─────────────┐  Found  ┌─────────────────┐
│ Page Table   │ ─────── │ Physical Address │
│ (Multi-level)│         └─────────────────┘
└──────┬──────┘
       │ Not Found (Page Fault!)
       ▼
┌──────────────────┐
│ Page Replacement  │ ← FIFO, LRU, Clock, etc.
│ Select Victim     │
└──────┬───────────┘
       │
       ▼
┌─────────────┐         ┌───────────┐
│ Swap victim  │ ──────► │ Swap File │
│ to disk      │         │ (Disk)    │
└──────┬──────┘         └───────────┘
       │
       ▼
Load requested page from disk into freed frame
```

---

# 🎯 Top Tricky Exam Points — Quick Reference

| # | Tricky Point |
|---|-------------|
| 1 | The **offset is never translated** — only the page number changes |
| 2 | **Dirty bit = 0** means eviction is cheap (no disk write needed) |
| 3 | **TLB miss ≠ page fault**. TLB miss just means looking up the page table in RAM. Page fault means the page isn't in RAM at all |
| 4 | Multi-level page tables save **space** but cost more **time** per lookup |
| 5 | **Inverted page tables** are bounded by physical memory size, not virtual |
| 6 | **FIFO** can have Belady's Anomaly; **LRU** cannot |
| 7 | **Aging** approximates LRU but loses info beyond 8 clock cycles and within a single tick |
| 8 | Thrashing: more processes can **decrease** CPU utilization |
| 9 | Linux needs **two accesses** to promote a page to the active list |
| 10 | Each process has its **own** page table, but they share the same physical memory and TLB |
~~~