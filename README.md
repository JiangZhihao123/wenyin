# Wenyin — Redact First, Then Ask AI

**100% local, offline Word (`.docx`) redaction & one-click restoration for Apple Silicon Mac.**

Before sending a contract, HR offer, or client proposal to ChatGPT, Claude, or DeepSeek, drop it into Wenyin. A local on-device AI model (`Qwen3.5-2B-4bit` via Apple MLX) identifies sensitive entities on your Mac, deterministic code replaces them with consistent placeholders while preserving Word formatting, and once AI finishes editing, Wenyin restores all real details in one click.

- **Website:** https://wenyin.site/en/
- **Direct Download (Apple Silicon macOS 14+, Notarized DMG, ~28 MB):** https://github.com/JiangZhihao123/wenyin/releases/download/v0.0.2/Wenyin-0.0.2-arm64.dmg

## Why Wenyin?

- **100% Local & Verifiably Offline** — First launch downloads the local MLX model once (~1.6 GB from Hugging Face). After that, turn off Wi-Fi and verify: your documents never leave your Mac.
- **Deterministic Redaction, Intact Formatting** — The local LLM only detects sensitive entities; deterministic XML processing handles replacement across body text, tables, headers, and footers without breaking styles or overwriting your original file.
- **Leak-Risk Pre-flight Inspection** — Automatically strips document metadata, thumbnails, and custom XML on export, and warns/blocks documents with unredacted comments, tracked changes, hidden text, embedded objects, or macros.
- **One-Click Cross-Session Restore** — Entity mappings are encrypted locally with AES-256-GCM (Keychain-backed key) so you can restore AI-edited `.docx` files anytime.
- **Native SwiftUI + Apple MLX** — Built natively for M1/M2/M3/M4 Macs, signed with Developer ID and notarized by Apple.

## Download & Verify (`v0.0.2`)

- **Installer:** `Wenyin-0.0.2-arm64.dmg` (28 MB, Apple Silicon macOS 14+)
- **Release Page:** https://github.com/JiangZhihao123/wenyin/releases/tag/v0.0.2
- **SHA-256:** `bd55478d4b48d3e394f45a1fddfe218dbbdc22717931f7a0de82d23c6a65ac47`
- **Free Trial:** 3-day full-feature trial, no account or registration required.

> Always review redacted files before external sharing. Local redaction helps protect privacy but does not guarantee regulatory compliance.
