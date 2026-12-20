# Delete local branches that are already merged

```bash
git branch --merged main | grep -vE '^\*|\bmain$' | xargs -r git branch -d
```

`-d` refuses to delete anything that is not fully merged, so this is safe. Add `git fetch --prune` first to drop remote-tracking branches that no longer exist.
