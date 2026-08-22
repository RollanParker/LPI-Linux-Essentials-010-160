# Objective 5.2: Creating Users and Groups

**LPI weight:** 2

### SEE

```text
user
 ├── UID
 ├── primary group
 └── supplementary groups
```

### DO

Use a disposable VM or system where you have permission to administer users.

```bash
sudo groupadd lpi-demo
sudo useradd -m -G lpi-demo lpi-student
sudo passwd lpi-student
id lpi-student
```

Clean up afterward if appropriate:

```bash
sudo userdel -r lpi-student
sudo groupdel lpi-demo
```

### KNOW

Know `useradd`, `groupadd`, `passwd`, `/etc/skel/`, UIDs, groups, and the basic relationship among account files.

### CHALLENGE

Create a temporary user with a home directory and a supplementary group, verify it, then remove it safely.

### QUIZ

1. What does `useradd -m` commonly do?
2. What is a UID?
3. What does `groupadd` create?
4. What is `/etc/skel/` used for?
5. What command changes a user's password?

### ANSWERS

1. Creates a home directory.
2. User ID number.
3. A group.
4. Template files used when creating home directories.
5. `passwd`.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
