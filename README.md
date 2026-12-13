# Origin Agent — Downloads

Public download mirror for **Origin Agent**, the Android app. The source
repository is private; this repository exists only to distribute signed builds.

## Latest

**v1.0.0 — Stable local-first workspace and intelligence systems**

- APK: [origin-agent-v1.0.0.apk](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v1.0.0/origin-agent-v1.0.0.apk)
  — 22.2 MB, SHA-256 `52c3cebfc980e47193100a177055de2489e1f45b230c7f08c1d2ac08449ac5a3`
- Checksums: [SHA256SUMS.txt](https://github.com/SirCollins-Agency/OriginAgent-Downloads/releases/download/v1.0.0/SHA256SUMS.txt)
- Mirror (Appwrite Storage): [download](https://fra.cloud.appwrite.io/v1/storage/buckets/downloads/files/origin-agent-v1.0.0/download?project=6b1d1bf60017dd0ef7d7)
  — same binary, same SHA-256
- Landing page: https://sircollins-agency.github.io/OriginAgent-Downloads/

Requires Android 8.0 (API 26) or newer; **4 GB RAM or more** is the reference
hardware. The APK is signed with Origin's protected release keystore (not the
Android debug key). Because 0.5.0 was debug-signed, upgrading from it needs a
workspace export and a fresh install.

## What works in v1.0.0

- **Documents in the workspace.** Add **Markdown, plain text and PDF** from the
  system picker to the Library or a Space. Text is extracted on the device;
  originals are not uploaded or copied. PDFs are bounded to 40 MB / 200 pages /
  120k characters and say when text was truncated.
- **Library for memory and files.** Memory · Files switch, search across titles,
  page text and filenames, Space and folder filters, pinned items, detail sheet,
  move and delete.
- **Model Hub.** Connect any OpenAI-compatible runtime (QVAC, Ollama, LM Studio,
  llama.cpp, OpenRouter, Groq, Together, Mistral, DeepSeek, OpenAI), probe its
  real `/v1/models` list, pick a served model and chat. Search the public Hugging
  Face GGUF catalogue for leads and target a model id. No weights are bundled;
  Origin local remains the always-available fallback and the UI says why.
- **Plans and sub-agents.** Visible Recall → Frame → Organise → Act → Capture →
  Verify steps, per-step results, stop/reset/delete, and a pause before any
  external action.
- **Tools and skills.** Declared read/write/network permissions, persisted
  enable/disable state and a visible result for every run.
- **MCP and UTCP.** Add a named endpoint, probe it with a real JSON-RPC 2.0
  `initialize` request or a UTCP document fetch, toggle and remove it. Secrets
  stay on the device.
- **Dynamic local directory.** Add, edit, remove and resync agents from the live
  agent card. It is a local structured list, not a hosted service.
- **Portability.** One `origin-agent/1.0` snapshot carries memory, files,
  folders, Spaces, conversations, plans and directory entries. The same snapshot
  powers Ring 3 handoff.
- **Guest Mode.** Every local surface works with no account and no network.

Not included: a hosted relay or live pairing, a hosted public directory, a
bundled model, background automation execution, dedicated Automation and
Personalisation screens, a separate Explorer screen, or a Play Store listing.
The private repository's `docs/rings.md` and `docs/qvac.md` state the exact
split.

## Verify a download

```bash
sha256sum -c SHA256SUMS.txt
```

## Previous builds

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
