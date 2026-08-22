# Visual Cheat Sheet

## Paths

```text
/                       root
├── home/               users' home directories
├── etc/                configuration
├── var/                changing data + logs
├── tmp/                temporary files
├── boot/               boot-related files
├── dev/                device files
├── proc/               process/kernel information
└── sys/                kernel/device information
```

## Path types

```text
/home/alex/file.txt     absolute path
../file.txt             relative path
./script.sh             current directory
~/file.txt              current user's home
```

## Permissions

```text
-rwxr-x---
 ^^^ ^^^ ^^^
  |   |   |
 user group other

r = 4
w = 2
x = 1

rwx = 7
r-x = 5
r-- = 4
--- = 0
```

## Redirection

```text
command > file       stdout → replace file
command >> file      stdout → append
command < file       file → stdin
command 2> file      stderr → file
command1 | command2  stdout → stdin
```

## Common command families

```text
where am I?        pwd
list               ls
move around        cd
make file          touch
make directory     mkdir
copy               cp
move/rename        mv
remove             rm
read                cat / less
first lines        head
last lines         tail
search text        grep
count              wc
sort               sort
split columns      cut
archive            tar
compress           gzip / bzip2 / xz
network config     ip
connectivity       ping
DNS lookup         host
processes          ps / top
memory             free
identity           id
permissions        chmod
ownership          chown
```

## Shell expansion

```text
$NAME       variable expansion
"$NAME"     preserve spaces as one argument
'$NAME'     literal $NAME
*           wildcard: many characters
?           wildcard: one character
[abc]       one character from set
```

## Shell script anatomy

```bash
#!/bin/bash
name="$1"

for item in "$@"; do
    echo "$item"
done

exit 0
```
