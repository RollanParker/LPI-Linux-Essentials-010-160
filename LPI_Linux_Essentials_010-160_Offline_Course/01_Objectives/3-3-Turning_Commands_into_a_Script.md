# Objective 3.3: Turning Commands into a Script

**LPI weight:** 4

### SEE

```text
script
  ↓
#!/bin/bash
  ↓
variables / arguments
  ↓
commands / loops
  ↓
exit status
```

### DO

Create a script:

```bash
cd ~/lpi-labs
mkdir -p obj33
cat > obj33/hello.sh <<'EOF'
#!/bin/bash
name="${1:-student}"
echo "Hello, $name"
EOF

chmod +x obj33/hello.sh
./obj33/hello.sh Linux
echo $?
```

Now make a loop:

```bash
cat > obj33/list.sh <<'EOF'
#!/bin/bash
for item in "$@"; do
    echo "ITEM: $item"
done
EOF

chmod +x obj33/list.sh
./obj33/list.sh one two three
```

### KNOW

Understand shebangs, `/bin/bash`, variables, positional arguments, `"$@"`, `for`, `echo`, and exit status.

### CHALLENGE

Write a script that accepts filenames as arguments and prints each filename on its own line.

### BREAK IT

Remove execute permission and try running `./obj33/hello.sh`. Diagnose the error and restore permission.

### QUIZ

1. What does `#!/bin/bash` specify?
2. What is `$1`?
3. What is `"$@"`?
4. What does `chmod +x` do?
5. What does exit status 0 normally indicate?

### ANSWERS

1. The interpreter used to execute the script.
2. First positional argument.
3. All positional arguments, preserving argument boundaries when quoted.
4. Adds execute permission.
5. Success.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
