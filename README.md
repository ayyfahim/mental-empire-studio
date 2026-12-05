# Mental Empire Studio

**An AI-assisted desktop video production studio for independent creators and small content teams.**

Mental Empire Studio brings media organization, transcription, video composition, thumbnail design and batch rendering into one workspace. It is built for repeatable production workflows without the need to switch between multiple editing tools.

[Download a release](https://github.com/ayyfahim/mental-empire-studio/releases) · [Video engine documentation](docs/VIDEO_ENGINE.md) · [Render capabilities](docs/CAPABILITY-MATRIX.md)

> Built with Electron, React, TypeScript, FFmpeg, Remotion and HyperFrames. Media processing and project storage are primarily local; optional AI and stock-media services require internet access and their own credentials.

## Why this exists

Producing videos across multiple channels means repeatedly organizing media, creating captions, editing visuals, designing thumbnails and exporting files. Mental Empire Studio combines those steps with reusable templates, production profiles and a persistent render queue, so creators can spend more time on editorial decisions and less on repetitive work.

## Production workflow

```mermaid
flowchart LR
    A[Source media] --> B[Transcription and captions]
    B --> C[Compose video]
    C --> D[Preview and review]
    D --> E[Render queue]
    D --> F[Thumbnail editor]
    E --> G[Export MP4]
    F --> H[Export PNG]
```

Use original or appropriately licensed media, or content you have permission to process. Review AI-generated material, captions and final outputs before publishing.

## Features

| Area | Capabilities |
| --- | --- |
| Channel workspace | Channel statistics, publishing progress, source-to-output mapping, goals and reminders |
| Media library | Organize audio and images; import authorized source media with resumable downloads and history |
| AI transcription | Optional Groq Whisper transcription and editable word-level captions |
| Video composition | Image sequences, Ken Burns motion, crossfades, template-driven hooks, animated captions and transitions |
| B-roll | Local media library plus optional Pexels, Pixabay and Coverr providers, with license metadata |
| Rendering | Classic FFmpeg, Remotion and HyperFrames pipelines; supported hardware encoding with CPU fallback in the classic pipeline |
| Thumbnail studio | Konva-based editor, reusable designs, highlighted text, shapes and batch PNG generation |
| Production automation | Reusable profiles, scheduled source monitoring, desktop notifications, persistent jobs, retries and cancellation |

For engine-specific capabilities and limitations, see the [video engine guide](docs/VIDEO_ENGINE.md) and [render capability matrix](docs/CAPABILITY-MATRIX.md).

## AI integration roadmap

The current studio supports AI-assisted transcription and an external-AI prompt workflow for identifying important words in a transcript.

Potential **xAI / Grok** integrations:

- **Grok language models:** generate scene plans, B-roll search ideas, caption emphasis suggestions and thumbnail concepts from creator-provided scripts.
- **Grok Imagine:** generate original visual assets and short video clips for use in the composition timeline, where supported by the available API.
- **Review and control:** preview AI outputs before use, keep provider credentials outside source code, and track usage and costs.

These Grok integrations are proposed next steps, not a claim of existing xAI support. Groq Whisper (the current transcription provider) is a separate service from xAI's Grok.

## Install on Windows

**Option A — installer (.exe):** download the latest `Mental-Empire-Studio-Setup-*.exe` from the
[Releases page](https://github.com/ayyfahim/mental-empire-studio/releases) and run it. yt-dlp + ffmpeg are
bundled. (Unsigned for now, so Windows SmartScreen shows *More info → Run anyway* the first time.)

**Option B — from source:** review [the Windows setup script](scripts/install-windows.ps1) before running it. Clone the repository, switch to its default branch if needed, then run the script from PowerShell using its documented instructions.

The script installs Node/Git/ffmpeg via winget if missing, clones the app, installs deps + sidecars, and adds a
desktop shortcut. Then open **Settings → Transcription** and paste a free [Groq](https://console.groq.com)
key to enable captions.

## Architecture

```
Electron main (Node)                         Renderer (React + Zustand)
  ipc/        scrape · download · compose       screens/   Library · MyChannels · Download ·
              · render · automation · thumbnails            Compose · Thumbnails · RenderQueue ·
  services/   ytdlp · scraper · mapping ·                   Profiles · Settings
              downloader · audio · transcribe ·   store/     useStore (UI) · useData (live data)
              captions · render · queue ·         features/  thumbnail-editor (Konva)
              scheduler · notify · webhook ·
              updater · background               window.api (typed, contextIsolation on)
  db/         better-sqlite3 (+ migrations)   ── IPC ──▶  electron-store (settings/secrets)
```

The four must-have capabilities (source↔channel mapping, per-profile quick flow, auto-scrape + tray,
thumbnail studio) are all implemented. Build history is in `PLAN.md` (milestones M0–M8).

## Develop

```bash
npm install
npm run fetch:bin      # provision media-processing binaries
npm run dev            # launch the app
```

Use Node.js 22 or newer for HyperFrames. Rendering requires **FFmpeg built with libass** (on PATH or in `resources/bin`). Automatic transcription requires a **Groq API key** (Settings → Transcription). See the [video engine guide](docs/VIDEO_ENGINE.md#setup-and-verification) for template-engine setup.

```bash
npm run typecheck      # TypeScript checks
npm test               # Vitest test suite
npm run build          # electron-vite production build
```

## Package

```bash
npm run dist           # build installers for the current OS (electron-builder)
npm run dist:dir       # unpacked app (no installer) — quick local check
```

Installers for all three OSes are produced by CI on a version tag (`git tag v0.1.0 && git push --tags`);
code-signing + notarization + auto-update turn on automatically when the signing secrets are present
(see `.github/workflows/release.yml`). Auto-update pulls from GitHub Releases via `electron-updater`.

## Testing model

The build sandbox can't reach YouTube or run ffmpeg/whisper, so each milestone ships a **headless smoke
harness** that drives the real code paths against recorded fixtures (`test/fixtures/`) and dry-run seams:

```bash
ME_SMOKE=m6 ME_YTDLP_FIXTURE=test/fixtures/ytdlp ME_DOWNLOAD_FIXTURE=test/fixtures/audio/sample.mp3 \
  ME_WHISPER_FIXTURE=test/fixtures/whisper/sample-words.json \
  xvfb-run -a node_modules/electron/dist/electron --no-sandbox out/main/main.js
```

`ME_SMOKE` = `1` (M2), `m3`…`m7`; `ME_SHOOT=<png>` captures a screenshot. CI runs all of them
(`.github/workflows/ci.yml`). On a real machine, paste real channel URLs + a Groq key to exercise the
live pipeline.

## Storage

Storage roots (Windows): set `MENTAL_EMPIRE_LIBRARY=D:\MentalEmpireStudio` to move the entire library (per-video `output/` folders), or `MENTAL_EMPIRE_VIDEO_ENGINE=D:\MentalEmpireStudio\video-engine` to move only the Remotion engine (automation renders). When either is set, new automation renders never touch C:. On first launch with the variable set, existing `AppData\...\video-engine\projects\remotion-dl-*\renders` plus sibling sidecars (`*.ass`, `*.render.log` next to a `renders/` folder) are zipped to `D:\MentalEmpireStudio\_backups\renders-<timestamp>.zip` (with SHA256SUMS) before being copied to D: (renders subtree and sidecars whose parent contains a `renders/` sibling; data remains in the ZIP if a sidecar is outside that pattern).

### Verify D: migration (manual)

```powershell
# Verify after fresh start with env var set
setx MENTAL_EMPIRE_VIDEO_ENGINE "D:\MentalEmpireStudio\video-engine"
# Restart app, run one automation render, then:
Get-ChildItem -Recurse "D:\MentalEmpireStudio\video-engine\projects" | Where-Object { $_.Name -like '*.mp4' } | Select-Object FullName
# Should show at least one .mp4 under D: and none under C:\Users\...\video-engine\projects\*\renders
Get-ChildItem -Recurse "$env:APPDATA\Mental Empire Studio\video-engine\projects" -ErrorAction SilentlyContinue | Where-Object { $_.Name -like '*.mp4' } | Measure-Object
# Expect count 0 for new renders; old renders remain only in the timestamped ZIP at D:\MentalEmpireStudio\_backups\
```

## License

UNLICENSED — © Mental Empire. This repository is publicly viewable, but the application source is not offered under an open-source license. Third-party components retain their respective licenses; bundled fonts are OFL/Apache, and `yt-dlp`/`ffmpeg` are fetched at build time.
