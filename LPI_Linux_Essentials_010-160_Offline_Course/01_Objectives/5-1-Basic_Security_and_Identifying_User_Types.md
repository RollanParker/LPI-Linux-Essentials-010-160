# Objective 5.1: Basic Security and Identifying User Types

**LPI weight:** 2

### SEE

```text
root
  │
  ├── administrative power
  │
users
  ├── normal accounts
  └── system/service accounts
```

### KNOW

Know root vs standard users, system users, `/etc/passwd`, `/etc/shadow`, `/etc/group`, `id`, `who`, `w`, `last`, `sudo`, and `su`.

### DO

```bash
id
who
w
tail -n 5 /etc/passwd
tail -n 5 /etc/group
```

Avoid reading `/etc/shadow` unless you understand that it contains sensitive password-related data and access is restricted.

### CHALLENGE

Determine your UID, primary group, and supplementary groups.

### QUIZ

1. What is UID 0 normally associated with?
2. What is `/etc/passwd`?
3. Why is `/etc/shadow` protected?
4. What does `sudo` provide?
5. What does `id` show?

### ANSWERS

1. Root.
2. User account information.
3. It contains password hashes/related authentication data.
4. Controlled execution of commands with elevated privileges.
5. User and group identity information.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
