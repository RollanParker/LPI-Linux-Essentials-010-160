# Objective 2.3: Using Directories and Listing Files

**LPI weight:** 2

### SEE

```text
/                         absolute root
└── home
    └── student
        ├── file.txt
        └── .hidden
```

`/home/student/file.txt` is absolute. `./file.txt` and `../file.txt` are relative.

### DO

```bash
mkdir -p ~/lpi-labs/obj23/demo
cd ~/lpi-labs/obj23/demo
touch visible.txt
touch .hidden.txt
pwd
ls
ls -la
ls -l
cd ..
cd -
```

### CHALLENGE

Starting from your home directory, reach the demo directory using only relative paths.

### QUIZ

1. What does `~` represent?
2. What does `.` mean?
3. What does `..` mean?
4. What makes a filename hidden in normal Linux listings?
5. What is the difference between absolute and relative paths?

### ANSWERS

1. The current user's home directory.
2. Current directory.
3. Parent directory.
4. A leading dot in its name.
5. Absolute paths start from `/`; relative paths start from the current location.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
