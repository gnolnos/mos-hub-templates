# MOS Hub — gnolnos Templates

Docker templates for the **[MOS](https://forms-official.net) Hub** (My Own Service OS) for apps published by `gnolnos` that are not packaged upstream.

## Install

In MOS: **Settings → System Configuration → MOS Hub Settings** → add `https://github.com/gnolnos/mos-hub-templates` → **Refresh**. Then **Docker → MOS Hub** to deploy a template.

## Templates

| App | Port(s) | Image | Category | Notes |
|-----|---------|-------|----------|-------|
| [Gnolnos Portfolio](https://github.com/gnolnos/gnolnos-Portfolio) | 80 | `gnolnos/my-portfolio:latest` | Hosting | Static React portfolio (Nginx) |
| [Piper FastAPI Wrapper](https://github.com/gnolnos/piper-fastapi-wrapper) | 5002 | `gnolnos/piper-fastapi-wrapper:latest` | AI | REST TTS bridge → Piper Wyoming |
| [Wyoming Vietnamese ASR](https://github.com/gnolnos/Wyoming-Vietnamese-ASR) | 10301 / 8090 | `gnolnos/wyoming-vietnamese-asr:latest` | AI | Vietnamese STT; `MODE=wyoming` or `MODE=fastapi` |
| [WhisperX ASR Service](https://github.com/murtaza-nasir/whisperx-asr-service) | 9000 | `learnedmachine/whisperx-asr-service:latest` | AI | Word timestamps + diarization; needs `HF_TOKEN` |
| [Optimisarr (dev)](https://github.com/gnolnos/optimisarr) | 8787 | `ghcr.io/gnolnos/optimisarr:dev` | Media | FFmpeg optimiser DEV build (signed A/B streaming, live job detail) — test, not production |
| [AdGuard Home 201](https://github.com/AdguardTeam/AdGuardHome) | 53/tcp+udp, 3000 | `adguard/adguardhome` | Network | Secondary DNS resolver (macvlan `.201`), appdata layout from ThanhLong |
| [AdGuard Buddy](https://github.com/chrizzo84/adguard-buddy) | 3000 | `ghcr.io/chrizzo84/adguard-buddy:latest` | Network | Syncs + monitors several AdGuard Home instances (macvlan `.205`) |
| [Chromium](https://github.com/ich777/docker-chrome) | 8080 | `ghcr.io/ich777/chrome` | Tools | Headless Chromium with noVNC, `--shm-size=2G` |
| [Frigate](https://github.com/blakeblackshear/frigate) | 5000, 8554, 8555, 8971 | `ghcr.io/blakeblackshear/frigate:stable-tensorrt` | Media | NVR + AI detection; NVIDIA runtime, Coral USB passthrough |
| [Home Assistant Container](https://www.home-assistant.io/) | 8123 | `ghcr.io/home-assistant/home-assistant:stable` | HomeAutomation | Core flavour (no Supervisor), macvlan `.200`, config copied from ThanhLong |
| [Hass Configurator](https://github.com/danielperna84/hass-configurator) | 3218 | `causticlab/hass-configurator-docker:x86_64` | HomeAutomation | Web editor for the HA config folder |
| [Hass Postgres](https://hub.docker.com/_/postgres) | 5432 | `postgres:15-alpine` | Database | HA recorder DB (replaces SQLite history) |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | 9119, 8642, 9900-9910 | `nousresearch/hermes-agent:latest` | AI | Agent + dashboard + multi-platform gateways, A2A ports optional |
| [Komodo Periphery](https://github.com/moghtech/komodo) | 8120 | `ghcr.io/moghtech/komodo-periphery:2` | Dev | Connect a MOS node to Komodo Core (docker socket + `/mnt`) |
| [Mosquitto](https://mosquitto.org/) | 1883 | `eclipse-mosquitto:2` | HomeAutomation | MQTT broker for Z2M / ESPHome / HA (macvlan `.105`) |
| [Nextcloud AIO](https://github.com/nextcloud/all-in-one) | 8080, 11000 | `nextcloud/all-in-one:latest` | Hosting | Master container only — it pulls and manages the whole stack |
| [Ollama](https://github.com/ollama/ollama) | 11434 | `ollama/ollama` | AI | Local LLM runtime, models in `/mnt/appdata/appdata/ollama` |
| [RackPeek](https://github.com/aptacode/rackpeek) | 8080 | `aptacode/rackpeek:latest` | Tools | Homelab inventory / rack documentation (macvlan `.2`) |
| [Syncthing](https://syncthing.net/) | 8384, 22000, 21027 | `lscr.io/linuxserver/syncthing` | Tools | Syncs Obsidian vault + profile folder (macvlan `.3`) |

### Compose stacks

| Stack | Service | Ports | Notes |
|-------|---------|-------|-------|
| [PolyVoice](compose/PolyVoice/README.md) | dubbing pipeline: WhisperX + WyViet-ASR + Piper + bridge + Ollama | 9000, 8090/10301, 5002, 10200, 11434 | Chain lồng tiếng đa ngôn ngữ; CPU, NVIDIA GPU, AMD/ROCm |
| [Immich](compose/immich/README.md) | photo & video backup: server + ML + postgres(vectorchord) + valkey | 2283 | CPU base, optional `compose.gpu-nvidia.yaml` (CUDA ML + NVENC) |

## Repository layout

```
docker/            # single-container templates (one JSON per app)
  GnolnosPortfolio.json
  PiperFastAPIWrapper.json
  WyomingVietnameseASR.json
  OptimisarrDev.json
  WhisperX.json
compose/           # multi-container stacks (one subfolder per app)
  PolyVoice/
    compose.yaml
    compose.gpu-nvidia.yaml
    compose.gpu-amd.yaml
    .env
    template.json
    README.md
images/            # PNG/JPG icons referenced by the JSON templates
  gnolnos-portfolio.png
  piper-tts-bridge.png
  whisperx.png
  wyoming-vietnamese-asr.png
  polyvoice.png
maintainer.json    # REQUIRED — the Hub ignores repos without this file
README.md
```

## Conventions

- Standard host path `/mnt/appdata/appdata/<app>` for persistent data (matches the `appdata` pool on these Unraid/MOS boxes; `/mnt/data/<app>` for bulk media rsynced off ThanhLong).
- `maintainer.json` — `{"maintainer": "Phan Son Long", "donation": "https://github.com/sponsors/gnolnos"}`.
- Categories use exact MOS spellings (e.g. `AI`, `Hosting`).

## License

[MIT](LICENSE). Each template deploys the MIT-licensed project it references.


## Stacks (compose) — từ ChuTuoc

Các stack chuyển từ unRAID ChuTuoc sang MOS, **appdata giữ nguyên `/mnt/appdata/appdata/<tên>`** để khớp dữ liệu cũ khi deploy lại:

| Stack | Dịch vụ | WebUI |
|---|---|---|
| `compose/arr-suite/` | Radarr, Sonarr, Lidarr, Prowlarr, Bazarr, Whisparr + Cleanuparr, NewtArr, Prismarr, Recommendarr, Trawl, MediaMedic, Lingarr, Seerr | `:7878` (Radarr) |
| `compose/auth-stack/` | LLDAP, Authelia, Authelia Admin Control Panel | `:9091` (Authelia) |
| `compose/voice-stack/` | Piper TTS + Wyoming Vietnamese ASR + openWakeWord + 2 FastAPI REST sidecar | `:8090/docs` |
| `compose/music-stack/` | Music Assistant + Bgutil (yt-dlp POT provider) | `:8095` |
| `compose/firecrawl-stack/` | firecrawl Postgres + Redis + RabbitMQ + Playwright | `:15672` |

> **Seerr** trong arr-suite nối **2 networks**: `arr-net` (nói chuyện radarr/sonarr) và `media` (network **external** chung Jellyfin). Tạo `media` một lần trên MOS (bridge) rồi attach Jellyfin vào.
> **Sidecar** (fastapi-vietnamese-asr, piper-fastapi-wrapper) dùng `network_mode: container:` để gắn vòng đời với app mẹ — mẹ tắt là wrapper tắt.
> Jellyfin là template riêng `docker/Jellyfin.json`, mount `/mnt/user/Migration_Zone/media`, join network `media` khi cần cho Seerr.

## Plugins

Feed for **MOS → Plugins → MOS Hub** (not Docker).

| Plugin | Source | Install | Notes |
|--------|--------|---------|-------|
| Custom WebUI CSS | [gnolnos/mos-custom-css](https://github.com/gnolnos/mos-custom-css) | `plugins/custom-css.json` | Global + dark + light CSS sheets injected into every WebUI page, assets served from the flash drive, CSS kept on flash so it survives updates. Ships ported unRAID glass themes (red / purple / blue / green, dark + light). |

Templates live in `plugins/*.json` (same schema as [ich777/mos-templates](https://github.com/ich777/mos-templates)); the `.deb` comes from the plugin repo's GitHub release assets, so a new tag publishes an update without touching this repo.
