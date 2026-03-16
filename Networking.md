~~~
*Thinking...*

> The user wants me to explain all the slides from their MCIT 595 course on I/O Devices, Device Drivers, DMA, and Network Programming in a specific order. They want:
> 
> 1. Intuitive explanations with all details
> 2. Tables and emojis where helpful
> 3. Tricky exam points
> 4. Headings as questions (for active recall)
> 5. Historical/hierarchical manner
> 6. Show how concepts relate to each other (big picture)
> 7. Every single detail from the slides included
> 
> Let me organize this following the order they specified:
> 
> 1. I/O Devices Part 1
> 2. I/O Devices Part 2
> 
> 
> 3. Direct Memory Access
> 4. Device Drivers Part 1
> 5. Device Drivers Part 2
> 6. Network Programming Part 1
> 7. Network Programming Part 2
> 8. Network Programming Part 3
> 9. Network Programming Part 4
> 10. Project 3a Introduction
> 
> Now I'll work through each section systematically, building comprehensive explanations that connect all these concepts together while capturing every detail from the slides.

# 🖥️ Module 11: External I/O Devices, Device Drivers & Network Programming — Complete Study Guide

---

## 🗺️ The Big Picture: How Does Everything Connect?

Before diving in, here's the mental model. Think of your computer as a **city**:

> Your **CPU** is the mayor. The **OS** is city hall. **I/O devices** (keyboard, disk, network card) are businesses on the outskirts. **Device controllers** are the front desks of those businesses. **Device drivers** are the translators that let city hall communicate with each business. **DMA** is a delivery truck that moves goods without bothering the mayor. **Sockets** are phone lines that let your city talk to other cities (networked machines).

The flow is: **I/O Devices → Device Controllers → Device Drivers → OS Kernel → User Applications**. Network programming adds: **Socket API → OS Network Stack → Network Device Driver → Network Interface Card → The Internet**.

---

# 📦 PART 1: I/O DEVICES

---

## What Are I/O Devices and Why Does the OS Care So Much About Them? 🤔

I/O devices are **everything external** that the CPU needs to talk to. They fall into two broad categories:

**Storage devices** include floppies, magnetic disks, magnetic tape, CD-ROMs, DVDs, and so on. These hold persistent data. **User interaction devices** include keyboards, mice, monitors, sound cards, printers, and modems — these are how humans communicate with the machine.

Here's a crucial fact that's easy to overlook: **a significant fraction of OS code deals with I/O**. This is because every device is different, speaks a different "language," and needs its own device driver. The OS must abstract all this complexity away so that user programs can simply call `read()` or `write()` without knowing whether they're talking to a disk, a printer, or a network card.

### Where Does I/O Fit in the OS Architecture?

The OS has three major pillars:

| Pillar | Subcomponents | What It Does |
|--------|--------------|--------------|
| **Process Management** | Process/Thread Mgmt, Scheduler, Signal Handling, Job Control, Synchronization | Manages running programs |
| **Memory Management** | Memory Allocation, Virtual Memory Management | Manages RAM and virtual addresses |
| **I/O Component** | Virtual File System, Character Device Drivers, Block Device Drivers, Network Device Drivers, File Systems | Manages all external devices |

All three sit above a **Hardware Abstraction** layer and below the **System Call API** that user programs invoke. The I/O component itself is quite large — it encompasses the Virtual File System (VFS), individual device drivers for character, block, and network devices, and the file systems themselves.

### How Does Linux Organize I/O Internally?

Linux uses a layered architecture under the **Virtual File System (VFS)**. VFS is the unified interface that makes "everything is a file" possible. Under VFS, Linux recognizes four types of files:

**Regular files** go through a file system (e.g., ext4) → I/O scheduler → block device driver → disk. **Block special files** also go through an I/O scheduler → block device driver → disk, but bypass the regular file system layer. **Character special files** go through an optional line discipline → character device driver → device (like a keyboard or printer). **Network sockets** go through protocol drivers (TCP/IP stack) → network device driver → network interface card.

