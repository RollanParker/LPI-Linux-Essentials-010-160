# Objective 2.1: Command Line Basics

**LPI weight:** 3

### SEE

```text
command [options] [arguments]

echo "hello"
│    │
│    └── argument
└── command
```

Shells interpret commands. Bash is a common shell.

### KNOW

Know Bash, command syntax, variables, quoting, `echo`, `history`, `PATH`, `export`, and `type`.

### DO

```bash
echo hello
name="Linux"
echo "$name"
echo '$name'
echo "$PATH"
type echo
history | tail
```

Observe the difference between single and double quotes.

### CHALLENGE

Create a variable containing your name and print a sentence containing that variable.

### BREAK IT

Try:

```bash
echo "$does_not_exist"
```

Notice that an unset variable usually expands to an empty string.

### QUIZ

1. What does `$PATH` contain?
2. What does `export` do to a shell variable?
3. What is the difference between single and double quotes?
4. What does `type` help identify?
5. What does `history` show?

### ANSWERS

1. Directories searched for executable commands.
2. Makes a variable available to child processes.
3. Double quotes allow variable/command expansion; single quotes generally preserve literal text.
4. How a command name is interpreted/resolved by the shell.
5. Previously entered commands.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
