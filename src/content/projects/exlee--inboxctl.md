---
title: "exlee/inboxctl"
owner: "exlee"
name: "inboxctl"
fullName: "exlee/inboxctl"
description: "Keyboard-driven email client for macOS. License: MIT-NoClaude"
sourceUrl: "https://github.com/exlee/inboxctl"
stars: 132
forks: 11
language: "Rust"
topics: []
license: "NOASSERTION"
defaultBranch: "master"
snapshotDate: "2026-12-23"
pushedAt: "2026-12-22T13:00:28Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# inboxctl

inboxctl is a keyboard-driven email client for macOS. It syncs IMAP, JMAP, and POP3 accounts into a
local database.

*图片：A list of GitHub messages with shortened subjects and colored run results*

- **Rules** file, tag, flag, and count your mail.
- **Display rules** change how rows look in the message list.
- **Search** runs locally and uses the same language as the rules.
- **Undo** (`u`) also reverts changes on the server.
- **Kakoune** or **Neovim** can run inside the editor pane.
- **AI agents** can read your mail over MCP, but only the mail that you share.

This rule files GitHub notifications and marks them as read:

```
from:notifications@github.com -> file GitHub, mark read
```

You can write replies in Markdown with a live preview:

*图片：A Markdown reply next to its preview*

inboxctl blocks remote images in HTML messages until you load them:

*图片：An HTML invoice with a button that loads images*

## Build

To build and start inboxctl, install Rust and run this command:

```sh
cargo run --release --bin inboxctl
```

## Documentation

- Basics
- Configuration
- Message rules
- Display rules
- Editor
- MCP server

## License

MIT-NoClaude (MITNC-1.0): MIT terms, with no rights for Anthropic.
