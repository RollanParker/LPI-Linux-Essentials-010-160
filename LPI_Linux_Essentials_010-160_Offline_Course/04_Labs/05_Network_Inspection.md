# Lab Pack 05 — Network Inspection

Without changing network configuration, identify:

- active interface
- IPv4 address
- IPv6 address if present
- default route
- DNS configuration
- local hosts file
- listening sockets

Useful commands:

```bash
ip addr show
ip route show
cat /etc/resolv.conf
cat /etc/hosts
ss -lntup
```

Explain what each command tells you.
