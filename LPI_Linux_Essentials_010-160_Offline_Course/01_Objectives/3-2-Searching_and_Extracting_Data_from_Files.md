# Objective 3.2: Searching and Extracting Data from Files

**LPI weight:** 3

### SEE

```text
file → grep → sort → cut → wc
             ↑
           pipe |
```

Pipes connect stdout of one command to stdin of another.

### DO

```bash
cd ~/lpi-labs
mkdir -p obj32
printf 'alice:admin
bob:user
carol:admin
' > obj32/users.txt

cat obj32/users.txt
grep 'admin' obj32/users.txt
grep 'admin' obj32/users.txt | cut -d: -f1
grep 'admin' obj32/users.txt | cut -d: -f1 | sort
grep 'admin' obj32/users.txt | wc -l
```

Try `head`, `tail`, and `less` on the file.

### KNOW

Basic regular expressions in scope include `.`, `[ ]`, `*`, and `?`. Redirection includes `>`, `>>`, `<`, and `2>`.

### CHALLENGE

Find all lines containing a chosen pattern, extract one field, alphabetize the result, and count the lines.

### QUIZ

1. What does `|` do?
2. Difference between `>` and `>>`?
3. What does `grep` search?
4. What does `wc -l` count?
5. What does `cut -d: -f1` mean?

### ANSWERS

1. Pipes stdout into another command's stdin.
2. `>` replaces/truncates the target; `>>` appends.
3. Text patterns in input.
4. Lines.
5. Use `:` as delimiter and select field 1.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
