# Undo the last commit but keep the changes

```bash
git reset --soft HEAD~1
```

`--soft` moves the branch back one commit and leaves every change staged, so you can fix the message or split the commit. Use `--mixed` (the default) to keep the changes unstaged instead.
