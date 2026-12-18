# Lekker Caller â€” Releases

This repository contains **release artifacts only**. The application source code is kept in a private repository (`DalePetzerDev/lekker-caller`).

## Download & install

1. Open the [latest release](../../releases/latest).
2. Download `lekker-caller-<version>.apk` on an **Android 16 or newer** phone.
3. Open the APK and allow installing from this source when Android asks. The current build is `dev.dalepetzer.lekkercaller`.

The app checks this repository automatically for updates (daily, plus a manual check in Settings â†’ App updates). Android shows its own confirmation for every update.

## What is in a release

| Asset | Purpose |
|---|---|
| `lekker-caller-<version>.apk` | Signed APK. Signed with the Lekker Caller release key; verify the SHA-256 shown in the release notes if you like. |
| `update.json` | Machine-readable manifest polled by installed apps: versionCode, versionName, APK URL, SHA-256, size, release notes. |

When feed mirroring is enabled, the prerelease tagged **`feed`** carries `spam-feed.json`, a mirror of the signed spam-detection feed served by the Lekker Caller API. It is signed with Ed25519; the app pins the public key and rejects anything else. The `feed` tag is a prerelease so GitHub's `latest` download always points at the newest app release.

## Security model

- **App updates:** the app verifies the APK's SHA-256, package name, versionCode and signing certificate against the installed app before handing it to Android's installer. An APK signed by any other key is refused. A normal Android app cannot install updates silently.
- **Spam feed:** every feed is signed by the Worker (key id `lc-feed-1`). The public releases repo only mirrors the signed envelope; it cannot add or change entries.
- **No source code here:** only this README and release assets. Source, backend, tests and deployment scripts remain private.

## Data credits

Spam scores combine anonymous reports from Lekker Caller users with public South African sources. Each feed lists its active sources and licenses. Current public source:

- **PetsPlace / aa419.org public scam-number list** (`petsplace.co.za/scam-numbers.htm`) â€” publicly published scam-warning list; credited to PetsPlace and aa419.org.
- **NoCall South Africa open spam list** (`nocall.io/za/spam-numbers`) â€” CC BY 4.0, when configured.

A spam score is a community signal, not a legal accusation. If a number was reported by mistake, use **Not spam** in the app or contact the maintainer through the private source repository.

## Privacy in one paragraph

Call screening happens on the phone. No call audio, SMS, call log or contact names are collected. Community reports send only the phone number, category and a random per-install ID; the server stores only peppered hashes of that ID and your network address. See the app's Settings â†’ Privacy for details.
