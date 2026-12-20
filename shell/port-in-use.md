# What is using this port?

```bash
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

Shows the process and PID listening on port 3000. Then stop it with `kill <PID>`. On Linux, `ss -ltnp 'sport = :3000'` does the same.
