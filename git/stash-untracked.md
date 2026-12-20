# Stash new files too

```bash
git stash push -u -m "wip: login form"
```

Plain `git stash` skips untracked files. `-u` includes them, and `-m` gives the stash a name you will recognise in `git stash list`.
