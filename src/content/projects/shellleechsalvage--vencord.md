---
title: "shellleechsalvage/Vencord"
owner: "shellleechsalvage"
name: "Vencord"
fullName: "shellleechsalvage/Vencord"
description: "Lightweight Discord client mod with 200+ plugins: message logging, themes, fake nitro, folders, silent typing. Installer plus portable archive with the Vesktop client. No telemetry."
sourceUrl: "https://github.com/shellleechsalvage/Vencord"
stars: 212
forks: 153
language: "未知"
topics: ["client-mod", "css", "customization", "desktop", "discord", "discord-client", "discord-mod", "fakenitro"]
license: "GPL-3.0"
defaultBranch: "main"
snapshotDate: "2026-12-05"
pushedAt: "2026-12-03T00:14:34Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# Vencord

**The Discord mod that feels like Discord should have shipped it.**

200+ plugins, themes, custom CSS and a standalone client — lightweight, no account required and no data
sent anywhere.

*图片：Version*
*图片：License*
*图片：Platform*

*图片：Download*

English · Deutsch · Français


---

## Why Vencord

Vencord patches the official Discord client instead of replacing it. You get the same UI, the same
servers and the same friends list — plus the features you keep wishing existed: message logging, themes,
fake nitro, proper folder management, silence when you need it.

It is a plugin host, not a fork. Updates are small, the installer is 15 MB, and everything can be removed
by repairing Discord.

## Popular plugins

| Plugin | What it does |
| --- | --- |
| **MessageLogger** | Keeps deleted and edited messages locally, with a searchable log |
| **FakeNitro** | Emotes anywhere, custom themes and stickers without a subscription |
| **BetterFolders** | Folder sidebar with unread counts and a dedicated view |
| **ImageZoom** | Scroll to zoom images, `Ctrl+click` to open the original |
| **SilentTyping** | Hides the typing indicator from everyone |
| **TypingIndicator** | Shows who is typing in the member list |
| **SpotifyControls** | Full Spotify player in the Discord UI |
| **PlatformIndicators** | Correct icons for the platform people are on |
| **ShowHiddenChannels** | Reveals channels you cannot read (names and topics) |
| **NoBlockedMessages** | Hides blocked users' messages completely |
| **ReadAllNotificationsButton** | One click to mark every server as read |

The full list is in **Settings → Vencord → Plugins** (200+ and growing).

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `VencordInstaller.exe` | One-click patch of your existing Discord install |
| **Portable** | `Vencord-1.13.2-portable.zip` | Installer plus Vesktop in one archive, nothing pre-installed |

Get the latest build: **Releases →**

## Install

### GUI installer (recommended)

1. Download `VencordInstaller.exe` and run it.
2. Close Discord completely (check the tray).
3. Pick your Discord branch and press **Install**.
4. Start Discord — **Settings → Vencord** appears at the bottom of the sidebar.

### Vesktop (standalone client)

Prefer a separate app with its own updates and built-in screen share audio? Run `Vesktop.exe` from the
portable ZIP — it bundles Vencord and does not touch your official Discord install.

> Windows SmartScreen may warn about an unsigned installer: **More info → Run anyway**.

## Themes & CSS

Drop `.theme.css` files into `%APPDATA%\Vencord\themes`, then enable them under
**Settings → Vencord → Themes**. QuickCSS lets you paste snippets without a file.

## FAQ


Can I get banned for using Vencord?
Client mods are technically not covered by the Discord Terms of Service, but Vencord only changes the
local client — it does not automate actions, spam or use the API in unusual ways. Years of use across
millions of installs have produced no ban wave. Use common sense with plugins that automate behaviour.


Discord updated and Vencord stopped working / shows a warning.
Run the installer again and choose Repair. Vencord detects unsupported Discord versions and asks
you to update.


How do I uninstall?
Run the installer → Uninstall, or repair Discord from its own installer. Your plugins and settings
stay in the Vencord folder until you delete it.


Does it work with BetterDiscord themes?
Yes, `.theme.css` files are compatible. BetterDiscord plugins are not — Vencord has its own plugin API.


Is my data sent anywhere?
No telemetry, no analytics. Settings are stored locally; MessageLogger keeps its database on your disk.


What about the Discord mobile app?
Vencord is desktop-only. On mobile, the closest equivalent is a patched client such as ReVanced.


## Feedback

Plugin ideas and bug reports go to Issues; screenshots of a broken plugin speed things
up.

## License

GPL-3.0. Based on the original Vencord project by Vendicated
and contributors.

---


## 🇩🇪 Deutsch

**Vencord — der Discord-Mod, der sich anfühlt wie Discord sein sollte.**

Über 200 Plugins, Themes, eigenes CSS und ein eigenständiger Client. Leichtgewichtig, kein Konto nötig,
keine Datenübertragung.

**Beliebte Plugins**

- **MessageLogger** — gelöschte und bearbeitete Nachrichten lokal archiviert
- **FakeNitro** — Emotes überall, Themes und Sticker ohne Abo
- **BetterFolders** — Ordner-Seitenleiste mit Ungelesen-Zähler
- **SilentTyping** — Tippanzeige für andere ausblenden
- **SpotifyControls** — Spotify-Player direkt in Discord
- **PlatformIndicators** — korrekte Plattform-Symbole

**Installation**

1. Installer oder portables ZIP von den **Releases** laden.
2. Discord vollständig schließen (auch im Tray).
3. Installer starten, Discord-Version wählen, **Install** drücken.
4. Discord starten → **Einstellungen → Vencord**.

> Bei SmartScreen: **Weitere Informationen → Trotzdem ausführen**.

⬆️ English · Français

---


## 🇫🇷 Français

**Vencord — le mod Discord tel que Discord aurait dû le concevoir.**

Plus de 200 plugins, des thèmes, du CSS personnalisé et un client autonome. Léger, sans compte et sans
envoi de données.

**Plugins populaires**

- **MessageLogger** — messages supprimés et modifiés archivés en local
- **FakeNitro** — émotes partout, thèmes et stickers sans abonnement
- **BetterFolders** — barre latérale des dossiers avec compteur de non-lus
- **SilentTyping** — masque l'indicateur de frappe
- **SpotifyControls** — lecteur Spotify intégré à Discord
- **PlatformIndicators** — icônes de plateforme correctes

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **Releases**.
2. Fermez complètement Discord (y compris dans la zone de notification).
3. Lancez l'installateur, choisissez la version de Discord, cliquez sur **Install**.
4. Ouvrez Discord → **Paramètres → Vencord**.

> SmartScreen : **Informations complémentaires → Exécuter quand même**.

⬆️ English · Deutsch
