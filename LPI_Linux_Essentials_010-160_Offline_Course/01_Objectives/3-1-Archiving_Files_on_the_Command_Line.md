# Objective 3.1: Archiving Files on the Command Line

**LPI weight:** 2

### SEE

```text
many files
   ↓
tar archive
   ↓
one container
   ↓
compression (gzip/xz/bzip2)
   ↓
smaller archive
```

Archiving and compression are different operations.

### DO

```bash
cd ~/lpi-labs
mkdir -p obj31/data
printf 'alpha
' > obj31/data/a.txt
printf 'beta
' > obj31/data/b.txt

tar -cf obj31/data.tar obj31/data
tar -tf obj31/data.tar

gzip -k obj31/data.tar
ls -lh obj31/data.tar*
```

### CHALLENGE

Create an archive of a directory, list its contents without extracting it, then extract it into a separate directory.

### QUIZ

1. What does `tar` primarily do?
2. Is archiving the same as compression?
3. What does `tar -t` do?
4. Name two compression formats/tools.
5. What does `unzip` handle?

### ANSWERS

1. Creates/extracts archives.
2. No.
3. Lists archive contents.
4. gzip, bzip2, xz, zip are examples.
5. ZIP archives.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
