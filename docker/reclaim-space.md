# Free disk space used by Docker

```bash
docker system df          # see what is using space
docker system prune       # stopped containers, unused networks, dangling images
docker builder prune      # build cache, often the biggest part
```

Add `-a` to `system prune` to also remove images no container uses. Volumes are only removed with `--volumes`.
