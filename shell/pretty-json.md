# Pretty-print JSON from the terminal

```bash
curl -s https://api.github.com/repos/cli/cli | jq '.stargazers_count, .license.name'
```

Without `jq`, Python works everywhere:

```bash
cat response.json | python3 -m json.tool
```
