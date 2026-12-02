<div align="center">

<img src="snap/gui/strix.png" alt="Strix logo" width="128" />

# Strix

**Autonomous AI agents that find and validate vulnerabilities in your apps.**

[![strix](https://snapcraft.io/strix/badge.svg)](https://snapcraft.io/strix)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Strix](https://github.com/usestrix/strix), an AI penetration testing tool that scans web applications, APIs, repositories and local code in a Docker sandbox.

</div>

---

## Getting Started

<a href="https://snapcraft.io/strix"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

Local scans need Docker Engine, installed separately and usable by your account, and a language model set up as in the [upstream quick start](https://docs.strix.ai/quickstart).

```bash
sudo snap install strix
sudo snap connect strix:docker
cd ~/projects
strix --target ./my-app
```

The first scan downloads the sandbox image, about 1.5 GB.

## Configure

This snap has no `snap set` options.

| Data | Location |
|---|---|
| Settings and sign-in tokens | `~/snap/strix/current/.strix` |
| Scan results | `strix_runs` in the folder where you start Strix |
| Cloned repositories and staged API specs | `~/snap/strix/common/tmp`, kept until you delete them |

For targets under `/media` or `/mnt`:

```bash
sudo snap connect strix:removable-media
```

## Limitations

- Strix reaches Docker only through `/var/run/docker.sock`. Rootless Docker, Podman and Docker contexts are not supported.
- Targets, spec files and the folder you start Strix from must be in your home directory, outside hidden folders directly under it, or on connected removable media. The snap's `/tmp` is private.
- Repositories are cloned over HTTPS only; `git@` URLs fail because the snap has no SSH client.
- Strix cannot start host programs: MCP servers with the `stdio` transport, clipboard copy in the interactive interface and agent-wallet payments for `strix cloud` do not work.
- The update check is off. Updates come from the Snap Store, and `strix --update` does not update the snap.

## Build

```bash
git clone https://github.com/sidalit/strix-snap.git
cd strix-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/strix-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/usestrix/strix/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/strix-snap/blob/main/LICENSE).
