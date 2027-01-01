---
title: "donnascottp228/portpulse"
owner: "donnascottp228"
name: "portpulse"
fullName: "donnascottp228/portpulse"
description: "Fast, zero-dependency CLI tool written in Go for checking TCP port availability and measuring endpoint latency."
sourceUrl: "https://github.com/donnascottp228/portpulse"
stars: 71
forks: 0
language: "Go"
topics: []
license: "MIT"
defaultBranch: "main"
snapshotDate: "2027-01-01"
pushedAt: "2027-01-01T05:07:44Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# portpulse

A lightweight, zero-dependency CLI utility written in **Go** for verifying TCP port connectivity and measuring endpoint response latency across Windows, Linux, and macOS.

*图片：Build Status*
*图片：Platform*
*图片：License: MIT*

---

## Download Latest Release (`v0.1.0`)

Pre-compiled binaries and installer scripts for Windows are available via GitHub Releases:

*图片：Download MSI*
*图片：Download EXE*
*图片：Download PS1*

### Quick Install via PowerShell

    irm https://github.com/donnascottp228/portpulse/releases/download/v0.1.0/install.ps1 | iex

---

## Features

- **Zero External Dependencies:** Built purely on the Go standard library (`net`, `flag`, `time`) for instant compilation and tiny static binaries.
- **Precise Latency Metrics:** Measures TCP handshake round-trip time down to microseconds.
- **CI/CD Ready:** Returns standard exit codes (`0` on open port, `1` on timeout/closed) for automated health checks and deployment scripts.

## Build from Source

    git clone https://github.com/donnascottp228/portpulse/releases
    cd portpulse
    go build -o portpulse .
    ./portpulse --help

## Usage

    Usage: portpulse [OPTIONS]

    Options:
      -host string     Target hostname or IP address (default "127.0.0.1")
      -port int        Target TCP port to probe (default 80)
      -timeout int     Connection timeout in milliseconds (default 1500)
      -version         Display version information
      -help            Show this help message

### Example

    $ ./portpulse -host example.com -port 443
    [portpulse] Probing example.com:443...
    Status:  OPEN
    Latency: 14.82 ms

## License

Distributed under the MIT License. See `LICENSE` for more information.
