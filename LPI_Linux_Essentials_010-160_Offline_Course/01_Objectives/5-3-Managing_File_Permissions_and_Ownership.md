# Objective 5.3: Managing File Permissions and Ownership

**LPI weight:** 2

### SEE

```text
-rwxr-x---
 ^^^ ^^^ ^^^
 user group other

r=4  w=2  x=1

rwx = 7
r-x = 5
--- = 0
```

For a regular file:
- `r` = read contents
- `w` = modify contents
- `x` = execute as a program

For directories, permissions have directory-specific effects.

### DO

```bash
cd ~/lpi-labs
mkdir -p obj53
touch obj53/demo.txt
chmod 640 obj53/demo.txt
ls -l obj53/demo.txt
```

If you own the file:

```bash
chmod u+x obj53/demo.txt
```

Ownership can be inspected with `ls -l`; `chown` generally requires appropriate privileges.

### CHALLENGE

Make a file readable/writable by its owner, readable by its group, and inaccessible to others.

### QUIZ

1. What does 640 mean?
2. What does `chmod` change?
3. What does `chown` change?
4. Which permission bit is execute?
5. What does `ls -l` show at the start of its output?

### ANSWERS

1. owner rw, group r, other none.
2. Permissions/mode bits.
3. Ownership.
4. `x`, value 1.
5. File type and permission bits, followed by ownership and other metadata.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
