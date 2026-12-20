# Time each phase of an HTTP request

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}s\nconnect %{time_connect}s\ntls %{time_appconnect}s\nfirst byte %{time_starttransfer}s\ntotal %{time_total}s\n' https://example.com
```

Shows whether a slow API is slow at DNS, TLS, or in the server itself (first byte).