A **cache** sits between the VFS and the file systems to speed up repeated accesses. Multiple file systems (File System 1, File System 2, etc.) can coexist under VFS.

> ⚠️ **Exam Trap**: The VFS doesn't just handle disk files — it also handles network sockets and character devices. That's why you can `read()` from a socket the same way you `read()` from a file.

---

## What Are Device Controllers and Why Are They Separate From Devices? 🔌

Every device has **two parts**: a **physical/mechanical** component (the spinning disk platters, the print head, the keyboard keys) and an **electronic/interface** component that usually includes a **controller**.

The controller's basic job is to **convert a serial bitstream** (coming to/from the device) **into blocks** (that the CPU can work with). It also handles **error correction** using error correction codes (like checksums).

The controller exposes two key things to the software side:

**Device registers** — these let the device driver read and write the status of the device (e.g., "is the printer ready?", "start a read operation"). **Data buffers** — these are where data is temporarily stored. When you write to a disk, the data goes into the controller's data buffer first, then gets pushed to the physical device. When you read, data comes from the device into the buffer, then can be read by the driver.

### What Does the I/O Architecture Look Like End-to-End?

From top to bottom: an **App** in **User Space** calls the **File System API**. This crosses into **Kernel Space**, where the **Device Driver** translates the request. The driver communicates with the **Device Controller** (which is hardware). The controller talks to the **External Device** itself. The device controller and driver communicate over the system **bus**.

> 💡 **Key Insight**: The user app never talks directly to hardware. It always goes through the File System API → Device Driver → Device Controller → Device. This layering provides abstraction, protection, and portability.

---

## How Do Processes Actually Access Devices? (Port-Mapped vs. Memory-Mapped I/O) 🧠

There are **two fundamental approaches**:

### What Is Port-Mapped I/O?

Port-mapped I/O uses **special assembly language instructions** like `IN register, port` that read a value from a specific I/O port into a CPU register. These are dedicated instructions that only work for I/O — they're separate from normal memory access instructions. This means the device driver must use these special instructions to communicate with devices.

### What Is Memory-Mapped I/O and Why Is It Preferred?

In memory-mapped I/O, the **I/O address space is viewed as part of virtual memory**. When you execute a machine instruction like `MOV R, L`, the address `L` can refer to: a location in main memory, OR a control register of a specific I/O device, OR an address in the data buffer of a specific I/O device.

This means you can directly access control registers or data buffers simply by reading from or writing to memory addresses. The hardware (MMU + bus) routes the access to the appropriate device instead of to RAM.

| Feature | Port-Mapped I/O | Memory-Mapped I/O |
|---------|-----------------|-------------------|
| Instructions | Special I/O instructions (IN/OUT) | Normal memory instructions (MOV, LOAD, STORE) |
| Programming language | Needs assembly | Can use C or other high-level languages ✅ |
| Protection | Harder to manage | Managed by page-level permissions ✅ |
| Caching | Not an issue | Must be disabled for I/O pages ❌ |
| MMU complexity | Simpler | Must distinguish I/O from real memory ❌ |

**Advantages of memory-mapped I/O**: device drivers can be written in high-level languages like C (no need for assembly), and protection is managed by the existing virtual memory page permissions — you just mark certain pages as accessible only in kernel mode.

