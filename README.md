<p align="center">
  <a href="https://lumoauth.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://docs.lumoauth.dev/img/lumoauth-logo-horizontal-reversed.svg">
      <img src="https://docs.lumoauth.dev/img/lumoauth-logo-horizontal.svg" alt="LumoAuth" width="170">
    </picture>
  </a>
</p>

<h1 align="center">Lumo Tether</h1>

<p align="center">
  See what AI coding agents do on your developers' computers,<br>
  and block the actions that your rules do not allow.
</p>

<p align="center">
  <a href="https://github.com/LumoAuth/tether-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/LumoAuth/tether-releases?label=latest&color=0a0a0b"></a>
  <img alt="macOS, Linux and Windows" src="https://img.shields.io/badge/macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-3a3a40">
</p>

<p align="center">
  <a href="https://github.com/LumoAuth/tether-releases/releases/latest"><b>Download</b></a> ·
  <a href="https://docs.lumoauth.dev/agents/lumo-tether/">Documentation</a> ·
  <a href="https://docs.lumoauth.dev/api-reference/lumo-tether/">API</a> ·
  <a href="https://lumoauth.dev/pricing/">Pricing</a> ·
  <a href="https://lumoauth.dev/legal/lumo-tether-privacy-policy/">Privacy policy</a>
</p>

---

This repository holds the downloads of Lumo Tether. The source code and the issues are not here.

## What it is

