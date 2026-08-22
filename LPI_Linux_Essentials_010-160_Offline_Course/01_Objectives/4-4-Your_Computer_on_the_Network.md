# Objective 4.4: Your Computer on the Network

**LPI weight:** 2

### SEE

```text
computer → switch/router → LAN → Internet
             |
            DNS
             ↓
        name → IP address
```

### DO

```bash
ip addr show
ip route show
ss
cat /etc/resolv.conf
cat /etc/hosts
ping -c 3 127.0.0.1
host example.com
```

### KNOW

Know basic IPv4/IPv6 concepts, interfaces, routes, DNS, `/etc/resolv.conf`, `/etc/hosts`, `ping`, `host`, `ss`, and `ip`.

### CHALLENGE

Identify your active interface, default route, and DNS resolver configuration.

### QUIZ

1. What does `ip addr` show?
2. What is a default route?
3. What does DNS do?
4. What does `/etc/hosts` contain?
5. What does `ss` help inspect?

### ANSWERS

1. Network interfaces and addresses.
2. Where traffic goes when no more-specific route exists.
3. Resolves names to addresses and related DNS data.
4. Local hostname-to-address mappings.
5. Network sockets/connections/listening services.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