**Disadvantages**: caching must be **disabled** for I/O pages (you need write-through to devices — you can't let the cache absorb a write that was meant for a device!), and the **MMU needs to distinguish** I/O requests from legitimate memory accesses.

> ⚠️ **Exam Trap**: A common question is "why must caching be disabled for memory-mapped I/O?" The answer is that if the CPU caches a write to a device register, the device never sees it. The write must go directly to the device ("write-through"), so caching for those specific pages must be turned off.

---

# 🚀 PART 2: DIRECT MEMORY ACCESS (DMA)

---

## Why Is DMA Necessary? What Problem Does It Solve? 🚛

Without DMA, the **CPU is kept busy** the entire time data is being transferred between memory and an external device. Consider reading a disk block without DMA:

1. The disk controller reads each disk block from the drive **serially, byte by byte**, until the entire block is in the controller's internal buffer.
2. The disk controller computes a **checksum** to verify no read errors occurred.
3. The controller causes an **interrupt**.
4. The OS's interrupt handler reads the disk block from the controller's buffer **a byte or a word at a time** (in a loop), storing it in main memory.

During step 4, the **CPU is completely occupied** copying bytes from the controller buffer to main memory. It can't run any other process. For large data transfers, this is extremely wasteful.

## What Is DMA and How Does It Work? ⚙️

DMA stands for **Direct Memory Access**. It uses a **separate hardware co-processor** (the DMA controller) that is **dedicated to I/O**. This co-processor handles the data copying between memory and the device, **freeing the CPU** to do other work.

The DMA controller has its own registers: **Address** (where in main memory to put/get data), **Count** (how many bytes to transfer), and **Control** (what operation to perform).

### The Four Steps of a DMA Transfer:

1. **CPU programs the DMA controller** — The CPU tells the DMA controller: "here's the memory address, here's how many bytes, here's the direction (read/write)."
2. **DMA requests transfer to memory** — The DMA controller tells the disk controller to start sending data over the bus.
3. **Data transferred** — The disk controller sends data directly to main memory via the bus, managed by the DMA controller. The CPU is **free to execute other instructions** during this time.
4. **ACK** — The disk controller acknowledges each transferred word/block to the DMA controller. When the entire transfer is complete, the DMA controller sends an **interrupt to the CPU** to say "I'm done."

> 💡 **Key Insight**: Without DMA, the CPU gets interrupted **per byte or per word**. With DMA, the CPU gets interrupted **only once per entire transfer**. This is a massive efficiency improvement.

The DMA controller can be integrated with the device controller, but **usually there is one DMA controller** on the parentboard (motherboard) shared by all devices.

> ⚠️ **Exam Trap**: "What's the role of the checksum in disk I/O?" — The disk controller computes a checksum to verify that no read errors occurred during the serial read from the disk platters. This is error detection at the hardware level.

---

# 🔧 PART 3: DEVICE DRIVERS

---

## What Are Device Drivers and Where Do They Sit in the System? 🧩

Device drivers are **the interface between the OS and a device**. Whenever a new device is plugged into a computer, the OS installs new device drivers. Each driver includes:

**Device-specific interrupt handlers** — code that runs when the device generates an interrupt. **Device-specific I/O routines** — code for reading from and writing to the device. **Device-specific control routines (ioctl)** — code for configuring the device.

Device drivers may be a **hard-coded part of the OS kernel**, **dynamically loaded** (like Linux kernel modules), or sometimes **part of a user process** — it depends on the OS and the kind of device.

### Where Do Drivers Sit Logically?

In the logical positioning: **User space** contains user programs/processes. **Kernel space** contains the rest of the operating system and the device drivers (e.g., printer driver, camcorder driver, CD-ROM driver). Below kernel space, in **hardware**, are the device controllers (printer controller, camcorder controller, CD-ROM controller). Below the controllers are the physical **devices** themselves.

> ⚠️ **Important**: In reality, **all communication between drivers and device controllers goes over the bus**, even though the logical diagram shows them stacked vertically.

### What Are the Layers of the I/O Software System?

From top (closest to user) to bottom (closest to hardware):

| Layer | Role |
|-------|------|
| **User-level I/O Software** | Libraries like `printf()`, `scanf()` |
| **Device-Independent OS Software** | Uniform interface, naming, buffering, error reporting |
| **Device Drivers** | Device-specific code |
| **Interrupt Handlers** | Respond to hardware interrupts |
| **Hardware** | Physical devices and controllers |

### How Do Device Drivers and Interrupt Handlers Work Together?

This is a two-part dance:

**Device drivers** start an I/O operation and then **block** (sleep) until the I/O completes. They are typically structured as **kernel processes** with their own states, stacks, and program counters.

**Interrupt handlers** unblock the driver, typically using **semaphores or condition variables**. The interrupt handler's job involves: (1) setting up a context for the interrupt service procedure, (2) running the interrupt service procedure which **extracts information from the device controller register**, (3) **unblocking the device driver** to run, and (4) upon completion, performing a **context switch** to a new process (which may be a high-priority process that was previously blocked on I/O).

> 💡 **Think of it like a restaurant**: The driver is the waiter who places an order (starts I/O) and then goes to sleep. The interrupt handler is the kitchen bell — when the food is ready (I/O complete), it rings, waking up the waiter to deliver the food.

---

## What Kinds of Devices Exist and How Are They Categorized? 📋

| Category | Examples | Key Property |
|----------|----------|-------------|
| **OS-related devices** | Clock interrupt | Used by the OS internally |
| **User-related devices** | Keyboard, mouse | Dedicated to one user at a time |
| **Shared devices** | Disks, network interfaces | Used by many processes simultaneously |
| **Block devices** | Disks, file systems | Data transferred in fixed-size blocks |
| **Character devices** | Keyboards, printers | Data transferred character by character |

Shared devices require **demultiplexing** — relaying data between the device and the appropriate process. For example, when data arrives on a network interface, the OS must figure out which process the data belongs to.

## How Are Devices Named in the OS? 📛

Even with memory-mapped I/O, it's difficult for processes to track the specific memory addresses used for each device. Instead, operating systems use a **device namespace**. Processes manipulate devices by **opening, reading/writing to file abstractions**. For example, the first printer might be named `/dev/printer1`. You interact with it using `open()`, `read()`, `write()` — the same file operations you'd use for regular files.

## How Do User Processes Control Devices? 🎛️

User-level processes typically **do not** interfere with device driver or interrupt handler operations. However, sometimes it's useful to expose configuration APIs — for example, setting the bit rate on a serial interface.

This is done through **standardized system calls**. Unix-based systems use the **`ioctl` system call** for this. The device driver provides the interface between the `ioctl` call and the actual physical device.

## How Are Devices Shared Among Multiple Processes? 🤝

Some devices might be used by more than one process at a time (e.g., multiple processes writing to the same disk). The solution: have all access go through **a subsystem that translates requests, schedules I/O, and enforces order**. This subsystem might be in the OS kernel or in a user process. The **file system**, for instance, manages access to disks — ensuring that two processes don't corrupt each other's data.

> ⚠️ **Exam Trap**: What's the difference between the I/O scheduler and the file system? The file system manages logical file structures and permissions. The I/O scheduler determines the **order** in which pending I/O requests are sent to the device, optimizing for throughput and fairness.

---

## What's the Difference Between a Naïve Busy-Wait Driver and an Interrupt-Driven Driver? 🔄

### Naïve Busy Wait (Bad ❌)

Suppose we want to send an N-byte buffer to a printer. The device has two memory-mapped registers: **Status** (read to check if device is ready) and **Data** (write to send a byte).

```c
for (i = 0; i < N; i++) {
    /* wait for device to be free */
    while (*Status != READY)
        ;          // SPINNING! Wasting CPU cycles!
    *Data = buffer[i];
}
```

The CPU **spins in a tight loop** waiting for the device. It can't do anything else. For a slow device like a printer, this wastes enormous amounts of CPU time.

### Interrupt-Driven Driver (Better ✅)

The driver sends **one byte** and then **blocks** (yields the CPU):

```c
while (*Status != ready)
    ;
*Data = buffer[0];   /* send 1 byte */
InvokeScheduler();   /* block, let other processes run */
```

When the device finishes with that byte, it generates an interrupt. The interrupt handler runs:

```c
if (N == 0) Wakeup();   /* all done, unblock the driver */
else {
    *Data = buffer[i];   /* send next byte */
    N--; i++;
}
ResetInterrupt();        /* acknowledge the interrupt */
```

The CPU is **free to run other processes** between bytes. The interrupt handler sends the next byte each time the device is ready.

> 💡 **But wait** — even with interrupts, the CPU still handles each byte individually. That's where **DMA** comes in (covered above) to handle the entire transfer without CPU involvement.

---

# 🌐 PART 4: NETWORK PROGRAMMING

---

## How Does Networking Fit Into the OS I/O Architecture? 🔗

Networking is just another form of I/O! In the Linux I/O diagram, **network sockets** sit alongside regular files, block special files, and character special files under the VFS. Network sockets go through **protocol drivers** (the TCP/IP stack) → **network device driver** → **network interface card** (NIC).

The NIC is the hardware component that physically connects a machine to the network. The network device driver is the software interrupt handler for the NIC.

## What Is the Socket API and Why Does It Exist? 🔌

Applications use the **Socket Application Programming Interface (API)** to use the network. The Socket API sits **between the application layer and the transport layer** in the network stack.

The network stack from top to bottom: **Application** → **Transport** (TCP/UDP) → **Network** (IP) → **Data-link** → **Physical**. The OS manages the transport, network, and data-link layers (the "OS network stack"). The physical and data-link layers involve hardware (the network controller/NIC).

## What Exactly Is a Socket? 🧦

A socket is a **well-known OS abstraction denoting an endpoint of a connection**. A socket is associated with each end-point (end-host) of a connection. It is uniquely identified by an **IP address** and a **port number**.

**Berkeley sockets** is the most popular network API. It runs on Linux, FreeBSD, OS X, and Windows. It gained popularity alongside TCP/IP.

Both ends of a connection have their own socket. They communicate through the network stack — the data goes down through application → transport → network → data-link → physical on the sender's side, crosses the network, and goes back up through physical → data-link → network → transport → application on the receiver's side.

---

## How Do Naming and Addressing Work in Networking? 📍

### IP Address
An IP address identifies a single host. It's **32 bits** in IPv4 (128 bits in IPv6). It's written as **dotted octets** — for example, `0x0a000001` is `10.0.0.1` (each octet is 8 bits).

### Host Name
A hostname also identifies a single host but is a **variable-length string** (like `www.upenn.edu`). It maps to one or more IP addresses. The function `gethostbyname()` translates a hostname to an IP address using **DNS (Domain Name System)** — a protocol that maps hostnames to IP addresses.

### Port Number
A port number is a **16-bit unsigned integer** (0–65535). Ports are associated with the IP address and the protocol being used. Each port handles a different network service so a machine can run multiple services simultaneously.

| Port Range | Type | Examples |
|-----------|------|----------|
| 0–1023 | **Well-known** (reserved) | 80 = HTTP, 25 = Email (SMTP), 22 = SSH |
| 1024–65535 | **Ephemeral** (temporary) | Used by client applications |

> ⚠️ **Exam Trap**: A socket is uniquely identified by **IP address + port number**. Two different services on the same machine use **different ports**. Two connections to the same service from different clients use different **client-side ephemeral ports**.

---

## What Is Byte Ordering and Why Does It Matter for Networking? 🔀

Different machines store multi-byte numbers differently:

**Little-endian** ("little end comes first") — the **low-order byte** is stored at the **lowest memory address**. Intel PCs use this! For a 4-byte number (byte3, byte2, byte1, byte0), memory contains: byte0, byte1, byte2, byte3.

**Big-endian** ("big end comes first") — the **high-order byte** is stored at the **lowest memory address**. Memory contains: byte3, byte2, byte1, byte0.

**Network byte order is big-endian**. Since machines may disagree on byte order, you must convert before sending data over the network.

### Byte Ordering Conversion Functions:

| Function | Direction | Size |
|----------|-----------|------|
| `htons()` | Host → Network | 16-bit |
| `htonl()` | Host → Network | 32-bit |
| `ntohs()` | Network → Host | 16-bit |
| `ntohl()` | Network → Host | 32-bit |

Use these for **all numbers** (int, short) sent across the network — typically used for port numbers.

> ⚠️ **Exam Trap**: If you forget to use `htons()` when setting the port number in a `sockaddr_in` structure, your server will listen on the **wrong port** because the bytes will be in the wrong order.

---

## What Are the Two Types of Sockets? (Stream vs. Datagram) 📨 vs 📦

| Feature | Stream Socket (TCP) 📨 | Datagram Socket (UDP) 📦 |
|---------|----------------------|------------------------|
| Protocol | TCP | UDP |
| Connection | Connection-oriented (establishment + termination) | Connectionless (just data transfer) |
| Reliability | Reliable, in-order delivery ✅ | "Best-effort," no guarantees ❌ |
| Duplicates | At-most-once, no duplicates ✅ | Possible duplicates ❌ |
| Data format | Byte-stream (no message boundaries) | Individual packets (message boundaries preserved) |
| Max size | No limit (stream) | 64 KB per datagram |
| Examples | SSH, HTTP | IP Telephony, streaming audio |

### A Subtle but Important Difference:

With **stream sockets (TCP)**, if your application sends "Hello there!" and "I love programming" as two separate `send()` calls, TCP may **join them together** into a single byte stream: "Hello there! I love programming". The receiver must figure out where one message ends and the next begins. **There are no message boundaries**.

With **datagram sockets (UDP)**, those two messages will **definitely be sent as separate packets** at the network layer. Message boundaries are preserved.

> ⚠️ **Exam Trap**: "Does TCP preserve message boundaries?" — **No!** TCP is a byte-stream protocol. If you send two messages, the receiver might get them merged into one `recv()` call. You need application-level framing (like newlines, length prefixes, or delimiters) to separate messages.

---

## What Is the Sequence of Socket API Calls for a TCP Connection? 🤝

Here's the complete flow:

### Server Side (Initialize → Listen → Accept → Communicate → Close):

**Step 1: `socket()`** — Create a socket.
```c
int s = socket(PF_INET, SOCK_STREAM, 0);
```
Arguments: domain (`PF_INET` for Internet), type (`SOCK_STREAM` for TCP or `SOCK_DGRAM` for UDP), protocol (0 = default for the given type).

**Step 2: `bind()`** — Bind the socket to a local address and port.
```c
bind(s, (struct sockaddr*)&sin, sizeof(sin));
```
Arguments: socket descriptor, server address structure, address length. This tells the OS "this socket listens on this port."

**Step 3: `listen()`** — Start listening for incoming connections.
```c
listen(s, MAX_PENDING);
```
`MAX_PENDING` is the maximum number of queued connection requests.

**Step 4: `accept()`** — Accept an incoming connection. **This blocks** until a client connects.
```c
int new_s = accept(s, (struct sockaddr *)&sin, &len);
```
This returns a **new socket descriptor** (`new_s`) for the specific connection. The original socket `s` continues to listen for more connections.

**Step 5: `recv()` / `send()`** — Exchange data.

**Step 6: `close()`** — Close the connection.

### Client Side (Initialize → Connect → Communicate → Close):

**Step 1: `socket()`** — Create a socket (same as server).

**Step 2: `connect()`** — Connect to the server.
```c
connect(s, (struct sockaddr *)&sin, sizeof(sin));
```
Arguments: socket descriptor, server address (including IP + port), address size. Uses `gethostbyname()` to translate hostname to IP address. Returns 0 on success, -1 on error.

**Step 3: `send()` / `recv()`** — Exchange data.
```c
send(s, buf, len, 0);   // send data
recv(s, buf, len, 0);   // receive data
```
`send()` returns number of characters written (-1 on error). `recv()` returns number of characters read (0 = end of file, -1 on error).

**Step 4: `close()`** — Close the connection.

### Visual Timeline:

```
Client                          Server
  |                               |
  |     socket()                  | socket()
  |                               | bind()
  |                               | listen()
  |     connect() ──────────────► | accept()     ← ESTABLISH
  |     send()    ──────────────► | recv()       ← DATA TRANSFER
  |     recv()    ◄────────────── | send()       ← DATA TRANSFER
  |     close()   ──────────────► | close()      ← TERMINATE
  |                               |
```

> ⚠️ **Exam Trap**: `accept()` returns a **new** socket descriptor, not the original listening socket. The original socket keeps listening for more clients. This is how a server can handle multiple connections.

---

## How Do Datagram Sockets Differ in API Usage? 📦

Datagram sockets are similar to stream sockets with these key differences:

Sockets are created with `SOCK_DGRAM` instead of `SOCK_STREAM`. There is **no need** for `connect()`, `listen()`, or `accept()` — no connection establishment or termination. Instead of `send()`/`recv()`, you use **`sendto()`/`recvfrom()`** which include the destination/source address in each call (since there's no established connection). Data is sent in **packets**, not as a byte stream.

---

# 🎯 PART 5: PROJECT 3a — THREE-WAY HANDSHAKE

---

## What Is the Three-Way Handshake in Project 3a? 🤝🤝🤝

This project implements a simplified three-way handshake between a client and server:

```
Client                              Server
  |                                   |
  |  ──── HELLO X ──────────────────► |  Server prints "HELLO X"
  |                                   |  Server computes Y = X + 1
  |  ◄──── HELLO Y ────────────────── |
  |  Client prints "HELLO Y"          |
  |  Client computes Z = Y + 1        |
  |  ──── HELLO Z ──────────────────► |  Server prints "HELLO Z"
  |  Close connection                 |  Close connection
  |                                   |
```

The client sends `HELLO X` (where X is some number). The server receives it, prints it, computes `Y = X + 1`, and sends back `HELLO Y`. The client receives it, prints it, computes `Z = Y + 1`, and sends `HELLO Z`. The server receives and prints it. Both sides close the connection.

This exercise ties together all the socket API concepts: `socket()`, `bind()`, `listen()`, `accept()`, `connect()`, `send()`, `recv()`, and `close()`.

---

# 🧠 Master Summary: How Everything Relates

```
USER SPACE
  └── User Application
       └── File System API / Socket API
            │
════════════ System Call Boundary ════════════
            │
KERNEL SPACE
  ├── Virtual File System (VFS)
  │    ├── File Systems (ext4, etc.)
  │    ├── Block Device Drivers ←── I/O Scheduler
  │    ├── Character Device Drivers ←── Line Discipline
  │    └── Network Sockets ←── Protocol Drivers (TCP/IP)
  │                              └── Network Device Driver
  │
  ├── Device Drivers (start I/O, block until done)
  │    └── Use Memory-Mapped I/O or Port-Mapped I/O
  │
  ├── Interrupt Handlers (unblock drivers via semaphores)
  │
  └── DMA Controller Interface (program DMA, get interrupted when done)
            │
════════════ Hardware Boundary ════════════
            │
HARDWARE
  ├── DMA Controller
  ├── Device Controllers (with registers + data buffers)
  ├── Network Interface Cards
  └── Physical Devices (disks, keyboards, NICs, etc.)
```

The progression of concepts is: **devices exist** → **controllers interface with them** → **drivers let the OS talk to controllers** → **interrupt handlers notify drivers when I/O completes** → **DMA offloads bulk data transfer from CPU** → **for networking, sockets provide the user-facing API** → **the TCP/IP stack and network drivers handle the rest**.

---

# 🎯 Top Tricky Exam Points Recap

1. **Memory-mapped I/O requires disabling caching** for device pages — otherwise writes get stuck in cache and never reach the device.
2. **`accept()` returns a NEW socket** — the original keeps listening.
3. **TCP does NOT preserve message boundaries** — it's a byte stream. UDP does.
4. **DMA interrupts CPU only ONCE per entire transfer**, not per byte.
5. **Network byte order is big-endian** — always use `htons()`/`htonl()` for port numbers and addresses.
6. **Port numbers 0–1023 are reserved** — use 1024+ for your applications.
7. **Device drivers block; interrupt handlers unblock them** — they work as a pair.
8. **Everything in Unix is a file** — even devices (`/dev/printer1`) and sockets are accessed through file descriptors.
9. **The VFS unifies all I/O types** — regular files, block devices, character devices, and network sockets all go through it.
10. **A checksum** is used by the disk controller to verify data integrity after reading from the physical media — it's computed from the data using a hash function.
~~~