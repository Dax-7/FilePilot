<p align="center">
  <img src="assets/filepilot-mark.svg" alt="FilePilot icon" width="112" height="112">
</p>

<h1 align="center">FilePilot</h1>

<p align="center">Move files between machines with a simple CLI or desktop app.</p>

<p align="center">
  <a href="https://github.com/Dax-7/FilePilot/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-2563eb.svg" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Go-1.22%2B-00ADD8.svg?logo=go&logoColor=white" alt="Go 1.22 or newer">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-475569.svg" alt="Windows and Linux">
</p>

FilePilot helps developers move files and directories between workstations, servers, and edge devices. Send from the terminal, automate with JSON output, or use the desktop GUI. Share a one-time FilePilot Session ID with the receiver to connect.

## Get FilePilot

**[Download a release](https://github.com/Dax-7/FilePilot/releases)** · [Read the user guide](docs/release-user-guide.md) · [View release notes](docs/release-notes-v0.1.0.md)

Release packages target Windows amd64 and Linux amd64. Extract the package and launch `filepilot-gui` for the desktop app, or use the CLI from the extracted folder:

```bash
filepilot send ./results
filepilot receive FP-river-copper-lamp-7K2Q9M4XP8
```

The sender displays a Session ID to share with the receiver. Keep the sender open until the transfer finishes. Network restrictions such as VPNs, proxies, or firewalls can affect connections.

## What it does

- Transfers files and directories between machines; directories are packaged automatically.
- Offers both a desktop GUI and a CLI for scripts, servers, and Agent workflows.
- Provides structured output with `--json` and local checks with `filepilot doctor`.
- Redacts Session IDs in saved transfer history.

## Build from source

Requires Go 1.22 or newer. Build the CLI with:

```bash
go build -o bin/filepilot ./cmd/filepilot
```

Source builds need a compatible transfer backend available on `PATH` or configured explicitly. See the [build and backend guide](docs/release-bundled-backend.md) and [GUI build instructions](docs/release-user-guide.md#desktop-gui).

## Documentation

- [User guide](docs/release-user-guide.md) — install, send, receive, and troubleshoot
- [Release notes](docs/release-notes-v0.1.0.md)
- [MVP scope](PRD.md)

## License

FilePilot is licensed under the [MIT License](LICENSE). Bundled third-party components retain their own licenses; see [NOTICE](NOTICE), [third-party notices](THIRD_PARTY_NOTICES.md), and [`licenses/`](licenses/).
