<div align="center">

<img src="logo.png" width="112" alt="Alien Signal">

# Alien Signal

**Your Telnyx texts, in a terminal.**
Read what comes in, reply from the right number, move on.

[![Latest release](https://img.shields.io/github/v/release/G33l0/Get-alien-signal?label=latest&color=39ff14&labelColor=070b09)](https://github.com/G33l0/Get-alien-signal/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/G33l0/Get-alien-signal/total?color=00e5ff&labelColor=070b09)](https://github.com/G33l0/Get-alien-signal/releases)
![Systems](https://img.shields.io/badge/runs%20on-Windows%20%7C%20Linux%20%7C%20macOS-00e5ff?labelColor=070b09)
![Price](https://img.shields.io/badge/one%20time-US%2449-39ff14?labelColor=070b09)

**[Download 1.3.1](#download)** · [All versions](#all-versions) · [Get a licence](#get-a-licence) · [Contact](#contact)

<br>

<img src="screenshots/main-menu.png" width="760" alt="Alien Signal main menu">

</div>

---

Alien Signal runs on your own Telnyx account and your own numbers. Texts
land in the inbox as they arrive. Open one, then reply or ignore it. The
reply goes out from the number they texted, and the whole thread stays
together in Conversations.

There's no website to log in to and no monthly fee to me. You pay once,
and your texts stay on your machine.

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
- Several numbers, each with its own owner and inbox
- Search, contacts and conversation export
- Auto-replies with STOP/START opt-outs and daily limits
- Optional free cloud relay, so texts still arrive while it's closed
- API keys typed hidden, never shown in full, never logged

</td>
</tr>
</table>

<sub>Screenshots use sample 555 numbers.</sub>

## Download

**Alien Signal 1.3.1**: Windows · Linux · macOS

| System | Runs on | Download |
|---|---|---|
| **Windows** | Windows 10 and 11, 64-bit | [AlienSignal-1.3.1-windows.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-windows.zip) |
| **Linux** | 64-bit (x86-64) with glibc 2.35 or newer: Ubuntu 22.04+, Debian 12+, Fedora 36+ | [AlienSignal-1.3.1-linux-x64.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-linux-x64.zip) |
| **macOS** | Apple Silicon Macs (M1 and newer) | [AlienSignal-1.3.1-macos-arm64.zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-macos-arm64.zip) |

Always the newest: <https://github.com/G33l0/Get-alien-signal/releases/latest>.
Every version is on the [Releases page](https://github.com/G33l0/Get-alien-signal/releases)
and in [the list below](#all-versions).

Each zip holds the app (`AlienSignal.exe` on Windows, `AlienSignal` on Linux
and macOS), a narrated walkthrough video (about 5 minutes), the licence
agreement and the third-party notices. It's a single file, with nothing to
install.

## Price

### US$49, one time

- One licence for one device
- Every future update included
- No subscription

US$49 pays for Alien Signal only. You bring your own Telnyx account, and
it bills you directly for your numbers, texts and hosted messaging. Cloudflare
(optional) is your own account too.

## Get a licence

1. Download Alien Signal and open it. It shows your **device code**, which
   looks like `AS-7KQ2-MX4P-9TRD-H3WC`.
2. Send me your device code and your email on
   **[TikTok @iamg33lo](https://www.tiktok.com/@iamg33lo)** or
   **[X @ObileyeG](https://x.com/ObileyeG)**.
3. Once you've paid, I'll send you a licence token. Paste it when Alien
   Signal asks for it. It only works on that device.

The app checks once a day that its licence is still valid, and keeps
working offline for up to 30 days.

## Setting it up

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
   Telnyx API key, your messaging profile and your number. After that,
   Alien Signal receives texts on its own.

**You'll need**

- A [Telnyx](https://telnyx.com) account with a number that can send and
  receive SMS. To reply to US numbers, carriers require 10DLC registration,
  which you do in the Telnyx portal.
- An internet connection.
- Optional: a free [Cloudflare](https://cloudflare.com) account, to keep
  receiving while the app is closed.

## Questions

**Can I send bulk texts or message people first?**
No. Alien Signal replies to texts you've received. It doesn't do cold
outreach or mass texting.

**Does my computer need to stay on?**
Only while you want texts to arrive live. With the free cloud relay set up,
texts are held for 7 days and show up next time you open the app.

**Android?**
Not as a download yet. Message me if you'd like to run it in Termux.

**New computer?**
A licence is tied to one device. Message me with your new device code.

## All versions

| Version | Released | Windows | Linux | macOS |
|---|---|---|---|---|
| [1.3.1](https://github.com/G33l0/Get-alien-signal/releases/tag/v1.3.1) | 2026-12-13 | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-windows.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-linux-x64.zip) | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.1/AlienSignal-1.3.1-macos-arm64.zip) |
| [1.3.0](https://github.com/G33l0/Get-alien-signal/releases/tag/v1.3.0) | 2026-12-13 | [zip](https://github.com/G33l0/Get-alien-signal/releases/download/v1.3.0/AlienSignal-1.3.0-windows.zip) | - | - |

Each release lists every zip's SHA-256. To check yours: `Get-FileHash
.\AlienSignal-*.zip` in PowerShell, `sha256sum AlienSignal-*.zip` on Linux,
or `shasum -a 256 AlienSignal-*.zip` on macOS.

## What's new

[CHANGELOG.md](CHANGELOG.md) has the changes in every version.

## Coming soon

- **More than one messaging profile.** Save several Telnyx messaging
  profiles and switch between them.
- **Add a number from files.** Put the number, its LOA and a billing file
  in the app's folder, and Alien Signal uploads them to Telnyx for you. The
  number goes live once Telnyx approves it.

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
<code>LICENSE.txt</code> in the download. Telnyx and Cloudflare are
trademarks of their owners; Alien Signal isn't affiliated with either.</sub>
