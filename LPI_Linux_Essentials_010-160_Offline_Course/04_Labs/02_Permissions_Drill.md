# Lab Pack 02 — Permissions Drill

Create a file and set each mode without looking up the numeric values.

Targets:

- owner: `rwx`, group: `r-x`, other: `---`
- owner: `rw-`, group: `r--`, other: `---`
- owner: `rw-`, group: `rw-`, other: `r--`

For each target:
1. Use `chmod`.
2. Verify with `ls -l`.
3. Convert symbolic permissions to octal.
4. Convert octal back to symbolic permissions.
