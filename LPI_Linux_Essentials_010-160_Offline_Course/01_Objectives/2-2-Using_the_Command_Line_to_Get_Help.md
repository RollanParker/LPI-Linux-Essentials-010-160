# Objective 2.2: Using the Command Line to Get Help

**LPI weight:** 2

### SEE

```text
Need help?
   ↓
man command
   ↓
NAME / SYNOPSIS / DESCRIPTION / OPTIONS
   ↓
try command
```

### KNOW

Know `man`, `info`, `/usr/share/doc/`, and `locate` as ways to find information.

### DO

```bash
man ls
```

Inside `man`:
- `/pattern` searches
- `n` moves to the next match
- `q` exits

Then:

```bash
info coreutils
ls /usr/share/doc/ | head
```

### CHALLENGE

Without searching the web, determine what `-a` means for `ls`.

### QUIZ

1. What does `man` provide?
2. How do you search inside a man page?
3. How do you exit `man`?
4. Where can package documentation live?
5. What is `info`?

### ANSWERS

1. Manual pages.
2. `/pattern`.
3. `q`.
4. Often `/usr/share/doc/`.
5. Another documentation system with structured information pages.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
