# Alien Signal: what's new

Each version is on the Releases page with its download.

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
