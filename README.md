# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v0.2.0 — local-first alpha**

- APK: [origin-agent-v0.2.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.2.0/origin-agent-v0.2.0.apk)
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.2.0/SHA256SUMS.txt)
- Mirror (Appwrite Storage): [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v0.2.0/download?project=6b1d1bf60017dd0ef7d7) — same binary, same SHA-256
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/

Requires Android 8.0 (API 26) or newer. Alpha builds are signed with the
Android debug key so they install directly; store builds will use a protected
release keystore.

## What works in v0.2.0

- Guest Mode: chat, Memory and Spaces with no account and no network.
- Membership: email/password sign-in through the Appwrite Android SDK.
- Local durability with JSON export/import.
- Deterministic on-device interaction shell (not a generative model).

Not included: generative models, Model Hub, planning, skills, MCP/UTCP
execution, automation. See the private repository's `docs/rings.md`.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

License: proprietary. Copyright (c) 2026 OriginLabs. All rights reserved.
