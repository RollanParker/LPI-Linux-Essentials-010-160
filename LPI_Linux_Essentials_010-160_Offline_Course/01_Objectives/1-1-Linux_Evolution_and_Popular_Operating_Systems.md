# Objective 1.1: Linux Evolution and Popular Operating Systems

**LPI weight:** 2

### SEE

```text
Linux kernel
    ↓
Distribution
├── kernel
├── package manager
├── libraries
├── system tools
└── applications
```

A distribution is a complete operating-system environment built around the Linux kernel.

Think in families:
- Debian → Ubuntu → Linux Mint
- Red Hat family → Red Hat Enterprise Linux, CentOS
- SUSE → openSUSE
- Raspberry Pi → commonly Raspberry Pi OS
- Android uses the Linux kernel but is not a conventional desktop Linux distribution.

Linux also appears in embedded systems, servers, cloud infrastructure, phones, and appliances.

### KNOW

Be able to distinguish **kernel**, **distribution**, and **application**. Know the named distributions and the idea of Linux in cloud and embedded systems.

### DO

```bash
uname -a
cat /etc/os-release
```

Compare the kernel information with the distribution information.

### CHALLENGE

Find your distribution name, version, and kernel version without using a graphical settings application.

### QUIZ

1. What is the kernel's role?
2. Is Ubuntu a kernel or a distribution?
3. Name two Debian-family distributions.
4. Why is Android relevant to Linux?
5. What does "Linux in the cloud" generally mean?

### ANSWERS

1. It is the core that manages hardware/resources and provides core OS services.
2. Distribution.
3. Debian and Ubuntu; Linux Mint is another.
4. Android uses the Linux kernel.
5. Linux systems running as cloud workloads/servers or virtual machines.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
