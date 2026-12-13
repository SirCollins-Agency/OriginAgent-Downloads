# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v0.5.0 — Explore-first navigation and ring runtime foundations**

- APK: [origin-agent-v0.5.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.5.0/origin-agent-v0.5.0.apk)
  — 13.6 MB, SHA-256 `920f61d84c68f0391af6afc49cea7b7ce21adf89f9223748f395234001bbe215`
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v0.5.0/SHA256SUMS.txt)
- Mirror (Appwrite Storage): [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v0.5.0/download?project=6b1d1bf60017dd0ef7d7)
  — same binary, same SHA-256
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/

Requires Android 8.0 (API 26) or newer. Alpha builds are signed with the
Android debug key so they install directly; store builds will use a protected
release keystore.

## What works in v0.5.0

- **One front door:** Home now shows exactly one action, **Explore**. Agent,
  Spaces, Nexus and Library live behind it, and the dock is Home · Explore.
- **Explore hub:** a featured Agent card, the three workspace rooms and settings
  in one deliberate place.
- **Intelligence runtime:** a provider-neutral Model Hub, a QVAC HTTP adapter
  with an honest health probe and deterministic fallback, explainable memory
  ranking, personalisation and folder/library item models.
- **Autonomy runtime:** a planner with visible steps, a skill registry with
  permissions, persisted automations, subagent roles and the four-ring catalogue.
- **Ecosystem runtime:** an MCP/UTCP registry with a real JSON-RPC 2.0 probe, a
  local agent directory, a bring-your-own relay profile and structural
  conformance checks.
- **Nexus:** device identity, pairing token, checked handoff, agent card and
  JSON-RPC envelope continue to work offline.
- **Guest Mode:** every local surface works with no account and no network.
- **Agent:** a deterministic on-device responder. `remember <text>` keeps a
  memory and says so honestly; this is not a bundled generative model.
- **Library:** searchable memory, Space filters, and JSON export/import through
  the system file picker. Snapshot schema is now `origin-agent/0.5`.

Not included: a hosted relay, live pairing, a certified third-party A2A peer, a
bundled model, background automation execution, or dedicated screens for every
new runtime foundation. The private repository's `docs/rings.md` and
`docs/qvac.md` state the exact split.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

## Previous builds

- [v0.4.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.4.0)
  — Nexus, premium icons and Ring 3 foundations
- [v0.3.1](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.1)
  — auth error dialog, back-to-Home fix
- [v0.3.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.3.0)
  — ODL redesign, first cut
- [v0.2.0](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/tag/v0.2.0)
  — original local-first alpha

License: proprietary. Copyright (c) 2026 OriginLabs. All rights reserved.
