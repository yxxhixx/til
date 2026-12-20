# Find the commit that broke something

```bash
git bisect start
git bisect bad            # current commit is broken
git bisect good v1.2.0    # this one worked
# test, then mark each step with `git bisect good` or `git bisect bad`
git bisect reset          # back to where you started
```

Automate it with a test script that exits non-zero on failure:

```bash
git bisect run npm test
```
