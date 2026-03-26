~~~
However, I will try to simplify with three separate paths:

1. Control path (CPU to Device):
Driver programs device/DMA registers using MMIO or port I/O:
 ∙ Memory address where data should go
 ∙ Transfer size
 ∙ Direction (read/write)
 ∙ Start command

2. Data path (Device to RAM, bypassing CPU):
DMA engine moves bytes directly between device buffer and RAM. CPU is free during this time.

3. Notification path (Device to CPU):
When done, device/DMA controller raises interrupt, CPU runs driver’s interrupt handler, driver wakes waiting process.

Key points for CIT 5950:
Your workflow is correct: Device finishes, interrupt occurs, CPU runs driver code, driver checks status and completes request.

MMIO vs port I/O: Just different ways to access device registers (control path). Doesn’t affect how DMA moves data.

DMA benefit: CPU programs registers once, then hardware moves all data without CPU involvement.

What to know: Interrupt-driven I/O flow, why DMA is efficient (frees CPU), high-level roles of driver/DMA/ISR.
~~~