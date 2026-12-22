[![LinuxWeb — A Linux machine that lives in a tab.](docs/spotlight/cover.png)](https://hammadshakeelai.github.io/LinuxWeb/)

![Alpine 3.21 · v86 · Browser systems](docs/spotlight/badges.svg)

# LinuxWeb

Type a command in a real Alpine shell, close the tab, then come back to your files. LinuxWeb runs the guest through v86 and keeps its home directory in browser storage.

**[Boot Alpine](https://hammadshakeelai.github.io/LinuxWeb/)** · [Local setup](#local-setup) · [Architecture](#architecture) · [Full guide](GUIDE.md)

[![The Alpine terminal after startup, with networking offline.](docs/spotlight/preview.png)](https://hammadshakeelai.github.io/LinuxWeb/)

_The Alpine terminal after startup, with networking offline._

## Two kinds of persistence

Create a small file in `/root` and reload. Then use **Save machine** to capture a running session. The home directory preserves files. A machine snapshot also preserves the guest’s running state.

```sh
cat /etc/alpine-release
echo "hello from Alpine" > /root/hello.txt
cat /root/hello.txt
```

> The guest starts offline. A relay is optional and can see forwarded traffic. Use a trusted relay and leave credentials out of shared browser profiles. Clearing site data can remove local saves.

## Local setup

Node 24, Docker and Python 3 with zstandard, plus zstd on Linux or WSL.

```sh
npm install
npm run image
npm run dev
```

<details>
<summary>Run a project check</summary>

```sh
npm test
```

</details>

## Architecture

```mermaid
flowchart LR
    A["Browser terminal"] --> B["v86 emulator"] --> C["Alpine guest"] --> D["Home storage"]
    C -->|Optional| E[Network relay]
    style B fill:#93ffa6,color:#102032,stroke:#516172
```

| Follow the implementation | Source |
|---|---|
| Guest lifecycle | [`src/emulator.ts`](src/emulator.ts) |
| Home persistence | [`src/home.ts`](src/home.ts) |
| Relay connection | [`src/network.ts`](src/network.ts) |

---

[Full technical guide](GUIDE.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
