# Objective 4.2: Understanding Computer Hardware

**LPI weight:** 2

### SEE

```text
CPU ←→ RAM
 │      │
 └── motherboard ── storage
          │
          ├── GPU/display
          ├── network
          └── peripherals
```

Storage may be HDD or SSD and can contain partitions. Linux device names commonly appear under `/dev/`.

### DO

```bash
ls /dev/sd* 2>/dev/null | head
lsblk
```

If available:

```bash
lspci | head
```

### CHALLENGE

Identify your system's main storage device and explain the difference between a disk and a partition.

### QUIZ

1. What does RAM provide?
2. What is a CPU?
3. What is a partition?
4. Where are Linux device files commonly represented?
5. Why are drivers needed?

### ANSWERS

1. Fast working memory for active programs/data.
2. Processor that executes instructions.
3. A logical subdivision of storage.
4. `/dev/`.
5. They allow the OS to communicate with hardware.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