Lumo Tether is part of [LumoAuth](https://lumoauth.dev). It records what AI coding agents do on a developer's computer, and it blocks the actions that your organization's rules do not allow. It works with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Windsurf, Devin and Kiro.

A release has two programs:

| Program | What it does |
|---|---|
| **`lumo-tether`**, the agent | The coding tools run it each time that a coding agent acts. It checks the action against your rules, records it, and sends the records to your organization. |
| **Lumo Tether**, the desktop app | It connects the computer when the developer signs in, and it stays in the system tray. It shows the rules, and what they blocked or allowed on this computer. `lumo-tether` is inside. |

How the parts work together:

1. An administrator writes the rules and chooses what is recorded. Both are in the LumoAuth portal, under **AI Agents → Coding agents**.
2. Each computer is enrolled in the organization, and its coding tools are connected to `lumo-tether`.
3. Before a coding agent acts, `lumo-tether` checks the action against the rules on the computer. A blocked action does not run.
4. The records go to your organization, where administrators read and search them. Secrets such as API keys are removed on the computer before anything is stored or sent.

You need a LumoAuth organization with the Lumo Tether add-on, which is sold per device.

## Downloads

Each [release](https://github.com/LumoAuth/tether-releases/releases) has these files. `<version>` is the number of the release, for example `1.0.3`.

| System | Agent | Desktop app |
|---|---|---|
| Linux, x86-64 | `lumo-tether_<version>_linux_amd64.tar.gz` | `lumo-tether-desktop_<version>_linux_amd64.deb`<br>`lumo-tether-desktop_<version>_linux_amd64.tar.gz` |
| Linux, ARM64 | `lumo-tether_<version>_linux_arm64.tar.gz` | — |
| macOS, Apple silicon | `lumo-tether_<version>_darwin_arm64.tar.gz` | — |
| macOS, Intel | `lumo-tether_<version>_darwin_amd64.tar.gz` | — |
| Windows, x64 | `lumo-tether_<version>_windows_amd64.zip` | — |

- `checksums.txt` lists the SHA-256 of every file.
- Each agent archive holds `lumo-tether` (`lumo-tether.exe` on Windows), `VERSION` and `LICENSE-NOTICE.txt`. The Linux builds are static.
- A release can also have `lumo-tether_<version>_windows_arm64.zip`, and a signed installer of the desktop app for Windows: `lumo-tether-desktop_<version>_windows_amd64-setup.exe`. The release page lists the files that it has.
- Where the table shows no desktop app, use the agent. It applies the same rules and makes the same records.

## Install

### Many computers, as an administrator

1. In the LumoAuth portal, open **AI Agents → Coding agents → Enrollment**.
2. Create an enrollment token, and copy the install script for macOS, Windows or Linux.
3. Run the script once on each computer as root, SYSTEM or an administrator. A device management tool such as Jamf Pro, Kandji, Intune or Ansible can run it.

The script downloads the latest release from this repository and checks it against `checksums.txt`. It then enrolls the computer, connects the coding tools, and adds a scheduled job that sends the records every 5 minutes. A second run updates Lumo Tether and keeps the enrollment.

### Your own computer, with the desktop app

For Debian and Ubuntu:

```sh
R=https://github.com/LumoAuth/tether-releases/releases
V=$(curl -fsSLo /dev/null -w '%{url_effective}' $R/latest); V=${V##*/v}
curl -fsSLO $R/download/v$V/lumo-tether-desktop_${V}_linux_amd64.deb
curl -fsSLO $R/download/v$V/checksums.txt
sha256sum --ignore-missing -c checksums.txt
sudo apt install ./lumo-tether-desktop_${V}_linux_amd64.deb
```

Open **Lumo Tether**, enter your organization's address, and sign in through the browser. Your role in the organization needs the permission `tether.enroll`. The app then connects the coding tools that it finds on the computer, and it sends the records without further steps.

On another Linux distribution, use the `.tar.gz`. It holds the same two programs as plain files, in `bin/` and `share/`. The app needs WebKitGTK 4.1, GTK 3 and the Ayatana AppIndicator library.

### Your own computer, with the agent

On macOS and Linux:

```sh
R=https://github.com/LumoAuth/tether-releases/releases
V=$(curl -fsSLo /dev/null -w '%{url_effective}' $R/latest); V=${V##*/v}
OS=$(uname -s | tr A-Z a-z)
case "$(uname -m)" in x86_64) ARCH=amd64 ;; *) ARCH=arm64 ;; esac
F=lumo-tether_${V}_${OS}_${ARCH}
curl -fsSLO $R/download/v$V/$F.tar.gz
curl -fsSLO $R/download/v$V/checksums.txt
grep " $F.tar.gz\$" checksums.txt | shasum -a 256 -c -
tar -xzf $F.tar.gz
sudo mkdir -p /usr/local/bin
sudo install -m 0755 $F/lumo-tether /usr/local/bin/lumo-tether
```

The check must print `OK`. On a Linux system without `shasum`, use `sha256sum -c -` in its place.

The macOS builds are not notarized yet. Download them with `curl` as shown, because macOS can block a copy that a browser downloaded.

On Windows, in PowerShell:

```powershell
$R = 'https://github.com/LumoAuth/tether-releases/releases'
$V = [Net.WebRequest]::Create("$R/latest").GetResponse().ResponseUri.AbsolutePath -replace '^.*/v', ''
$F = "lumo-tether_${V}_windows_amd64"
Invoke-WebRequest -UseBasicParsing "$R/download/v$V/$F.zip" -OutFile "$F.zip"
Invoke-WebRequest -UseBasicParsing "$R/download/v$V/checksums.txt" -OutFile checksums.txt
(Get-FileHash "$F.zip").Hash -eq ((Select-String " $F.zip" checksums.txt).Line -split ' ')[0]
Expand-Archive "$F.zip" -DestinationPath .
```

The check must print `True`. Then move `lumo-tether.exe` to a folder where it can stay, and add that folder to your `PATH`.

Then connect the computer. Replace the address with the address of your organization:

```sh
lumo-tether enroll --url https://app.lumoauth.dev/orgs/acme-corp
lumo-tether install-hooks
lumo-tether sync
```

- `enroll` prints an address and a code, and you sign in through the browser. Your role needs the permission `tether.enroll`.
- `install-hooks` connects the coding tools that it finds. The hooks run `lumo-tether` by its path, so leave the program where it is.
- `sync` fetches the rules and sends the records. Without the desktop app, nothing runs it for you. Add it to cron, launchd or Task Scheduler, for example every 5 minutes.

## Commands

| Command | What it does |
|---|---|
| `lumo-tether enroll --url <organization>` | Connects the computer to your organization. With `--token`, it uses an enrollment token and nobody signs in |
| `lumo-tether login` | Links your OS account to you on a computer that is already enrolled |
| `lumo-tether install-hooks` | Connects the coding tools to Lumo Tether. `--dry-run` shows the changes without making them |
| `lumo-tether uninstall-hooks` | Removes those connections |
| `lumo-tether doctor` | Shows, for each coding tool, whether it is found and connected |
| `lumo-tether sync` | Fetches the rules, sends the records and reports the health of the device |
| `lumo-tether status` | Shows what is recorded on this computer, the number of rules and the records that are not sent yet |
| `lumo-tether version` | Prints the version |

`lumo-tether help` prints every option.

## Update and remove

To update, install the new release over the old one. The enrollment and the connected tools stay. On a computer that an administrator set up, run the install script again.

To remove Lumo Tether, run `lumo-tether uninstall-hooks` first, so that the coding tools no longer call the program. Then run `sudo apt remove lumo-tether`, or delete the program. A personal install keeps its files in `~/.lumoauth/tether`. The computer keeps its seat until an administrator revokes it on the **Devices** tab.

## Release notes and help

- Each [release page](https://github.com/LumoAuth/tether-releases/releases) has the notes of that version.
- The [documentation](https://docs.lumoauth.dev/agents/lumo-tether/) covers enrollment, rules, the collection policy and permissions.
- The [privacy policy](https://lumoauth.dev/legal/lumo-tether-privacy-policy/) lists what the two programs record, what stays on the computer and what leaves it.
- Lumo Tether is proprietary software. Your LumoAuth agreement governs its use.
