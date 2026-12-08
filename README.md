# gramsrv (rs-srv)

> **Research use only.**
> This repository is a personal fork of `gramsrv` kept for protocol research and
> study. It is the starting point of an experimental Rust rewrite. It is not
> production-ready and must not be deployed or used with real users or data.

`gramsrv` is an open-source Telegram-compatible server and MTProto backend
written in Go. It is studied here as a reference implementation of the MTProto
server side: transport, sessions, RPC dispatch, updates, and storage.

[中文 README](README.zh-CN.md)

<details>
<summary>Telegram Desktop and Android compatibility screenshots</summary>

<p align="center">
  <img src="docs/assets/gramsrv-telegram-desktop.png" width="68%" alt="gramsrv running with Telegram Desktop">
  <img src="docs/assets/gramsrv-android.png" width="23%" alt="gramsrv running on Android">
</p>

</details>

## What this fork is for

- Reading and understanding a full open MTProto server implementation.
- Running a local, isolated instance for experimentation.
- Serving as the reference for a Rust rewrite of the server.

Nothing here should be treated as a supported or safe deployment target.

## Quick start with Docker

Install Git and Docker Desktop, switch Docker Desktop to Linux containers,
start it, and run in PowerShell 5.1 or later:

```powershell
git clone --branch main --single-branch https://github.com/mrfelfel/rs-srv.git
Set-Location rs-srv
.\scripts\start-docker.ps1
```

That is all a local first run needs. The script creates the deployment
environment, pulls the ready-to-run images, starts every service in dependency
order, and waits until the stack is ready. No local Go toolchain, PostgreSQL,
Redis, image build, or `docker login` is required.

- The development login code is **`12345`**.
- Zero-argument startup listens only on `127.0.0.1` for a client on the same
  computer.
- The matching [public test key](deploy/docker/assets/test-server-rsa.pub) is
  included for compatible test clients.
- Accounts, database state, media, Redis state, and the RSA identity use Docker
  named volumes and survive container recreation and normal Compose shutdown.
- Run without `-Build` to use the published images; `-Build` is only for local
  source changes. Restart a locally built stack with `-NoPull` (`--no-pull` for
  `start-docker.sh`) so published images never replace it.

If Windows blocks PowerShell scripts, allow them only for the current window
and retry:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\start-docker.ps1
```

For a temporary LAN experiment, replace the example address with the Windows
host's LAN address:

```powershell
.\scripts\start-docker.ps1 `
  -AdvertiseIP 192.168.1.20 `
  -PublicBaseURL http://192.168.1.20:2401 `
  -PublicWebBaseURL http://192.168.1.20:2401 `
  -AllowInsecureDevelopmentAuth
```

On a plain-HTTP LAN address the server logs a warning and disables Star gift
withdrawal links, which are bearer URLs and need HTTPS outside loopback;
everything else works.

Stock Telegram clients require an endpoint and RSA-key patch, so they cannot
connect to a private server as-is. Use a client you patched yourself, or a
compatible test client, and only on an isolated machine or network.

## Backup and restore

`cmd/gramsrv-backup` captures the database, the media and key tree, Redis, and
the configuration as a single verifiable bundle, and restores it on another host:

```bash
./scripts/backup.sh --component all --freeze-units gramsrv.service,gramsrv-admin.service
./bin/gramsrv-backup verify --from gramsrv-backup-20261004
./scripts/restore.sh --from gramsrv-backup-20261004 --dry-run
```

See [docs/backup-restore.md](docs/backup-restore.md) for the migration runbook.

## Architecture

`gramsrv` implements the server side of the protocol so compatible clients can
communicate through infrastructure you control.

- MTProto transport, authentication, encrypted sessions, RPC dispatch, updates,
  and multi-device synchronization.
- A practical feature surface covering chats, channels, media, reactions,
  gifts, bots, calls, and administration.
- Open server code from the protocol edge to business services, storage, and
  realtime media.
- A Go codebase used here as the reference for a Rust rewrite.

The protocol stack is built on the published
[`github.com/iamxvbaba/td`](https://github.com/iamxvbaba/td) module and follows
current Telegram Desktop wire behavior.

```mermaid
%%{init: {"theme":"neutral","flowchart":{"curve":"basis","nodeSpacing":32,"rankSpacing":48}}}%%
flowchart LR
  Clients["Telegram clients<br/>Desktop · Android · iOS · Web"]
  Edge["Edge<br/>MTProto · sessions"]
  Core["Core<br/>business RPCs"]
  Egress["Egress<br/>durable delivery"]
  FileData["FileData<br/>media bytes"]
  SFU["SFU<br/>realtime media"]
  Postgres[("PostgreSQL<br/>state · outbox")]
  Redis[("Redis<br/>location · push · control")]
  Blob[("Blob storage")]

  Clients <-->|MTProto| Edge
  Edge -->|"CoreExec gRPC<br/>TL bytes"| Core
  Core -->|"state + durable events"| Postgres
  Egress -->|"claim · project · ACK"| Postgres
  Egress -->|"bounded delivery"| Redis
  Redis -->|"push / control"| Edge
  Edge -->|"client ACK gRPC"| Egress
  Core -->|coordination| Redis
  Edge -->|FileData gRPC| FileData
  Core -->|FileData gRPC| FileData
  FileData --> Blob
  Core -->|SFU control| SFU
  SFU -->|"registry / ownership"| Redis
  Clients <-->|"voice · video"| SFU
```

Connections stay at the Edge, business execution stays in Core, and reliable
delivery remains durable through Egress.

## What the codebase covers

- Accounts, contacts, profiles, privacy, presence, and multiple sessions.
- Private chats, groups, supergroups, channels, topics, invites, and public
  links.
- Durable updates, dialogs, read state, drafts, reactions, offline recovery,
  and multi-device synchronization.
- Photos, documents, stickers, GIFs, voice messages, previews, uploads, and
  downloads.
- Gifts and Stars, Premium flows, bots and mini apps, Telegram Serverless
  hosting ([docs/serverless.md](docs/serverless.md)), translation, and AI
  compose integrations.
- Private-call signaling, group calls, RTMP live streams, and standalone SFU
  ownership.

Telegram Desktop is the primary compatibility target. Android, iOS, and Web
client paths are also covered. Some advanced features remain
compatibility-first or experimental. Deliberate differences from official
Telegram are listed in [docs/telegram-differences.md](docs/telegram-differences.md).

## Rust rewrite

The goal of this fork is a Rust reimplementation of the server. Until that
rewrite is complete, the Go code is kept as the behavioral reference. Nothing in
the repository should be used as a service in the meantime.

## License and independence

`gramsrv` is released under the [Apache License 2.0](LICENSE). It is independent
and unofficial, and is not affiliated with, endorsed by, or sponsored by
Telegram or its official team.
