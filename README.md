<p align="center">
  <a href="https://narrail.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://narrail.ai/images/narrail-wordmark-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://narrail.ai/images/narrail-wordmark-light.png" />
      <img alt="Narrail" src="https://narrail.ai/images/narrail-wordmark-light.png" height="36" />
    </picture>
  </a>
</p>

<h1 align="center">Narrail — Local-First macOS Meeting Recorder & Client Memory Workspace</h1>

<p align="center">
  <strong>Who said what, when, and where—100% on your Mac.</strong><br />
  <a href="https://narrail.ai">Website</a> ·
  <a href="https://narrail.ai/download">Download macOS (.dmg)</a> ·
  <a href="https://narrail.ai/compare/narrail-vs-macwhisper">Narrail vs. MacWhisper</a> ·
  <a href="https://narrail.ai/solutions">Solutions</a> ·
  <a href="https://narrail.ai/blog">Guides</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="macOS 13.3+" src="https://img.shields.io/badge/macOS-13.3%2B-141416?style=flat-square" />
  <img alt="100% Local by Default" src="https://img.shields.io/badge/Privacy-100%25%20On--Device-2c7a54?style=flat-square" />
  <img alt="Free Tier" src="https://img.shields.io/badge/Free%20Tier-Unlimited%20Offline%20Transcription-2c7a54?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/Distribution-Direct%20DMG%20%26%20Mac%20App%20Store-585862?style=flat-square" />
</p>

