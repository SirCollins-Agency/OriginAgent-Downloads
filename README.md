# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v0.4.0 — Nexus, premium icons and Ring 3 foundations**

- APK: [origin-agent-v0.4.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.4.0/origin-agent-v0.4.0.apk)
  — 13.6 MB, SHA-256
  `baa9f875aa5eeed88f2c5e6810f7dac6495b45fb7786d2394284e4c9e2988eeb`
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.4.0/SHA256SUMS.txt)
- Mirror (Appwrite Storage): [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v0.4.0/download?project=6b1d1bf60017dd0ef7d7)
  — same binary, same SHA-256
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/

Requires Android 8.0 (API 26) or newer. Alpha builds are signed with the
Android debug key so they install directly; store builds will use a protected
release keystore.

## What works in v0.4.0

- **Origin Design Language 2.0:** Home, Agent, Spaces, Nexus and Library on a
  near-black aurora canvas with layered glass and refined light/dark palettes.
- **One icon grid:** every icon is a 24dp, 1.8dp round-stroke line icon drawn
  from Lucide geometry; the Origin sigil is the only drawn brand mark.
- **Nexus:** a real ecosystem surface with Overview, Continuity and Developer
  tabs — device identity, pairing token, handoff package, agent card and
  JSON-RPC envelope.
- **Ring 3 foundations:** A2A-shaped agent card, JSON-RPC 2.0 `message/send`
  envelope, short-lived pairing tokens, local device registry, and a schema-
  and token-checked cross-device handoff package.
- **Guest Mode:** every local surface works with no account and no network.
- **Agent:** a deterministic on-device responder. `remember <text>` keeps a
  memory and says so honestly; this is not a generative model.
- **Library:** searchable memory, Space filters, and JSON export/import through
  the system file picker.

Not included: relay/live pairing, hosted agent directory, distributable SDK,
certified third-party A2A, generative models, planning, skills, MCP/UTCP
execution and automation. See the private repository's `docs/rings.md` and
`docs/ring3.md`.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

## Previous builds

- [v0.3.1](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.1)
  — auth error dialog, back-to-Home fix (`054b59be…`)
- [v0.3.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.0)
  — ODL redesign, first cut (`f3b1f720…`)
- [v0.2.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.2.0)
  — original local-first alpha (`859605ec…`)

License: proprietary. Copyright (c) 2026 OriginLabs. All rights reserved.
