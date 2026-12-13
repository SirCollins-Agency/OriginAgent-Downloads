# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v0.3.0 — local-first alpha, redesigned**

- APK: [origin-agent-v0.3.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.3.0/origin-agent-v0.3.0.apk)
  — 12.9 MB, SHA-256
  `f3b1f720418d4420e3cd2f5d216ff1b42ee6569ae0698f63036bad4fa5af6366`
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.3.0/SHA256SUMS.txt)
- Mirror (Appwrite Storage): [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v0.3.0/download?project=6b1d1bf60017dd0ef7d7)
  — same binary, same SHA-256
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/

Requires Android 8.0 (API 26) or newer. Alpha builds are signed with the
Android debug key so they install directly; store builds will use a protected
release keystore.

## What works in v0.3.0

- **Origin Design Language interface:** Home, Agent, Spaces, Discovery and
  Library, with a dark aurora palette and a light palette that follows the
  device setting.
- **Guest Mode:** every local surface works with no account and no network.
- **Agent:** a deterministic on-device responder. `remember <text>` keeps a
  memory and says so honestly; this is not a generative model.
- **Library:** searchable memory, Space filters, and JSON export/import through
  the system file picker.
- **Membership:** optional email/password sign-in through the Appwrite Android
  SDK, available from the settings sheet.

Not included: generative models, Model Hub, planning, skills, MCP/UTCP
execution, automation. See the private repository's `docs/rings.md`.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

## Previous builds

- [v0.2.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.2.0)
  — original local-first alpha (`859605ec…`)

License: proprietary. Copyright (c) 2026 OriginLabs. All rights reserved.