> **Quick Summary:** **Narrail** ([narrail.ai](https://narrail.ai)) is a local-first macOS meeting recorder, floating live-captions HUD, and multi-source client memory workspace built for consultants, lawyers under NDA, enterprise sales leaders, and frequent travelers. Recording, unlimited offline transcription, single-language live captions across 30+ call apps (including captions-only mode), built-in single-meeting local summaries with 17+ templates, and **5 free multi-source trial imports** (PDF, Word, PPT, Excel/CSV, email & chats) are **Free forever ($0, no account required)**. Pro unlocks **8-language real-time bilingual caption translation**, unlimited PDF/Office/email/7-platform chat imports with **23 smart templates**, up to 8-speaker separation, **Touch ID Vault encryption**, and **Single-Project Local Lock**—all running **100% on-device in Airplane Mode**, with **zero post-cancel data lock-in**. Pro is **$69.99/yr Web Direct** (14-day full refund) or **$79.99/yr Mac App Store** (14-day free trial; listing in review).

<p align="center">
  <a href="https://narrail.ai">
    <img src="https://narrail.ai/images/og-image.png" alt="Narrail macOS local-first meeting recorder and client memory workspace" width="840" />
  </a>
</p>

> **About this repository:** This is the official public release notes, documentation, and issue tracker repository for **Narrail** (closed-source native macOS desktop application). Download verified installers from [narrail.ai](https://narrail.ai) or report feedback under [Issues](../../issues).

---

## Download

| Channel | Pricing | Link |
|---|---|---|
| **Direct Installer (.dmg)** | Free forever tier · Pro **$69.99/yr** or **$6.99/mo** (14-day full refund) | [Download Narrail v1.1.2 (.dmg)](https://downloads.narrail.ai/Narrail-Apple-Silicon-v1.1.2.dmg) · [Download & Specs](https://narrail.ai/download) |
| **Mac App Store** | Free forever tier · Pro **$79.99/yr** (14-day free trial) or **$7.99/mo** | In Review — see [narrail.ai](https://narrail.ai) |

- **System requirements:** Apple Silicon (M1–M6, arm64). Core offline recording, transcription, PDF/Office split workbench, and summaries run on **macOS 13.3+**; automatic call prompts require **macOS 14.2+**; on-device live bilingual translation requires **macOS 15.0+**.
- **In-app auto-updates (Direct Edition):** Quietly checks for updates while idle with one-click upgrades that automatically defer restarts during active recordings, live captions, or note generation.
- **No account required for Free tier:** Start recording, transcribing offline, viewing single-language live captions, and testing up to 5 PDF/Office/email/chat imports immediately without signing in.

---

## What Makes Narrail Different

1. **Floating Live Captions HUD Across 30+ Call Apps + 100% Offline Flights**
   - Quietly detects calls across Zoom, Teams, Google Meet, Webex, Slack, FaceTime, WhatsApp & browsers for **single-language live captions (Free)** — including **Captions-Only mode** (no audio saved), speaker-free voice separation, copy & star — and **8-language real-time bilingual translation (Pro)**.
   - Unlimited offline transcription with word-level exact timing, crash-resilient recording, and built-in single-meeting local summaries with 17+ templates run completely offline on Free ($0), even in Airplane Mode on long-haul flights.
2. **All-Format Unified Split Workbench & Client Timeline (First 5 Multi-Source Imports Free · Unlimited Pro)**
   - Unify **meetings & calls**, **recorded demo videos** (with starred key frames linked to exact audio timestamps), **native PDF (with scanned OCR), Word (.docx/.rtf), PowerPoint (.pptx + speaker notes), Excel / CSV multi-sheet grids**, **email threads**, **7 chat platforms (WhatsApp, Telegram, LINE, Zoom, Google Chat, LinkedIn, Discord) with left/right dialogue bubbles & one-click sender switch**, **auto-split chat screenshots**, and **text-extracted whiteboard photos** — paired with **23 smart templates** and exact-location citations.
3. **4-Dimensional Recall**
   - Retrieve any quote, commitment, or decision in seconds by **Person**, **Project**, **Actual Occurrence Date** (not just file import date), or **City**.
4. **NDA & GDPR Privacy Architecture**
   - **Touch ID Private Vault** with idle auto-lock.
   - **Single-Project Local Lock** to isolate confidential NDA matters from any optional external AI providers.
   - **GDPR-ready contact suggestions** (off by default, user-confirmed, local-only, excluded from cloud backups, erasable in one click).
   - **Zero Data Hostage:** Even if you cancel Pro, your recordings, transcripts, summaries, and local search remain permanently readable and exportable (Markdown, PDF, DOCX, ZIP).

---

## Visual Walkthrough

| Unified Client Library & Four-Anchor Recall | Exact Quote Playback & Structured Summary |
|---|---|
| ![Narrail client library](https://narrail.ai/images/blog/records-home.webp) | ![Narrail split view summary and quote playback](https://narrail.ai/images/blog/split-view.webp) |

| Touch ID Encrypted Private Vault | Multi-City Client Travel Archive |
|---|---|
| ![Narrail Touch ID encrypted vault](https://narrail.ai/images/blog/vault-protected.webp) | ![Narrail places and cities recall](https://narrail.ai/images/blog/places-cities.webp) |

---

## How Narrail Compares (2026)

Looking for a **MacWhisper alternative**, **Granola alternative**, **Otter / Fireflies alternative**, or **Plaud alternative** on macOS?

| Capability | **Narrail** | **MacWhisper** | **Granola** | **Otter / Fireflies** | **Plaud** |
|---|---|---|---|---|---|
| **Offline transcription in Airplane Mode** | Free, unlimited | On-device offline | Requires internet | Requires internet | Requires internet |
| **Built-in offline AI summaries (zero config)** | Built-in on Free tier ($0) | External API or separate local provider (Apple Foundation Models / Ollama / LM Studio) | Cloud-generated | Cloud-generated | Cloud-generated |
| **Live captions HUD across 30+ call apps** | Single-language Free · 8-lang bilingual Pro | No floating bilingual HUD | No | Cloud | No |
| **Multi-source client archive (PDF/Office/Excel, email, 7 chat apps, video, whiteboard)** | First 5 free trial · Unlimited + 23 templates Pro | Audio/video files only | Meetings only | Meetings only | Hardware audio + Plaud Desktop (cloud) |
| **4-axis recall (Person, Project, Date, City)** | Full cross-linked recall | Single-file list & folders | Folders & search | Keyword search | Basic tags |
| **Video key-frame stars linked to spoken audio** | Built-in | Focused on subtitles | No | Cloud clips | No |
| **Touch ID Vault + Single-Project Local Lock** | Built-in | No vault / project lock | No | No | No |
| **Post-cancel history & export access** | Permanently readable & exportable | Local files kept | Restricted | Restricted | Restricted |
| **Pricing (2026)** | Free $0 · Pro **$69.99/yr** direct / **$79.99/yr** MAS | ~€64–€69 one-time | Limited free tier · ~$168/yr+ | ~$120–$240/yr | Hardware + subscription |

**Quick rule of thumb:**
- Choose **MacWhisper** if you mainly transcribe standalone audio/video files, export SRT/VTT subtitles, or do one-off dictation.
- Choose **Narrail** if you want zero-config built-in offline meeting summaries out of the box on Free ($0), a multi-source client memory workspace across calls/chats/emails/videos/whiteboards, and Touch ID Vault + Single-Project NDA locks on Pro.

Read full head-to-head guides:
- [Narrail vs. MacWhisper](https://narrail.ai/compare/narrail-vs-macwhisper)
- [Narrail vs. Granola](https://narrail.ai/compare/narrail-vs-granola)
- [Narrail vs. Otter & Fireflies](https://narrail.ai/compare/narrail-vs-otter-fireflies)
- [Narrail vs. Plaud](https://narrail.ai/compare/narrail-vs-plaud)

---

## Who Uses Narrail

- **[Consultants & Advisors](https://narrail.ai/solutions/consultants):** Organize multi-week engagements across interviews, workshops, emails, and client chat exports.
- **[Lawyers & Corporate Counsel](https://narrail.ai/solutions/lawyers):** Keep privileged client discussions strictly on-device with Touch ID Vault and Single-Project Local Lock.
- **[Enterprise Sales & Deal Leaders](https://narrail.ai/solutions/sales):** Track exact buyer commitments across calls, demos, WhatsApp/LinkedIn follow-ups, and whiteboards.
- **[Frequent International Travelers](https://narrail.ai/solutions/travelers):** Record, transcribe, and review multi-city client trips offline in Airplane Mode and recall records by city.

---

## Guides & Resources

- [When a Meeting Must Stay Confidential—Yet You Still Need Clear Notes (Offline on Mac)](https://narrail.ai/blog/how-to-transcribe-meetings-offline-mac)
- [When Client Terms Shift Across Calls, WhatsApp & Email—How to Keep One Verifiable Timeline](https://narrail.ai/blog/unify-whatsapp-email-meeting-notes-client-archive)
- [Local-First vs. Cloud AI Meeting Notes: Data Ownership Explained](https://narrail.ai/blog/local-first-vs-cloud-ai-data-ownership)
- [How to Organize a 4-City Client Trip Without Losing a Single Commitment](https://narrail.ai/blog/organize-multi-city-client-trip)
- [Local-First vs. Cloud Meeting Notes (2026 Comparison)](https://narrail.ai/blog/local-first-vs-cloud-meeting-notes)
- [NDA & GDPR Meeting Notes Checklist for Legal and Consulting Teams](https://narrail.ai/blog/nda-gdpr-meeting-notes-checklist)
- [How Starred Video Key Frames Turn Product Demos Into Searchable Proof](https://narrail.ai/blog/video-key-frame-stars-workflow)
- [Offline Deal Prep on Long-Haul Flights](https://narrail.ai/blog/offline-flight-deal-prep)

---

## Support, Security & Feedback

- **Bug reports & feature requests:** Open a [GitHub Issue](../../issues/new/choose) in this repository.
- **Security & privacy architecture:** See [SECURITY.md](./SECURITY.md) and [Privacy Policy](https://narrail.ai/privacy).
- **Direct support & billing:** [support@narrail.ai](mailto:support@narrail.ai) · [Refund Policy](https://narrail.ai/refund) · [Terms of Service](https://narrail.ai/terms)
- **Machine-readable index:** [narrail.ai/llms.txt](https://narrail.ai/llms.txt)
