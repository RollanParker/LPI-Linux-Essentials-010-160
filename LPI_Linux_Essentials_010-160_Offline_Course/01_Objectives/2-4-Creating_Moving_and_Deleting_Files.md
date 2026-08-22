# Objective 2.4: Creating, Moving and Deleting Files

**LPI weight:** 2

### SEE

```text
touch      create/update file timestamp
mkdir      create directory
cp         copy
mv         move/rename
rm         remove file
rmdir      remove empty directory
```

Linux filenames are case-sensitive.

### DO

```bash
cd ~/lpi-labs
mkdir -p obj24/work
cd obj24/work
touch One.txt two.txt
cp One.txt copy.txt
mv two.txt renamed.txt
ls
rm copy.txt
mkdir empty
rmdir empty
```

### CHALLENGE

Create three files, make a backup copy of one, rename another, and remove the backup.

### QUIZ

1. Which command copies?
2. Which command renames?
3. Can `rmdir` remove a non-empty directory?
4. Are `File.txt` and `file.txt` normally the same filename?
5. What does `touch` commonly do?

### ANSWERS

1. `cp`.
2. `mv`.
3. No.
4. No; Linux filenames are case-sensitive.
5. Creates an empty file if absent or updates timestamps if present.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
