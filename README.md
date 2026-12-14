# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v1.1.0 — On-device models, GGUF, background automation and the hosted network**

- APK: [origin-agent-v1.1.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v1.1.0/origin-agent-v1.1.0.apk)
  — 130.1 MB, SHA-256 `76c8c52d7beab181bf768dff28e1bd32fd57b63aeb697126cd6a8ed947b415d7`
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v1.1.0/SHA256SUMS.txt)
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/
- 1.0.0 archive (Appwrite Storage, 22.2 MB):
  [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v1.0.0/download?project=6b1d1bf60017dd0ef7d7)

Requires Android 8.0 (API 26) or newer; **4 GB RAM or more** is the reference
hardware. GGUF models need **Android 9+ on 64-bit ARM** because QVAC's preview
runtime is arm64/API 29; `.litertlm` (LiteRT-LM) and `.task` (MediaPipe) models
run on Android 8 as well. The APK is signed with Origin's protected release
keystore (not the debug key). Because 0.5.0 was debug-signed, upgrading from it
needs a workspace export and a fresh install.

The APK is larger than 1.0.0 because it carries QVAC's arm64 runtime. Native
code is stored compressed in the APK and expands to about 120 MB of app storage
when installed.

## What works in v1.1.0

- **On-device models that really run.** Search the public Hugging Face LiteRT
  and GGUF catalogues, inspect each repository's real files, size, format and
  SHA-256, and pull the file that fits the phone. Six curated models run
  locally: LFM2.5 230M/350M, Qwen3 0.6B, Qwen2.5 0.5B, Qwen3.5 0.8B and
  Qwen2.5 1.5B, from 176 MB upward. Downloads resume from a `.part` file and
  install only after the published SHA-256 matches.
- **Three runtimes, one at a time.** `.litertlm` runs through LiteRT-LM,
  `.task` through MediaPipe and `.gguf` through QVAC's bundled preview runtime
  in its own worker process on Android 9+ arm64. The Models screen marks a GGUF
  file unavailable on other devices instead of starting a download that could
  not run.
- **Documents and Library.** Add **Markdown, plain text and PDF** to the Library
  or a Space. Text is extracted on the device; originals never leave it. PDFs
  are bounded to 40 MB / 200 pages / 120k characters.
- **Hosted directory and live pairing.** The public directory and pairing relay
  run on Appwrite. Pairing codes are stored only as truncated SHA-256 hashes and
  the handoff payload is AES-GCM encrypted with a code-derived key.
- **Background automation.** WorkManager runs enabled automations, posts a
  notification and writes a Library brief. Dedicated **Automation**,
  **Personalisation** and **Explorer** screens join Agent, Spaces, Library and
  Systems.
- **Model Hub, plans, skills, MCP.** Connect any OpenAI-compatible runtime,
  probe its real `/v1/models` list, pick a served model and chat. Plans,
  sub-agents, skills with declared permissions, MCP/UTCP probes and a dynamic
  local directory remain working surfaces.
- **Guest Mode and portability.** Every local surface works with no account and
  no network. One `origin-agent/1.0` snapshot carries memory, files, folders,
  Spaces, conversations, plans, automations and directory entries.

Not included: model weights in the APK, a Play Store listing, or certified
third-party A2A. QVAC is a preview third-party runtime; it has not been
exercised on physical hardware during this build, so per-device GGUF
compatibility still needs validation. The private repository's `docs/rings.md`
and `docs/qvac.md` state the exact split.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

## Previous builds

- [v1.0.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v1.0.0)
  — documents, Library files, Model Hub and local intelligence surfaces
- [v0.5.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.5.0)
  — Explore-first navigation and ring runtime foundations
- [v0.4.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.4.0)
  — Nexus, premium icons and Ring 3 foundations
- [v0.3.1](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.1)
  — auth error dialog, back-to-Home fix
- [v0.3.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.0)
  — ODL redesign, first cut
- [v0.2.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.2.0)
  — original local-first alpha

License: proprietary. Copyright (c) 2026 OriginLabs. All rights reserved.
