# Reuse the last argument of the previous command

```bash
mkdir -p src/components/forms
cd !$
```

`!$` expands to the last argument of the previous command. In bash and zsh, `Alt+.` (or `Esc .`) inserts it so you can see it before you press Enter.
