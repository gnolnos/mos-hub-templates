# Immich stack (MOS)

Four containers, one stack:

| Service | container_name | Purpose |
|---|---|---|
| `immich-server` | immich-server | API, web UI, background jobs (port **2283**) |
| `immich-machine-learning` | immich-machine-learning | CLIP/face/OCR models |
| `database` | immich-postgres | PostgreSQL + VectorChord (pgvecto.rs fork) |
| `redis` | immich-redis | valkey cache / job queue |

## Deploy

```sh
cp .env.example .env   # then edit the paths + DB password
docker compose up -d
# NVIDIA box:
docker compose -f compose.yaml -f compose.gpu-nvidia.yaml up -d
```

The MOS Hub creates the stack for you: only the `.env` values need editing.

## Migrating the existing ThanhLong library

Immich keeps three kinds of data and they are not interchangeable:

1. **Postgres** (`DB_LOCATION`) — the catalog. Dump it properly, don't copy the
   live data dir from a running container:
   `docker exec immich-postgres pg_dump -U postgres immich > immich.sql`
2. **Upload/library** (`UPLOAD_LOCATION`) — the originals plus generated
   `thumbs/`, `encoded-video/`, `profile/`. Safe to rsync whole.
3. **Model cache** (`MODEL_CACHE_LOCATION`) — regenerated automatically; skip it
   if you want a faster copy.

`SERVER_PORT` is the only published port; nothing else is exposed outside the
stack network.

## Notes

- The base file is CPU-only so it also runs on a node without a GPU. GPU support
  is opt-in via `compose.gpu-nvidia.yaml` (`-cuda` ML image + NVENC).
- `IMMICH_VERSION=release` tracks the stable channel; pin an exact version if you
  want reproducible rebuilds.
- If the library lives on ThanhLong and you want to keep it there over NFS, use
  the same `driver_opts` shape as `compose/arr-apps` (`device` must be the full
  `host:/export/path` form).
