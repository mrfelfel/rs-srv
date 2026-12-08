# gramsrv（rs-srv）

> **仅供研究使用。**
> 本仓库是 `gramsrv` 的个人 fork，用于协议研究与学习，也是实验性 Rust 重写的起点。
> 它尚未达到生产可用状态，禁止部署，也不要用于真实用户或真实数据。

`gramsrv` 是一个用 Go 编写的开源 Telegram 兼容服务器和 MTProto 后端。
本仓库把它作为 MTProto 服务端实现的参考：传输、会话、RPC 调度、updates 与存储。

[English README](README.md)

<details>
<summary>Telegram Desktop 与 Android 兼容客户端截图</summary>

<p align="center">
  <img src="docs/assets/gramsrv-telegram-desktop.png" width="68%" alt="Telegram Desktop 正在连接 gramsrv">
  <img src="docs/assets/gramsrv-android.png" width="23%" alt="Android 客户端正在连接 gramsrv">
</p>

</details>

## 本 fork 的用途

- 阅读和理解一个完整的开源 MTProto 服务端实现。
- 在本地隔离环境中运行实例做实验。
- 作为服务端 Rust 重写的参考。

本仓库中的任何内容都不应被视为受支持或安全的部署目标。

## Docker 一键体验

先安装 Git 和 Docker Desktop，把 Docker Desktop 切换到 Linux containers 并启动，
然后在 PowerShell 5.1 或更高版本中执行：

```powershell
git clone --branch main --single-branch https://github.com/mrfelfel/rs-srv.git
Set-Location rs-srv
.\scripts\start-docker.ps1
```

本机首次体验只需要这些命令。脚本会自动生成部署环境，拉取现成镜像，按照依赖顺序
启动全部服务并等待就绪。用户不需要安装 Go、PostgreSQL 或 Redis，也不需要本地构建
镜像或执行 `docker login`。

- 开发环境登录验证码固定为 **`12345`**。
- 零参数启动默认只监听 `127.0.0.1`，供同一台电脑上的客户端体验。
- 仓库提供客户端使用的匹配[公开测试公钥](deploy/docker/assets/test-server-rsa.pub)。
- 账号、数据库、媒体、Redis 状态和 RSA 身份保存在 Docker named volumes 中，重建
  容器或正常执行 Compose 停止后仍会保留。
- 不带 `-Build` 会直接使用发布镜像；`-Build` 仅用于验证本地源码修改。重启本地构建的
  镜像时加 `-NoPull`（`start-docker.sh` 为 `--no-pull`），避免被发布镜像覆盖。

如果 Windows 提示禁止运行 PowerShell 脚本，只为当前 PowerShell 窗口临时放行后重试：

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\start-docker.ps1
```

局域网临时实验时，把示例地址替换为 Windows 宿主机的局域网地址：

```powershell
.\scripts\start-docker.ps1 `
  -AdvertiseIP 192.168.1.20 `
  -PublicBaseURL http://192.168.1.20:2401 `
  -PublicWebBaseURL http://192.168.1.20:2401 `
  -AllowInsecureDevelopmentAuth
```

局域网明文 HTTP 地址下，服务会记录一条警告并关闭 Star 礼物提现链接（提现 URL 是
bearer 链接，loopback 之外只允许 HTTPS），其余功能照常可用。

官方 Telegram 客户端信任 Telegram 生产环境的 DC 列表和 RSA keys，因此不能直接连接
私有服务器。只能使用自行修改过 endpoint 和 key 的客户端，并且只在隔离的机器或网络中
使用。

## 备份与恢复

`cmd/gramsrv-backup` 把数据库、媒体与密钥目录、Redis 和配置打包成可校验的单一备份，
并可在另一台主机上恢复：

```bash
./scripts/backup.sh --component all --freeze-units gramsrv.service,gramsrv-admin.service
./bin/gramsrv-backup verify --from gramsrv-backup-20261004
./scripts/restore.sh --from gramsrv-backup-20261004 --dry-run
```

迁移说明见 [docs/backup-restore.md](docs/backup-restore.md)（英文）。

## 架构

`gramsrv` 实现的是服务器协议，让兼容客户端能够通过你掌控的基础设施进行通信。

- 完整的 MTProto transport、认证、加密 session、RPC 调度、updates 和多端同步。
- 覆盖聊天、频道、媒体、reactions、gifts、bots、通话和管理功能的实用能力集。
- 从协议接入、业务服务到存储和实时媒体，服务器代码全部开放。
- 这里的 Go 代码库作为 Rust 重写的参考实现。

协议栈基于已发布的
[`github.com/iamxvbaba/td`](https://github.com/iamxvbaba/td) module，
并持续跟进 Telegram Desktop 的真实 wire 行为。

```mermaid
%%{init: {"theme":"neutral","flowchart":{"curve":"basis","nodeSpacing":32,"rankSpacing":48}}}%%
flowchart LR
  Clients["Telegram 客户端<br/>Desktop · Android · iOS · Web"]
  Edge["Edge<br/>MTProto · sessions"]
  Core["Core<br/>业务 RPC"]
  Egress["Egress<br/>可靠投递"]
  FileData["FileData<br/>媒体字节"]
  SFU["SFU<br/>实时媒体"]
  Postgres[("PostgreSQL<br/>业务状态 · outbox")]
  Redis[("Redis<br/>位置 · 推送 · 控制")]
  Blob[("Blob 存储")]

  Clients <-->|MTProto| Edge
  Edge -->|"CoreExec gRPC<br/>TL bytes"| Core
  Core -->|"业务状态 + 持久事件"| Postgres
  Egress -->|"领取 · 投影 · ACK"| Postgres
  Egress -->|"有界投递"| Redis
  Redis -->|"推送 / 控制"| Edge
  Edge -->|"客户端 ACK gRPC"| Egress
  Core -->|协调| Redis
  Edge -->|FileData gRPC| FileData
  Core -->|FileData gRPC| FileData
  FileData --> Blob
  Core -->|SFU 控制| SFU
  SFU -->|"注册 / 所有权"| Redis
  Clients <-->|"语音 · 视频"| SFU
```

长连接留在 Edge，业务执行留在 Core，可靠更新则通过 Egress 持久化投递。

## 代码覆盖范围

- 账号、联系人、用户资料、隐私、在线状态和多会话。
- 私聊、群组、超级群、频道、话题、邀请链接和公开链接。
- Durable updates、dialogs、已读状态、草稿、reactions、离线恢复和多端同步。
- 照片、文档、stickers、GIF、语音消息、网页预览、上传和下载。
- Gifts、Stars、Premium、bots、mini apps、Telegram Serverless 托管
  （[docs/serverless.md](docs/serverless.md)）、翻译和 AI 输入辅助。
- 私聊通话信令、群通话、RTMP 直播和独立 SFU 媒体面。

Telegram Desktop 是第一兼容目标，Android、iOS 和 Web 路径也在持续覆盖。
部分高级功能仍以兼容性验证或实验为主。与官方 Telegram 有意不同的行为列在
[docs/telegram-differences.md](docs/telegram-differences.md)（英文）。

## Rust 重写

本 fork 的目标是用 Rust 重新实现服务端。在重写完成之前，Go 代码作为行为参考保留。
在此之前，仓库中的任何内容都不应作为服务使用。

## 授权与独立性

`gramsrv` 使用 [Apache License 2.0](LICENSE) 发布。本项目是独立的非官方项目，
与 Telegram 官方及其团队没有关联，也未获得其背书或赞助。
