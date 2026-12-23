<div align="center">

<img src="logo.png" width="112" alt="Alien Signal">

# Alien Signal

**Your business texts and calls, on Windows or in a terminal.**
Telnyx or Bandwidth. Read what comes in, reply from the right number, move on.

[![Latest release](https://img.shields.io/github/v/release/G33l0/Get-alien-signal?label=latest&color=39ff14&labelColor=070b09)](https://github.com/G33l0/Get-alien-signal/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/G33l0/Get-alien-signal/total?color=00e5ff&labelColor=070b09)](https://github.com/G33l0/Get-alien-signal/releases)
![Systems](https://img.shields.io/badge/runs%20on-Windows%20%7C%20Linux%20%7C%20macOS-00e5ff?labelColor=070b09)
![Price](https://img.shields.io/badge/one%20time-US%2449-39ff14?labelColor=070b09)
![README views](https://alien-signal-views.iamg2-career.workers.dev/badge/get-alien-signal.svg)

**[Download](#download)** · [All versions](#all-versions) · [Get a licence](#get-a-licence) · [Contact](#contact)

<br>

<img src="screenshots/main-menu.png" width="760" alt="Alien Signal main menu">

</div>

---

Alien Signal runs on your own Telnyx or Bandwidth account and your own
numbers. Texts land in the inbox as they arrive. Open one, then reply or
ignore it. The reply goes out from the number they texted, through that
number's own provider, and the whole thread stays together in Conversations.

There's no website to log in to and no monthly fee to me. You pay once,
and your texts stay on your machine.

It comes as two apps. Use one or both; one licence covers both on the same
computer.

- **Alien Signal for Windows** (3.1.1): a Windows app with
  messages, calls from your computer, call routing, contacts, reports and
  automations. Buy numbers, set up hosted numbers, follow carrier
  verification and set up your Telnyx or Bandwidth account from the app.
  Installs with a normal installer.
- **Alien Signal Terminal** (2.0.0): the app that runs in a terminal
  window, on Windows, Linux and macOS. It's the one in the screenshots below.

Each app keeps its own messages and settings, so installing one never
changes the other.

## A quick look

<table>
<tr>
<td width="50%"><img src="screenshots/inbox.png" alt="Inbox"><br><sub><b>Inbox.</b> Every number, what's unread, what's waiting for a reply.</sub></td>
<td width="50%"><img src="screenshots/message.png" alt="An opened message"><br><sub><b>Open a text.</b> Reply, ignore, or save the sender as a contact.</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/conversation.png" alt="A conversation"><br><sub><b>Conversations.</b> The full thread, with each reply's delivery status.</sub></td>
<td width="50%" valign="top">

**What it does**

- Receives by itself while open, through a Cloudflare tunnel it starts
  for you (included in the download)
- Telnyx, Bandwidth, or both, each with its own keys and numbers
- Several numbers, each with its own owner and inbox
- New Message: text someone first, one person at a time
- Hosted numbers: check if a landline can get texting, keep its LOA,
  and follow the order
- Optional SMPP, if your provider gives you an account
- Search, contacts and conversation export
- Auto-replies with STOP/START opt-outs and daily limits
- Optional free cloud relay, so texts still arrive while it's closed
- API keys typed hidden, never shown in full, never logged

</td>
</tr>
</table>

<sub>Screenshots use sample 555 numbers.</sub>

## Download

### Alien Signal for Windows 3.1.1

| System | Download |
|---|---|
| Windows 10 (version 1809 or later) and 11, 64-bit | [AlienSignal-Setup-3.1.1.exe](https://github.com/G33l0/Get-alien-signal/releases/download/v3.1.1/AlienSignal-Setup-3.1.1.exe) |

An installer for your Windows account (no administrator rights). It's
signed with a self-signed IAMG2 certificate, so Windows may still say it
doesn't know the publisher. Check the SHA-256 on the release page before you
run it.

### Alien Signal Terminal 2.0.0

| System | Runs on | Download |
|---|---|---|
| **Windows** | Windows 10 and 11, 64-bit | [AlienSignal-2.0.0-windows.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-windows.zip) |
| **Linux** | 64-bit (x86-64) with glibc 2.35 or newer: Ubuntu 22.04+, Debian 12+, Fedora 36+ | [AlienSignal-2.0.0-linux-x64.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-linux-x64.zip) |
| **macOS** | Apple Silicon Macs (M1 and newer) | [AlienSignal-2.0.0-macos-arm64.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-macos-arm64.zip) |

Always the newest: <https://github.com/G33l0/Get-alien-signal/releases/latest>.
Every version is on the [Releases page](https://github.com/G33l0/Get-alien-signal/releases)
and in [the list below](#all-versions).

Each terminal zip holds the app (`AlienSignal.exe` on Windows, `AlienSignal`
on Linux and macOS), a narrated walkthrough video (about 5 minutes), the
licence agreement and the third-party notices. It's a single file, with
nothing to install.

The Windows installer also adds a narrated walkthrough of the Windows app to
the Start menu.

## Price

### US$49, one time

- One licence for one device, for both apps
- Every future update included
- No subscription

US$49 pays for Alien Signal only. You bring your own Telnyx or Bandwidth
account, and it bills you directly for your numbers, texts and hosted
messaging. Cloudflare (optional) is your own account too.

## Get a licence

1. Download Alien Signal and open it. It shows your **device code**, which
   looks like `AS-7KQ2-MX4P-9TRD-H3WC` (in the Windows app, on the
   **Licence** screen).
2. Send me your device code and your email on
   **[TikTok @iamg33lo](https://www.tiktok.com/@iamg33lo)** or
   **[X @ObileyeG](https://x.com/ObileyeG)**.
3. Once you've paid, I'll send you a licence token. Paste it when Alien
   Signal asks for it. It only works on that device, in either app: if the
   terminal app is already activated, the Windows app uses the same licence
   by itself.

The app checks once a day that its licence is still valid, and keeps
working offline for up to 30 days.

## Setting it up

### Alien Signal for Windows

1. Run `AlienSignal-Setup-3.1.1.exe`. If Windows shows "Windows
   protected your PC", click **More info**, then **Run anyway**.
2. Open Alien Signal from the Start menu.
3. On **Licence**, paste your licence token.
4. On **Credentials**, add your Telnyx API key and number, or your
   Bandwidth details. **Telnyx set-up** and **Bandwidth set-up** do the rest
   of the account set-up; adding funds and making API keys stay with your
   provider. If the terminal app is on the same
   computer, Alien Signal offers to copy its keys; the terminal keeps its
   own copy.
5. Watch the walkthrough: **Start > Alien Signal walkthrough**. It shows
   every screen for Telnyx and Bandwidth with sample data, in about 7 minutes.

It needs Windows 10 (version 1809 or later) or 11, 64-bit, and the Microsoft
Edge WebView2 Runtime for calls (already part of Windows 11).

### Alien Signal Terminal

1. Unzip it into a folder of its own.
2. Start it:
   - **Windows:** open `AlienSignal.exe`. If Windows shows "Windows protected
     your PC", click **More info**, then **Run anyway**.
   - **Linux:** in a terminal, in that folder, run `./AlienSignal`.
   - **macOS:** in Terminal, in that folder, run `./AlienSignal`. The first
     time, macOS may block it because it was downloaded. Allow it under
     **System Settings > Privacy & Security > Open Anyway**, or run
     `xattr -d com.apple.quarantine AlienSignal` once.
3. Activate it with your licence token.
4. Watch the walkthrough video. It goes step by step through adding your
   Telnyx API key, your messaging profile and your number. Using Bandwidth?
   Add its API credentials under **Provider Manager** instead. After that,
   Alien Signal receives texts on its own.

**You'll need**

- A [Telnyx](https://telnyx.com) or [Bandwidth](https://bandwidth.com)
  account with a number that can send and receive SMS. For US numbers,
  carriers require 10DLC registration, which you do with your provider.
- An internet connection.
- Optional: a free [Cloudflare](https://cloudflare.com) account, to keep
  receiving while the app is closed.

## Questions

**Can I message people first?**
Yes, one person at a time, from New Message. Only text people who agreed to
hear from you. STOP opt-outs and your daily limits always apply.

**Bulk texts?**
Coming soon: one message to a list of contacts who agreed to hear from you,
with STOP opt-outs and your provider's limits. No cold outreach.

**What's a hosted number?**
A number whose calls stay with its current carrier while texting runs
through Telnyx or Bandwidth. It's not porting: your voice service doesn't
move. Alien Signal checks if a number qualifies, keeps the signed LOA in a
private folder next to the app, and follows the order. In the Windows app,
the **Hosted numbers** screen sends the signed LOA and the last bill to your
provider for you. Your provider decides; nothing is active until they
say so.

**Something not working?**
Calls and call routing in the Windows app, and Bandwidth, are new. If
something doesn't work with your account, message me and I'll sort it out.

**Does my computer need to stay on?**
Only while you want texts to arrive live. The Windows app can stay by the clock
with its window closed, and notifies you of new texts. With the free cloud relay set up,
texts are held for 7 days and show up next time you open the app.

**How do I update the Windows app?**
Press **Check for updates** on the Overview screen, then **Update now**. It
downloads, checks and installs the new version and opens again. (Versions
before 3.1.1 need the installer one last time.)

**Android?**
Not as a download yet. Message me if you'd like to run it in Termux.

**New computer?**
A licence is tied to one device. Message me with your new device code.

## All versions

| Version | Released | Windows app | Windows | Linux | macOS |
|---|---|---|---|---|---|
| [3.1.1](https://github.com/G33l0/Get-alien-signal/releases/tag/v3.1.1) | 2026-12-23 | [installer](https://github.com/G33l0/Get-alien-signal/releases/download/v3.1.1/AlienSignal-Setup-3.1.1.exe) | - | - | - |
| [3.0.1](https://github.com/G33l0/Get-alien-signal/releases/tag/v3.0.1) | 2026-12-21 | [installer](https://github.com/G33l0/Get-alien-signal/releases/download/v3.0.1/AlienSignal-Setup-3.0.1.exe) | - | - | - |
| [3.0.0](https://github.com/G33l0/Get-alien-signal/releases/tag/v3.0.0) | 2026-12-21 | [installer](https://github.com/G33l0/Get-alien-signal/releases/download/v3.0.0/AlienSignal-Setup-3.0.0.exe) | - | - | - |
| [2.0.0](https://github.com/G33l0/Get-alien-signal/releases/tag/v2.0.0) | 2026-12-15 | - | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-windows.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-linux-x64.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v2.0.0/AlienSignal-2.0.0-macos-arm64.zip) |
| [1.3.1](https://github.com/G33l0/Get-alien-signal/releases/tag/v1.3.1) | 2026-12-13 | - | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-windows.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-linux-x64.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-macos-arm64.zip) |
| [1.3.0](https://github.com/G33l0/Get-alien-signal/releases/tag/v1.3.0) | 2026-12-13 | - | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.0/AlienSignal-1.3.0-windows.zip) | - | - |

Each release lists every zip's SHA-256. To check yours: `Get-FileHash
.\AlienSignal-*.zip` in PowerShell, `sha256sum AlienSignal-*.zip` on Linux,
or `shasum -a 256 AlienSignal-*.zip` on macOS.

## What's new

[CHANGELOG.md](CHANGELOG.md) has the changes in every version.

## Coming soon

- **Bulk messaging.** Send one message to a list of contacts who opted in,
  with STOP opt-outs, your daily limits and your provider's rules.
- **AI help in the Windows app.** Call transcripts and summaries, off until
  an admin turns them on and picks the provider.

Licence holders get these free.

## Contact

| | |
|---|---|
| TikTok | [@iamg33lo](https://www.tiktok.com/@iamg33lo) |
| X | [@ObileyeG](https://x.com/ObileyeG) |
| GitHub | [G33l0](https://github.com/G33l0) |

For licences, setup help or bugs, TikTok or X is quickest.

---

<sub>Copyright © 2026 IAMG2. Alien Signal is proprietary software; see
<code>LICENSE.txt</code> in the download. Telnyx, Bandwidth and Cloudflare
are trademarks of their owners; Alien Signal isn't affiliated with any of
them.</sub>

<sub>The views badge counts how often GitHub loads it, not unique visitors.
Nothing about you is stored.</sub>
