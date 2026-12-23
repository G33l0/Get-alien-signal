# Alien Signal: what's new

Each version is on the Releases page with its download.

## 3.1.1 (2026-12-22)

Alien Signal for Windows only; Alien Signal Terminal stays at 2.0.0.

- **Updates inside the app.** Check for updates now downloads the new
  version, checks that it is genuine, installs it and opens the app again.
  You run the installer yourself one last time, for this version.
- **Bandwidth on its own.** Text, receive, buy and host numbers with only a
  Bandwidth account. **Find my IDs** reads the application, sub-account and
  location IDs from your account.
- **Receiving with nothing else to install.** Cloudflare's tunnel program now
  comes with the app. Receiving turns on with one switch.
- **Texts while the window is closed.** Choose to keep the app running by the
  clock, and get a Windows notification for each new text.
- **Your numbers appear by themselves** from your provider account.
- **Calls with Bandwidth**, one at a time, once Bandwidth support has turned
  on BRTC (a beta service) for your account.
- **Bandwidth's charge reports** on the Reports screen.
- **Help is now a full manual**, with an index, links, steps for buying and
  hosting numbers, and a search that suggests answers as you type.
- **Bug fixes** in every part of the app.

The Bandwidth parts were built from Bandwidth's documentation and tested
against sample replies, not on a live account yet.

## 3.0.1 (2026-12-21)

Alien Signal for Windows only; Alien Signal Terminal stays at 2.0.0.

- **Fixes.** The app now starts its engine before the window opens, so it
  no longer shows "Core offline", and every menu item opens the right screen
  without freezing. The menu is on the left.
- **Notifications.** One bell at the top with a count, in place of the
  status labels. Each notice has a link to the screen that deals with it.
- **Buy numbers** at Telnyx (with the price before you buy) or Bandwidth,
  then add them to the app in one click. **Numbers** can now be added,
  named, marked active and removed in the app.
- **Hosted numbers.** Check a number, attach the signed LOA and the last
  bill, and send them to Telnyx or Bandwidth from the app.
- **Verification.** Your 10DLC brands, campaigns and numbers, and toll-free
  verification, with the request form sent from the app.
- **Telnyx set-up and Bandwidth set-up.** Messaging profiles, which profile
  each number uses, the voice set-up for calls, Bandwidth's numbers and
  event subscriptions, and account events. Every change is confirmed first.
- **Missed calls in red**, in the call history, the menu and the bell.
- **The app's logo** behind every screen and in a start-up animation while
  the engine starts, and times and states in plain words.
- **A narrated walkthrough** of every screen, in the Start menu.

The new provider screens were built from Telnyx's and Bandwidth's
documentation and tested against sample replies, not on a live account yet.

## 3.0.0 (2026-12-21)

- **Alien Signal for Windows.** A Windows app, with a normal installer:
  messages with pictures, calls from your computer through Telnyx, call
  routing (ring groups, queues, opening hours, recording after a notice),
  contacts with import and duplicates, reports from your own records and
  Telnyx usage, and automations on missed calls, failed texts and keywords.
- **Two apps, one licence.** The terminal app is now called Alien Signal
  Terminal and stays at 2.0.0. Each app keeps its own messages and settings;
  a licence works for both on the same computer.
- **Check for updates** in the Windows app, only when you ask. Nothing is
  downloaded by itself.
- **Coming:** AI call transcripts and summaries, off until an admin turns
  them on and picks the provider.

The Windows app's calls, routing and shared organisations were built from
Telnyx's documentation and haven't been tried on live calls yet.

## 2.0.0 (2026-12-15)

- **Bandwidth.** Use Telnyx, Bandwidth or both. Each keeps its own keys,
  numbers and webhooks, and every text goes out through the provider of the
  number it's sent from. With both set up, you pick one at start and can
  switch safely later from Provider Manager.
- **New Message.** Text someone first, one person at a time, from any of
  your Active numbers. STOP opt-outs and your daily limits apply. No bulk
  sending.
- **Eligibility Checker.** Check up to 500 numbers for hosted messaging with
  Telnyx's and Bandwidth's own checks. Paste them or load a CSV or TXT file,
  compare both providers, export the results and look back at past checks.
- **Hosted Numbers.** Follow a number from its first check to active
  texting. Keep the signed LOA and a bill in a private folder next to the
  app, create the order at your provider and refresh its status. Nothing is
  marked Active until your provider confirms it.
- **SMPP, if you have it.** Add an SMPP account from your provider and
  choose REST or SMPP for each new message, with delivery receipts.
- **About** shows the version, your licence and how to reach me.
- The README has a view counter that runs on my own Cloudflare account and
  stores nothing about you.

Bandwidth and SMPP were built from the providers' documentation and tested
against recorded replies and a test SMPP server, not a live account yet.
Telnyx is tested live, and nothing changes for Telnyx users who don't set
up Bandwidth.

## 1.3.1 (2026-12-13)

- Now on Linux (64-bit) and macOS (Apple Silicon), as well as Windows.
- The health check no longer says parts of the app are missing when they
  are built in.

## 1.3.0 (2026-12-13)

The first public release.

- Text messages in your terminal, on your own Telnyx numbers. Messages
  arrive in the Inbox as they come in, and you open each one to reply or
  ignore it. Replies go from the number the person texted.
- Receives by itself while the app is open, through a free Cloudflare tunnel
  that it starts for you (included). An optional free cloud relay on your own
  Cloudflare account keeps receiving while the app is closed.
- Conversations, message search, contacts, automatic replies with STOP and
  START opt-outs and daily limits, colour themes and preferences.
- Your API key and tokens are typed hidden, never shown in full and never
  written to logs. Incoming messages are accepted only with a valid Telnyx
  signature.
- One licence per device, activated once with a licence token.
- Includes a narrated walkthrough video.
