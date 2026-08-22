# Objective 4.3: Where Data is Stored

**LPI weight:** 3

### SEE

```text
/etc       configuration
/var/log   logs
/boot      boot-related files
/proc      process/kernel view
/dev       devices
/sys       kernel/device information
```

Processes are running instances of programs.

### DO

```bash
ps
ps aux | head
free -h
ls /proc | head
ls /var/log | head
dmesg | tail
```

Some systems require elevated privileges for parts of `dmesg`.

### CHALLENGE

Find one running process, identify its PID, and explain where you would look for system logs.

### QUIZ

1. What is a process?
2. What does `ps` show?
3. What does `free` show?
4. What is `/proc`?
5. Where are many system logs stored?

### ANSWERS

1. A running instance of a program.
2. Process information.
3. Memory usage.
4. A virtual filesystem exposing process/kernel information.
5. Often `/var/log/`.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
