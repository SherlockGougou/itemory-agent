# Days Past Private Cloud

**English** | [简体中文](README.zh-CN.md)

> **Online install / upgrade:** in your NAS SSH terminal, run `curl -fsSL https://itemory.gouqinglin.com/install.sh | bash`. Requires Bash, Python 3.9+ and Docker Compose V2. New photo mounts are read-only; upgrades preserve configuration and pairing. See [online installation](docs/online-install.md).

All supported systems default to the public Tencent Cloud registry. GHCR remains available overseas; [OSS offline bundles](docs/oss-distribution.md) cover restricted networks. End users need no registry account.

[![ci](https://github.com/SherlockGougou/itemory-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/SherlockGougou/itemory-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Days Past Private Cloud is an optional self-hosted service for the **Days Past** photo app on iPhone. You run it on your own private cloud device, NAS, or any computer with Docker. It indexes the photos and videos in the folders you choose, prepares thumbnails ahead of time, and serves them to the app over your home network.

Your photos never leave your NAS, and there is no cloud account involved. The agent treats your photo
folders as read-only by default: it indexes them and never changes them unless you enable deleting
(see [Deleting photos](docs/configuration.md#deleting-photos)).

> [!TIP]
> **Let an AI agent deploy it for you.** If you use an AI agent that can run commands on your NAS (for example over SSH), copy our ready-made prompt, fill in a few details and send it. The agent checks your NAS, writes the compose file, starts the container and verifies it, while leaving your photos untouched and never asking for your passwords.
>
> **[→ Get the AI deployment prompt](docs/deploy-with-ai-agent.md)**

## Do I need it?

The Days Past app can already read a NAS directly through a shared folder (SMB or WebDAV). The agent is worth installing when that feels slow.

| | Shared folder (SMB / WebDAV) | Days Past Private Cloud |
| --- | --- | --- |
| Setup | Nothing to install on the NAS | Run one Docker container |
| Browsing speed | The app has to fetch and scan files itself | Index and thumbnails are prepared on the NAS in advance |
| Capture date, location, Live Photos, RAW previews | Read by the app file by file | Read once on the NAS and cached |
| Good for | Small libraries, quick try-out | Large libraries, many videos, slower Wi-Fi |

## What you need

- A NAS or computer that can run **Docker containers with Docker Compose**. This covers Synology (Container Manager), QNAP (Container Station), TrueNAS SCALE, Unraid, fnOS, OpenMediaVault and most Linux machines. Both `amd64` (Intel/AMD) and `arm64` (ARM) are supported.
- The folder where your photos and videos are stored on that NAS.
- An iPhone with the Days Past app. Private cloud data sources are part of Days Past Pro and are included in the free trial.
- The iPhone and the NAS on the same network (usually the same Wi-Fi).

## Quick start

1. **Create the container** from the ready-made template for your NAS in [`deploy/compose/`](deploy/compose), after changing the photo folder path.
2. **Open the web console** at `http://<your-NAS-IP>:8787` and create an administrator account.
3. **Pair your iPhone**: in the console open *Pairing & devices* → *Start pairing*, then in the app go to *Data Sources* → *Days Past Private Cloud* → *Scan QR code*.
4. **Choose folders**: in the app open *Days Past Private Cloud Settings* → *Libraries* → *Add Folder*, then save. The first scan starts right away.

Never used Docker on your NAS before? Follow the [installation guide](docs/installation.md). It walks through every step, including how to find your folder paths.

Prefer to hand the setup to an AI agent? See [Deploy with an AI agent](docs/deploy-with-ai-agent.md).

## Documentation

| Guide | What it covers |
| --- | --- |
| [Installation](docs/installation.md) | Step-by-step setup for each NAS, pairing, choosing folders |
| [Deploy with an AI agent](docs/deploy-with-ai-agent.md) | A prompt to copy into your AI agent so it installs the agent for you |
| [Configuration](docs/configuration.md) | Template options, memory and CPU limits, performance presets, deleting photos, HTTPS |
| [Upgrading and backup](docs/upgrading.md) | Updating, backing up, rolling back, uninstalling |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and how to fix them |
| [Security policy](SECURITY.md) | How access works, how to report a vulnerability |
| [Contributing](CONTRIBUTING.md) | Building from source, running tests, releasing |

## How it works

```mermaid
flowchart LR
  Photos["Photo folders on your NAS<br/>(read-only by default)"] --> Agent["Days Past Private Cloud container<br/>index · thumbnails · API"]
  Agent --> Data[("Data folder<br/>index, settings, cache")]
  Agent -- "HTTP API on port 8787" --> App["Days Past app on iPhone"]
  Admin["You, in a web browser"] -- "web console" --> Agent
```

- The agent scans the folders you picked, reads capture time, GPS, video length and dimensions, Live Photo pairs and RAW previews, and stores the results in a small SQLite database in its data folder.
- It rescans every night (03:00 by default) and only re-reads files that changed.
- It never writes to your photo folders on its own. Deleting a photo from the app is the only write, it is off by default, and it only works when you have enabled it **and** mounted the folder writable. See [Deleting photos](docs/configuration.md#deleting-photos).
- After each scan it prepares thumbnails in the background, newest photos first, so the app doesn't have to wait for the NAS to decode a photo while you browse.
- The iPhone gets its own access token when you scan the pairing QR code. The administrator password is only used in the web console and is never shared with the app.

## License

[MIT](LICENSE)
