# Objective 1.2: Major Open Source Applications

**LPI weight:** 2

### SEE

```text
Desktop        Server             Development
Firefox        Apache / NGINX     C / Java / Python / PHP
Thunderbird    MariaDB / MySQL    JavaScript / Perl / shell
LibreOffice    Samba / NFS
GIMP           Nextcloud
```

### KNOW

Know what the major named applications/languages are used for and recognize package-management concepts such as repositories and tools including `apt-get`, `dpkg`, `rpm`, and `yum`.

### DO

On a Debian/Ubuntu system:

```bash
apt --version
dpkg --version
```

Do not install packages during the lab unless you know what they do.

### CHALLENGE

Explain the difference between an application, a programming language, and a package manager.

### QUIZ

1. What is Firefox?
2. What is Apache HTTPD?
3. What is MariaDB?
4. What does a package manager do?
5. Name one Debian-family package tool.

### ANSWERS

1. Web browser.
2. Web server.
3. Relational database server.
4. Installs, removes, updates, and tracks software packages and dependencies.
5. `apt-get` or `dpkg`.


## Mastery checkpoint
- [ ] I can explain the core idea without notes.
- [ ] I completed the lab.
- [ ] I completed the challenge without being told the command.
- [ ] I can answer the quiz from memory.
- [ ] I can troubleshoot a basic mistake in this area.
