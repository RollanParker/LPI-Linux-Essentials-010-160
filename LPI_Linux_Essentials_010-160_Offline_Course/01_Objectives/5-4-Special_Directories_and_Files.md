# Objective 5.4: Special Directories and Files

**LPI weight:** 1

### SEE

```text
/tmp      temporary data
/var/tmp  temporary data with different persistence expectations
symlink   name → target
sticky bit directory
          ↓
users generally cannot remove each other's files
```

### DO

```bash
mkdir -p ~/lpi-labs/obj54
ln -s ~/lpi-labs/obj54 ~/lpi-labs/obj54-link
ls -ld ~/lpi-labs/obj54 ~/lpi-labs/obj54-link
```

Inspect `/tmp`:

```bash
ls -ld /tmp
```

### KNOW

Know `/tmp`, `/var/tmp`, sticky bit, symbolic links, `ls -d`, and `ln -s`.

### CHALLENGE

Create a symbolic link and prove that it points to the intended target.

### QUIZ

1. What is a symbolic link?
2. What command creates one?
3. What is the purpose of the sticky bit on a shared temporary directory?
4. Why use `ls -d`?
5. Name two temporary-file locations.

### ANSWERS

1. A filesystem entry that points to another path.
2. `ln -s`.
3. It restricts deletion/renaming in a shared directory to appropriate owners/privileged users.
4. To list the directory entry itself rather than its contents.
5. `/tmp` and `/var/tmp`.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
