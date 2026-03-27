~~~

https://addyosmani.com/blog/comprehension-debt/
https://www.nytimes.com/2026/03/12/magazine/ai-coding-programming-jobs-claude-chatgpt.html?unlocked_article_code=1.T1A.BEEt.ZPqDcB7bR6XM&smid=url-share


Please find below responses to your followup.

Q1: Can interrupt be raised by either I/O device OR DMA controller?

Yes. Depends on architecture - sometimes the device controller raises it, sometimes a separate DMA controller. Either way, hardware signals completion via interrupt and the flow is the same.

Q2: Is device buffer different from device/control registers?

Yes, completely different:

Device buffer: Temporary data storage on the device
Control/status registers: Configuration interface (CPU programs these)
Analogy: registers are the "control panel," buffer is the "storage area."

Q3: Is interrupt handler within the device driver?

Yes. When hardware raises an interrupt, CPU jumps to kernel's interrupt dispatcher, which calls the appropriate driver's interrupt handler based on interrupt ID.

Q4: Driver wakes waiting process - from which queue?

Process is blocked (waiting for I/O). Interrupt handler marks I/O complete and transitions process from blocked to ready state. Scheduler then picks it up from ready queue.

Flow: Process blocked on I/O → interrupt → handler marks done → process ready → scheduler runs it.

----
The program will not hang. The second explanation is correct. Here's why the EOF-based reasoning, while generally sound as a principle, doesn't actually apply to this specific code.

Why read() does not block forever here
The critical thing to understand is what read() on a pipe actually does. It blocks only when the pipe is empty and at least one write-end file descriptor is still open. The moment there is any data in the pipe, read() returns however many bytes are available (up to the requested amount). It does not wait for EOF or for the buffer to be completely filled.

Here's the actual sequence of events:

The parent calls write(fd[1], "hello", 5), which puts 5 bytes into the pipe. The parent then calls wait(NULL) and blocks waiting for the child. Meanwhile, the child calls read(fd[0], buffer, sizeof(buffer)). Either the data is already in the pipe (and read returns immediately with 5), or the child reaches read first and blocks until the parent writes (then read returns with 5). Either way, bytes_read is 5, the child prints "Child read message.", closes fd[0], and calls exit(0). Once the child terminates, wait(NULL) in the parent unblocks, the parent prints "Parent: Done.", and everything terminates cleanly.

When the EOF argument would matter
The concern about the parent not closing fd[1] is a real and important principle, but it applies to a different pattern — specifically, when the child loops on read() until it sees EOF (i.e., read returns 0). Something like:

c
while ((bytes_read = read(fd[0], buffer, sizeof(buffer))) > 0) {
    // process data
}

In that loop, the child would successfully read the first 5 bytes, go back to the top of the loop, call read() again, and then block forever because the pipe is empty but the parent still has fd[1] open. The kernel would keep the child waiting since a writer could theoretically still send more data. That would be a genuine hang, and the fix would be for the parent to close(fd[1]) after writing.

But in your code, read() is called exactly once. The child doesn't need EOF to make progress — it just needs data, which the parent provides. So the parent's failure to close fd[1] is sloppy but harmless in this particular case.

~~~