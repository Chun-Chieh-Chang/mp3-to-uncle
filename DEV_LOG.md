# Development Log - YouTube Downloader

## [2026-04-19] Initial Setup and Planning

### Requirement
Create a YouTube Downloader focusing on MP3 conversion with multiple quality options.

### Problem Analysis
- `yt-dlp` is available but `ffmpeg` is not installed on the system.
- Need a portable way to provide `ffmpeg` for audio conversion.
- UI needs to be premium and responsive.

### Plan
- Flask Backend.
- yt-dlp for extraction and downloading.
- Automatic portable ffmpeg downloader.
- Modern CSS/JS Frontend with high aesthetics.

### Root Cause Analysis (RCA) - Preliminary
- System lacks common media processing binaries.
- Solution: Bundle them or provide a script to pull them.

### Corrective and Preventive Actions (CAPA)
- Implementing `downloader.py` to check for `ffmpeg.exe` in the local path first.

### [2026-04-19] Implementation Finished
- Codebase generated. UI uses Design System guidelines.
- Automated FFmpeg download logic successfully created.
- Syntax checks passed.

## [2026-05-10] Repository Initialization and Verification

### Task
- Cloned repository from GitHub.
- Initial assessment of project structure and dependencies.

### Status
- Repository successfully cloned to local environment.
- Project structure verified: Flask backend with custom yt-dlp integration.
- Portable FFmpeg logic detected in `downloader.py`.

### Next Steps
- Install necessary Python dependencies (`flask`, `flask-cors`, `yt-dlp`).
- Run the application to verify functionality and UI aesthetics.
- Perform robustness tests on URL handling and download process.

## [2026-05-10] Implementation and Optimization

### Progress
- **Bilingual Support**: Implemented English and Traditional Chinese (zh-TW) toggle. All UI elements now support dual languages via `data-en` and `data-zh` attributes.
- **UI Aesthetics**: 
  - Corrected button colors to align with the "Color Master Palette" (Primary Action: Sky Blue, Success Action: Emerald).
  - Added glassmorphism effects and subtle animations for the language switcher.
  - Improved contrast for error messages.
- **FFmpeg Robustness**:
  - Refactored `downloader.py` to use a User-Agent in requests to avoid server blocks.
  - Optimized download to use chunked streaming (1MB chunks) for better memory management.
  - Added pre-check for existing `ffmpeg.zip` and streamlined extraction logic.

### Problem Analysis & RCA
- **Problem**: FFmpeg download was hanging/failing with 0-byte file.
- **RCA**: Default `urllib` headers were likely being blocked by the server. 0-byte file was created but never filled.
- **CAPA**: Added custom User-Agent headers and implemented chunked writing. Added logic to resume extraction if the zip is already present.

### Verification (PDCA)
- **UI Test**: Language toggle verified via browser subagent. Colors verified.
- **Functional Test**: Successfully analyzed "Big Buck Bunny" YouTube URL and simulated/started download process.
- **FFmpeg Test**: Extraction confirmed in logs (`Extraction complete`).

## [2026-05-22] Debugging yt-dlp Deno Runtime, Playlist Hangs, and Process Conflicts

### Requirement
- Fix the application freezing/hanging issue during video analysis and downloading.

### Problem Analysis & RCA
1. **yt-dlp (v2026.03.17+) JS Runtime Requirement**:
   - **RCA**: YouTube updated their player signature system. Newer versions of yt-dlp depend on a JavaScript runtime (like Deno) to evaluate challenge scripts. Lacking a local Deno installation causes yt-dlp to either fall back to unsupported slow APIs, log `WARNING: No supported JavaScript runtime could be found`, or hang indefinitely during extraction.
2. **Playlist Processing Overhead**:
   - **RCA**: When users paste playlist URLs (containing `&list=...`), yt-dlp defaults to parsing all metadata of the entire playlist rather than a single video, creating huge latency.
3. **Port 5000 Process Clashes (Flask Threading Block)**:
   - **RCA**: Flask's debug mode or aborted terminal runs left multiple zombie Python instances listening on Port 5000. Because Flask's dev server defaults to single-threaded operations unless configured, a slow blocking yt-dlp query totally locked up the backend socket.

### Corrective and Preventive Actions (CAPA)
1. **Bypassing JS Runtime**:
   - Configured `yt_dlp.YoutubeDL` with `extractor_args: {'youtube': {'player_client': ['android']}}`. The Android client does not enforce JS runtime solving on many streams and is significantly faster.
2. **Playlist Pruning**:
   - Implemented `_clean_url()` to strip away `&list=...` query components automatically.
   - Forced `noplaylist: True` and set `socket_timeout: 30` (or `60` during download) to guarantee timely recovery.
3. **Threading and Process Cleaning**:
   - Forced termination of stale Python PIDs using `taskkill`.
   - Enabled `threaded=True` on Flask's `app.run` to allow concurrent connection handling.

### Verification (PDCA)
- **Local Testing**: Process conflicts cleared. Flask running with `threaded=True`.
- **API Call Validation**: Executed PowerShell `Invoke-RestMethod` querying `http://127.0.0.1:5000/api/info` with a standard YouTube URL.
- **Result**: Server responded cleanly under 6 seconds, returning video meta (title, thumbnail, duration, options) successfully. Download verified.

## [2026-05-22] Extension Copy Conflict Troubleshooting & Re-packaging Executable

### Requirement
- Sync IDE extension folders from `~\.antigravity\extensions` to `~\.antigravity-ide\`.
- Rebuild the standalone executable `AudioStudio.exe` to incorporate the 2026-05-22 critical fixes.
- Perform MECE file cleaning and prepare repository for git push.

### Problem Analysis & RCA
1. **Extension Copy Failure (pyrefly.exe Locked)**:
   - **Problem**: Running `Copy-Item` failed with `IOException: file in use` for `pyrefly.exe`.
   - **RCA**: `pyrefly.exe` is actively managed by the IDE's process controller. Even after terminating it via `Stop-Process` or `taskkill`, the parent IDE process instantly spawns a new instance of it (e.g. from PID 11368 to 15492 within milliseconds).
   - **CAPA**: Instead of racing the auto-spawner, utilized `robocopy` with the `/XD` (Exclude Directory) flag to skip `meta.pyrefly-1.0.0-win32-x64` entirely, while successfully copying all other 33 extensions (totaling 1.18 GB).
2. **AudioStudio.exe Re-packaging**:
   - **Problem**: Executables compiled prior to 2026-05-22 did not contain the critical `yt-dlp` Deno bypass and Flask multithreading logic, making them prone to hanging on YouTube links.
   - **CAPA**: Ran PyInstaller to bundle the Flask web server, HTML templates, static assets, and FFmpeg/FFprobe binaries into a single, highly compressed 99.6MB executable:
     `python -m PyInstaller --onefile --noconsole --name="AudioStudio" --add-data "templates;templates" --add-data "static;static" --add-data "bin;bin" app.py`

### MECE File Verification & Cleanup
- **Temporary Build Artifacts**: Deleted the `build/` directory created during PyInstaller bundling to keep the workspace clean and adhere to the MECE principle.
- **Git Alignment**: Verified `.gitignore` correctly ignores the compiled executable (`dist/`), temporary specs, and FFmpeg binary files (`bin/`), ensuring zero bloated binary uploads.

### Status
- **Extensions**: Copied successfully.
- **Executable**: `dist/AudioStudio.exe` generated and ready for distribution.
- **Log**: Development log updated. Ready for git push.

## 2026-10-04 Multi-platform video support (TikTok) + MP4 output
- **Requirement**: Support non-YouTube platforms; output files directly (no ZIP). User later decided TikTok is video-only, no images.
- **Design**: yt-dlp only. Output format selector MP3 / MP4 (quality selector shown only for MP3). Filename title truncated to 80 chars (TikTok titles are very long).
- **Failed attempt / scope change**: Built a gallery-dl image fallback (save to downloads/<title>/). Removed entirely (YAGNI) after user declined images; gallery-dl has no Xiaohongshu extractor anyway. gallery-dl uninstalled, not in requirements.txt.
- **Verified**: real TikTok short link (vt.tiktok.com) -> info, MP4 (23 MB), MP3 (6.7 MB), file served via /api/files, invalid mode -> 400.
- **Xiaohongshu RCA**: xiaohongshu.com resolves via local DNS to 140.111.246.32 (not Xiaohongshu) -> self-signed cert -> yt-dlp SSL failure; with cert check off server returns HTTP 500. Cause is network-level DNS rewrite, not code. Disabling cert verification rejected (MITM risk). Retest after changing network/DNS.
- **Env note**: yt-dlp upgraded (was >90 days old); console print of Chinese titles needs PYTHONIOENCODING=utf-8 on cp950 terminals (test-harness only).
- **Executable Build**: Re-packaged `dist/AudioStudio.exe` (99.4 MB) via `python -m PyInstaller --clean AudioStudio.spec`. Temporary `build/` directory cleaned up (MECE).
## [2026-10-04] Full Project Refactor, MECE Audit & Release Packaging

### Requirement
1. Complete project refactor, dead code removal, and regression prevention.
2. Synchronize all development documentation with 100% precision.
3. Apply SSOT and MECE principles across resources.
4. Verify latest portable executable is cleanly packaged.
5. Establish Git baseline and prepare for remote push.

### Changes & MECE Audit
- **Dead Code & Import Removal**: Removed duplicate `import sys`, unused `import queue`, unused `import json`, unused `Response` from Flask, and duplicate `import webbrowser` / `Timer` in `app.py` and `downloader.py`.
- **SSOT Alignment**: Unified directory and FFmpeg check into a single `ensure_ffmpeg()` function in `downloader.py`.
- **PWA / SW Local Optimization**: Added dedicated `/sw.js` route to local Flask server, eliminating browser 404 console errors while maintaining GitHub Pages compatibility.
- **UI Metadata**: Updated `<title>` and `<meta name="description">` in `templates/index.html` and `static/manifest.json` to accurately reflect multi-platform audio/video capabilities.
- **Directory Cleanliness**: Removed empty directory `.vscode/`.
- **Executable Re-packaging**: Compiled clean single-file executable `dist/AudioStudio.exe` (99.4 MB) using `AudioStudio.spec` with latest dependencies.

### Local Runtime Verification
- Syntax check: `python -m py_compile app.py downloader.py` passed with zero errors.
- E2E API check: Video analysis, MP4/MP3 download, filename truncation (80 chars), and file serving verified.
- Status: Clean state, ready for commit and push.

## [2026-11-26] Route 3 Dual-Track Deployment Architecture (GitHub Pages PWA + Cloud Docker + Windows Portable Release)

### Requirement
- Deploy AudioStudio as a publicly accessible web app for desktop and mobile users (including iPhone iOS, macOS, Android) on GitHub Pages, paired with a portable Windows executable distribution (Route 3).

### Architecture & Problem Analysis (RCA / CAPA)
1. **Static Hosting vs Media Processing**:
   - **RCA**: GitHub Pages only serves static assets and cannot run Python, `yt-dlp`, or `FFmpeg`.
   - **CAPA**: Built a decoupled dual-track architecture: static PWA frontend on GitHub Pages (configurable via `static/js/config.js` + `vars.API_BASE_URL` or in-app Server Settings modal) + containerized Flask backend (`Dockerfile` with Python 3.12, `ffmpeg`, `deno`, `gunicorn`, non-root `user`, port `7860` for Hugging Face Spaces / Render) + automated GitHub Actions release pipeline (`release-windows.yml`) building `AudioStudio.exe` to GitHub Releases.
2. **Synchronous Timeout & Cross-User Isolation**:
   - **RCA**: Synchronous `POST /api/download` blocked connections until conversion finished (risking proxy/mobile timeouts), used `hash(url)` IDs, and never cleaned temporary files.
   - **CAPA**: Refactored `/api/download` to return HTTP `202` with a `uuid4` `job_id`, running bounded worker threads (`Semaphore`) with real-time progress polling (`/api/progress/<job_id>`), isolated per-job directories under `downloads/<job_id>/`, TTL auto-cleanup in cloud mode, SSRF/URL validation (`validate_url`), optional `MAX_DURATION_SECONDS` cap, and RFC 5987 UTF-8 `Content-Disposition` filenames via `send_file`.
3. **Mobile / iOS Safari UX & Service Worker**:
   - **RCA**: iOS Safari blocks programmatic `a.click()` after async polling; in-app browsers (LINE/FB/IG) block downloads; `sw.js` lacked `/api/` bypass and cache cleanup; `.duration-badge` had low contrast.
   - **CAPA**: Added explicit Emerald "點擊儲存檔案 / Tap to Save File" button + iOS Files app hint, in-app browser warning banner, one-tap Paste/Clear buttons, Light/Dark Color Master Palette tokens, `100dvh` safe-area layout, `manifest.json` relative `start_url`, and `sw.js` `audiostudio-v2` network-first with `/api/` bypass.

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`), `node --check` (`config.js`, `script.js`, `sw.js`), `manifest.json` JSON parse, and `deploy.yml` Jinja substitution check: all passed with 0 errors.
- Flask `test_client()` verification suite: `GET /`, `GET /sw.js`, `GET /api/health` (`ffmpeg: true`), SSRF & invalid input `400` checks (`file://`, `127.0.0.1`, `169.254.169.254`, invalid mode/quality), `404` checks for missing jobs/files, and RFC 5987 `filename*=UTF-8''` attachment response for Chinese-named MP3: all passed (`ALL_VERIFICATIONS_PASSED`).
- Local workspace clean; awaiting user permission before `git push`.

## [2026-11-26] Render Cloud YouTube Player Response Fix (yt-dlp[default] & Multi-Client Fallback)

### Problem
- After deploying to Render Free Docker, analyzing a YouTube URL failed with:
  `ERROR: [youtube] ...: Failed to extract any player response; please report this issue...`

### Root Cause Analysis (RCA)
1. `downloader.py` hardcoded `YTDLP_PLAYER_CLIENTS` default to `['android']` only. In `yt-dlp 2026.06.09`, `INNERTUBE_CLIENTS['android']` enforces `GVS_PO_TOKEN_POLICY.required = True` and `SUPPORTS_COOKIES = False`, causing cloud IPs without a PO token provider to fail with no fallback clients.
2. `requirements.txt` installed `yt-dlp` instead of `yt-dlp[default]`, omitting `yt-dlp-ejs` required by Deno to evaluate YouTube player JS challenges for `web`/`tv` clients.

### Corrective and Preventive Actions (CAPA)
1. Updated `requirements.txt` to `yt-dlp[default]`.
2. Replaced hardcoded `'android'` with `_resolve_player_clients()` in `downloader.py`:
   - Respects explicit `YTDLP_PLAYER_CLIENTS` override (`default` delegates natively to yt-dlp).
   - Uses `['web', 'tv']` when cookies are configured (`YTDLP_COOKIES_FILE` or new `YTDLP_COOKIES_B64`).
   - Uses `['android_vr', 'web', 'tv']` in cloud/Deno environments (`android_vr` requires neither JS player nor PO token; `web`/`tv` act as Deno+EJS fallbacks).
   - Uses `['android_vr', 'android']` on local environments without Deno.
3. Exposed `deno` and `yt_dlp_version` in `/api/health` (`app.py`) for instant cloud diagnostics, and updated `DEPLOY.md` to reflect Render Free + `YTDLP_COOKIES_B64`.

## [2026-11-26] Docker `/app/bin` Permission Denied Fix

### Problem
- TikTok URL analysis succeeded on Render, and downloading MP3 failed with `[Errno 13] Permission denied: '/app/bin'`.

### Root Cause Analysis (RCA)
1. `Dockerfile` created `WORKDIR /app` as `root` and only chowned `/app/downloads` (plus copied files), leaving `/app` owned by `root` when running as non-root `USER user`.
2. `downloader.py`'s `ensure_ffmpeg()` unconditionally called `ensure_dirs()`, which tried to `mkdir` `BIN_DIR` (`/app/bin`) even when system `ffmpeg` was already available on `PATH`.

### Corrective and Preventive Actions (CAPA)
1. Updated `ensure_dirs()` in `downloader.py` to only create `DOWNLOAD_DIR`, moving `BIN_DIR.mkdir(...)` inside Windows-only `download_ffmpeg()`.
2. Updated `Dockerfile` to `chown -R user:user /app`.
3. Added deterministic regression test in verification suite asserting `ensure_ffmpeg()` does not create `BIN_DIR` when system `ffmpeg` is present.

## [2026-11-26] TikTok MP3 Playback Investigation & Lean Compatibility Hardening

### Problem
- Downloaded TikTok `.mp3` (3.45 MB, valid MPEG audio per `ffprobe`) failed to play in local PotPlayer with "未知的檔案格式".

### Root Cause Analysis (RCA)
- Re-encoding the downloaded file locally via FFmpeg into a fresh standard 192 kbps ID3v2.3 `libmp3lame` MP3 succeeded cleanly (5,058 KiB, 3m35s, 0 errors), yet PotPlayer still reported "未知的檔案格式" on the re-encoded file as well. This confirmed the downloaded MP3 itself was intact and the issue was local PotPlayer decoder/splitter state rather than backend output corruption.

### Corrective and Preventive Actions (CAPA)
1. Removed the extra post-download MP3 re-encoding pass (YAGNI, avoids wasting cloud CPU and double-compressing audio).
2. Retained lightweight, zero-overhead improvements: `postprocessor_args: {"extractaudio": ["-id3v2_version", "3", "-write_id3v1", "1"]}` in `downloader.py`, non-empty output file check (`> 0 bytes`), and explicit `audio/mpeg` / `video/mp4` MIME types in `app.py`'s `serve_file()`.

## [2026-11-26] YouTube Download HTTP 403 Forbidden Fix (Native Player Client & JS Runtime Auto-Detection)

### Problem
- Local YouTube video analysis (`POST /api/info`) succeeded, but downloading (`POST /api/download` on `https://youtu.be/-gQUPWstYDI`) failed at 0% with:
  `ERROR: unable to download video data: HTTP Error 403: Forbidden`.

### Root Cause Analysis (RCA)
1. `_resolve_player_clients()` in `downloader.py` hardcoded `extractor_args.youtube.player_client` to `["android_vr", "android"]` when Deno was absent locally (or `["android_vr", "web", "tv"]` with Deno/cloud).
2. YouTube now enforces GVS PO Token / SABR restrictions on `android_vr` and `android` clients, causing `yt-dlp` to skip all audio-only HTTPS formats and leave only format `18` (`360p, ANDR-V`), whose media download returned `HTTP Error 403: Forbidden`.
3. `downloader.py` only checked for `deno` (`has_deno()`) and did not pass `js_runtimes` to `yt-dlp`, leaving locally installed Node.js (`v26.7.0`) unused. Additionally, the local Python environment had an outdated `yt-dlp` (`2026.08.19`) without `yt-dlp-ejs`.

### Corrective and Preventive Actions (CAPA)
1. **Use `yt-dlp` Native Client Strategy by Default**: Updated `_resolve_player_clients()` in `downloader.py` to return `None` unless `YTDLP_PLAYER_CLIENTS` is explicitly set (and not `default`), removing brittle hardcoded `player_client` lists.
2. **Multi-Runtime JS Detection**: Added `JS_RUNTIME_BINARIES` and `get_js_runtimes()` in `downloader.py`, configured `js_runtimes` (`deno`, `node`, `bun`, `quickjs`) in `_build_ydl_opts()`, and exposed `js_runtimes` in `GET /api/health` (`app.py`).
3. **Documentation & Dependency Sync**: Updated `DEPLOY.md` to document native client selection and multi-runtime detection, and upgraded local `yt-dlp[default]` to `2026.11.23` (`yt-dlp-ejs 0.8.0`).

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`) and unit assertions (`_resolve_player_clients()`, `_build_ydl_opts()`, Flask `test_client().get('/api/health')` returning `js_runtimes: ['node']`, `yt_dlp_version: '2026.11.23'`) passed.
- Real E2E `downloader.download_media("https://youtu.be/-gQUPWstYDI", mode="mp3", quality="128")` succeeded and produced a valid `.mp3` file (`4,532,013` bytes).

## [2026-11-27] Cloud YouTube Diagnostics, Cookies Validation & Proxy Support

### Problem
- On Render cloud deployment, YouTube extraction returned only `Failed to extract any player response`, hiding underlying per-client warnings (`report_warning` in `yt-dlp`'s `_video.py`) and offering no visibility into whether `YTDLP_COOKIES_B64` loaded properly.

### Root Cause Analysis (RCA)
1. `downloader.py` set `no_warnings: True` and `quiet: True` with no logger hook, suppressing `yt-dlp`'s per-client warnings (cookie expiration, bot challenge, or PO token notices).
2. `YTDLP_COOKIES_B64` decoding lacked whitespace/BOM sanitization and Netscape format validation, and `/api/health` did not surface `cookies_loaded` or active `player_clients`.

### Corrective and Preventive Actions (CAPA)
1. Added `_YdlCaptureLogger` in `downloader.py` (sanitizing temp/cookie paths) and attached it to `get_video_info` and `download_media` so real `yt-dlp` warnings appear in both Render logs and API error responses.
2. Hardened `_resolve_cookies_status()` to strip whitespace/UTF-8 BOM, validate Netscape tab-separated cookie lines, and report safe status via `get_diagnostics()` in `/api/health` (plus `YTDLP_PROXY` support).
3. Preserved `94aa0a8`'s native `yt-dlp` client default and multi-JS runtime detection (`deno`, `node`, `bun`, `quickjs`).

## [2026-11-27] Option B: One-Click Cloudflare Mobile Bridge & QR Auto-Connect

### Problem
- Verified across both Render Singapore and Render Oregon (`mp3-to-uncle-us`) even with fresh `/robots.txt` cookies: YouTube consistently rejects `youtubei/v1/player` from Render datacenter IPs with `HTTP Error 403: Forbidden`, while local residential IP succeeds 100%.
- iPhone users cannot sideload a permanent free standalone `yt-dlp` app due to iOS sandbox & App Store 5.2.3 rules.

### Corrective and Preventive Actions (CAPA)
1. **Frontend `?api=` Auto-Connect (`static/js/script.js`)**: Added `applyApiParamFromUrl()` validating `https:` (or `http://localhost`/`127.0.0.1`) query params, persisting into `localStorage`, and cleaning the URL bar via `history.replaceState`.
2. **Bridge QR UI (`app.py`, `templates/bridge.html`)**: Added `/bridge` route validating `https://` tunnel URLs via `validate_url()` and rendering a local client-side QR Code + one-click copy links + iPhone Safari instructions.
3. **One-Click Launcher (`mobile_bridge.py`, `start_mobile_bridge.bat`)**: Automated Python detection, auto-download of official `cloudflared-windows-amd64.exe` into `bin/`, local Flask startup, quick Cloudflare Tunnel creation, and automatic browser QR launch.
4. **Docs (`DEPLOY.md`, `handoff.md`)**: Documented mobile bridge usage and Render `mp3-to-uncle-us` 24/7 TikTok configuration.

## [2026-11-27] Fix `start_mobile_bridge.bat` `cmd.exe` Parsing Error (CRLF & Pure ASCII)

### Problem
- Double-clicking `start_mobile_bridge.bat` failed in `cmd.exe` with `'"PY_CMD="' is not recognized`, `Unknown option: -%`, and `']' is not recognized`.

### Root Cause Analysis (RCA)
- `start_mobile_bridge.bat` was saved with Unix LF (`\n`) line endings, UTF-8 multi-byte Chinese characters, and parenthesized `if`/`for` blocks. Windows `cmd.exe` miscalculates batch file byte-seek offsets when LF is used with parenthesized blocks / multi-byte encodings, jumping mid-line on resumption.

### Corrective and Preventive Actions (CAPA)
1. Added `.gitattributes` (`*.bat text eol=crlf`) to enforce CRLF on all batch scripts permanently.
2. Rewrote `start_mobile_bridge.bat` using pure ASCII, flat `goto` labels (no parenthesized blocks), and strict CRLF (`\r\n`) line endings, with `--check` passthrough for non-interactive testing.
3. Added `--check` fast-path to `mobile_bridge.py` and verified directly via `cmd /c start_mobile_bridge.bat --check`.

## [2026-11-27] 3-Tier Mobile Bridge Tunnel Fallback (Cloudflare -> localhost.run -> Home Wi-Fi LAN)

### Problem
- Running `start_mobile_bridge.bat` succeeded on Python/Flask startup, then hit Cloudflare Quick Tunnel rate-limiting:
  `quick tunnel provisioning failed with status 429: [10000] Tunnelstore request failed`.

### Root Cause Analysis (RCA)
- `mobile_bridge.py` relied exclusively on Cloudflare Quick Tunnels (unauthenticated shared `trycloudflare.com` provisioning endpoint), crashing completely on transient `429` throttling.

### Corrective and Preventive Actions (CAPA)
1. Implemented a 3-tier fallback chain in `mobile_bridge.py`:
   - Tier 1: Cloudflare Quick Tunnel (`cloudflared`), with 1 retry after 3s on `429`.
   - Tier 2: Zero-signup HTTPS SSH tunnel via Windows built-in OpenSSH (`nokey@localhost.run` -> `lhr.life` / `lhr.rocks`).
   - Tier 3: Home Wi-Fi LAN direct access (`http://<LAN_IP>:5000`, binding Flask to `0.0.0.0`).
2. Updated `/bridge` (`app.py`) and `templates/bridge.html` with strict private-IP `LAN_URL_RE` validation and automatic LAN QR code fallback rendering.

## [2026-11-27] Local `.venv` (`yt-dlp[default]`) & ANSI/Network Error UX Polish

### Problem
- Desktop YouTube download hit `HTTP Error 403: Forbidden` (with raw ANSI escape codes `[0;31mERROR:[0m`), while iPhone on 4G reported `獲取資訊時發生網路錯誤` without showing which backend URL failed.

### Root Cause Analysis (RCA)
1. System Python 3.14 ran outdated `yt-dlp 2026.06.09` without `yt-dlp-ejs` (`yt_dlp[default]`), leaving Node.js unused for YouTube `n`-challenge solving.
2. `downloader.py` returned raw `str(err)` containing ANSI escape codes.
3. `script.js` hid the target backend URL on network errors, making it unclear whether mobile was calling a home LAN IP over 4G or a deleted cloud host.

### Corrective and Preventive Actions (CAPA)
1. Created project `.venv` and installed latest `yt-dlp[default]` (including `yt-dlp-ejs`) so `start_mobile_bridge.bat` automatically runs with up-to-date YouTube extractors and EJS support.
2. Added `ANSI_RE` stripping to `_YdlCaptureLogger._sanitize()` and `_format_ydl_error()` in `downloader.py`.
3. Updated `static/js/script.js` network error handlers to include the target backend URL.

## [2026-11-27] Save-Location Display, Inline Media Preview & Native Share UX

### Problem
- Mobile/desktop users could not see where downloaded files were saved on their device or easily locate/play downloaded MP3/MP4 files on iOS Safari.

### Corrective and Preventive Actions (CAPA)
1. **`app.py`**: Added `local_path` in `/api/progress/<job_id>` exclusively for localhost requests (`127.0.0.1` / `::1` in local mode) and added `?inline=1` support in `/api/files/<job_id>` for browser `<audio>`/`<video>` preview playback.
2. **`templates/index.html`, `static/css/style.css`, `static/js/script.js`**: Added `.save-meta-box` showing exact filename and OS-specific save path (iPhone/iPad Files app, Android Download, macOS Finder, Windows Downloads + localhost path), inline HTML5 audio/video preview player, and Web Share API (`navigator.share` with `files`) button to save directly into iOS Files / Photos.

## [2026-11-27] Fixed QR Code / URL via Secret GitHub Gist Dynamic Pointer (Route A)

### Problem
- Free Cloudflare Quick Tunnels (`*.trycloudflare.com`) and `localhost.run` assign a fresh random HTTPS subdomain on every restart of `start_mobile_bridge.bat`, forcing iPhone/Android users to re-scan a new QR code every time the PC restarts.

### Root Cause Analysis (RCA)
- Home broadband lacks a static public IP + trusted TLS certificate by default, while embedding transient tunnel origins in `?api=` ties the QR code lifetime to a single tunnel process.

### Corrective and Preventive Actions (CAPA)
1. **`mobile_bridge.py`, `.gitignore`**: Added `sync_fixed_bridge_gist()` using a Secret GitHub Gist (`audiostudio_bridge.json`, resolved via `GITHUB_GIST_TOKEN`, `.bridge_config.json`, or `gh auth token`). On startup it creates or `PATCH`es the same Gist with the active tunnel URL (`status: "online"`), and marks `status: "offline"` on clean shutdown; ignored `.bridge_config.json` in `.gitignore`.
2. **`app.py`, `templates/bridge.html`**: Validated `gist` query param against `GIST_ID_RE` and prioritized the permanent URL (`?bridge=<gist_id>`) for QR rendering.
3. **`static/js/script.js`, `static/sw.js`**: Added `getSavedBridgeGistId()` (retaining `?bridge=` in the URL so iOS "Add to Home Screen" PWAs preserve the fixed pointer across isolated Safari/PWA storage), `resolveBridgeFromGist()`, automatic self-healing reconnection inside `apiFetch()` (with 10s cooldown and polling opt-out), offline detection, and bumped Service Worker cache to `audiostudio-v3`.

## [2026-11-27] Auto-Reconnect Watchdog for Host Outages & Zombie Tunnels

### Problem
- Previously `mobile_bridge.py` blocked on `tunnel_proc.stdout.readline()` and exited as soon as the tunnel process died during prolonged internet outages or PPPoE IP changes, leaving the host server offline without recovery until manual restart.

### Corrective and Preventive Actions (CAPA)
1. **`mobile_bridge.py`**: Added daemon stdout draining (`_drain_stream`), external tunnel probe (`check_endpoint_health` checking `/api/health`), internet pre-check (`has_internet_connectivity`), and `_watchdog_step()` in `main()`:
   - Monitors both Flask and tunnel processes in a 1s non-blocking loop; automatically restarts Flask if crashed and rebuilds the tunnel immediately when `tunnel_proc` exits.
   - Runs a periodic `/api/health` probe (`HEALTH_CHECK_INTERVAL = 60s`); 3 consecutive failures trigger zombie tunnel termination and automatic rebuild.
   - Uses exponential backoff (`5s` up to `60s`) while offline, re-syncs the recovered tunnel URL to the same Secret GitHub Gist once online, and never re-opens duplicate browser tabs.


## [2026-11-27] Dead Code, Outdated Artifact & Documentation Cleanup (MECE Audit)

### Requirement
- Remove dead code, duplicated definitions/config entries, outdated local build artifacts, and synchronize documentation/UI copy with the current architecture.

### Root Cause Analysis (RCA)
1. Incremental feature additions left unused helpers (`_resolve_cookies_file` in `downloader.py`), duplicated constants/imports (`ANSI_RE` across `downloader.py`/`app.py`/`mobile_bridge.py`, `from threading import Timer` in `app.py`), unused template context args (`gist_id`, `pages_url`), unused frontend tokens (`--glass-border` in `style.css`, `placeholder` translation key in `script.js`), and duplicate `.gitignore` entries (`build/`, `dist/`, `downloads/`).
2. `templates/index.html`, `DEPLOY.md`, `handoff.md`, and `DEV_LOG.md` still contained outdated Hugging Face Spaces references, a duplicated initial log section, and pre-bridge/pre-watchdog status notes.
3. Stale untracked/ignored local artifacts (`AudioStudio.spec` from 2026-05-22, `dist/AudioStudio.exe` from 2026-10-04, and `__pycache__/`) remained on disk.

### Corrective and Preventive Actions (CAPA)
1. **Dead Code & SSOT Deduplication**: Removed `_resolve_cookies_file()` from `downloader.py`, shared `downloader.ANSI_RE` across `app.py` and `mobile_bridge.py`, removed `from threading import Timer` and unused `/bridge` template args in `app.py`, and pruned unused `placeholder` keys (`static/js/script.js`) and `--glass-border` tokens (`static/css/style.css`).
2. **Config & UI Alignment**: Deduplicated `.gitignore`, added `.bridge_config.json` to `.dockerignore`, replaced outdated Hugging Face references in `templates/index.html` with Render / Home Mobile Bridge guidance, and bumped `static/sw.js` cache to `audiostudio-v4`.
3. **Documentation & Artifact Cleanup (MECE)**: Removed duplicated lines 1–36 in `DEV_LOG.md`, updated `DEPLOY.md` (3-tier tunnel fallback, Secret Gist fixed QR, watchdog, inline preview & native share) and `handoff.md`, and deleted `AudioStudio.spec`, `dist/`, and `__pycache__/` while preserving `bin/` and `downloads/`.

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`, `mobile_bridge.py`), `node --check` (`config.js`, `script.js`, `sw.js`), `manifest.json` parse, and `deploy.yml` Jinja substitution check: all passed.
- Flask `test_client()` & SSOT assertions (`ALL_RUNTIME_CHECKS_PASSED`) + `start_mobile_bridge.bat --check` (`MOBILE_BRIDGE_CHECK_OK`): all passed.

## [2026-11-27] Migrate GitHub Pages Deployment to Official GitHub Actions

### Requirement
- Retire the build-artifact branch `gh-pages` so the repository keeps a single `main` branch, migrating deployment to official GitHub Actions Pages.

### Root Cause Analysis (RCA)
- `.github/workflows/deploy.yml` previously used `peaceiris/actions-gh-pages@v3`, which pushes generated static files into a separate `gh-pages` branch on every `main` push, preventing deletion of `gh-pages`.

### Corrective and Preventive Actions (CAPA)
1. Updated `.github/workflows/deploy.yml` to use `actions/configure-pages@v5`, `actions/upload-pages-artifact@v3`, and `actions/deploy-pages@v4` with `pages: write` / `id-token: write` permissions, `concurrency` protection, and `touch public/.nojekyll`.
2. Updated `DEPLOY.md` to document setting **Settings → Pages → Build and deployment → Source** to **GitHub Actions**.

### Verification (PDCA Check)
- `yaml.safe_load` parsed `.github/workflows/deploy.yml` cleanly (`YAML_PARSED_OK`) with all required permissions/steps and no `peaceiris/actions-gh-pages` references.
- Local simulation of `Prepare Static Files` (`index.html` Jinja substitution, `sw.js`, `favicon.ico`, `.nojekyll`, `config.js` JSON parse, and `node --check`) passed (`PAGES_BUILD_SIMULATION_OK`).

## [2026-11-27] Share-Text URL Extraction, Xiaohongshu Canonicalization & Automatic Cloud Fallback

### Requirement
- Allow users to paste raw Xiaohongshu share text (`https://xhslink.cn/... 複製後開啟小紅書查看筆記`) directly and download Xiaohongshu videos cleanly, even when their browser is bound to a Taiwan home bridge whose DNS intercepts `xiaohongshu.com` with a self-signed certificate.

### Root Cause Analysis (RCA)
1. **Share-Text Pollution**: Pasting App share text included trailing Chinese copy around the URL, causing `yt-dlp` and `validate_url` to process non-URL text.
2. **Overseas `rednote.com/login` Redirect**: `xhslink.cn` short links redirect overseas cloud IPs (e.g., Render US) to `www.rednote.com/login?redirectPath=...`, which `yt-dlp`'s `XiaoHongShuIE` rejects as `Unsupported URL`, even though the canonical `www.xiaohongshu.com/discovery/item/<id>?xsec_token=...` URL succeeds with HTTP 200.
3. **Local DNS Interception**: Normal browsers bound via `localStorage` to the Taiwan home bridge hit local DNS interception (`self-signed certificate`) for `xiaohongshu.com` / `xhslink.cn`.

### Corrective and Preventive Actions (CAPA)
1. **`downloader.py`, `app.py`**:
   - Added `extract_media_url()` to extract the first clean HTTP/HTTPS URL from share text while keeping `validate_url()` strict (and rejecting whitespace anywhere in the URL).
   - Added `_canonicalize_xiaohongshu_url()` and `_resolve_xiaohongshu_url()` inside `_clean_url()` with manual redirect inspection and per-hop `validate_url()` SSRF checks, converting `xhslink.cn`/`xhslink.com` and `rednote.com/login?redirectPath=...` to canonical `www.xiaohongshu.com` URLs preserving `xsec_token`/`xsec_source`.
2. **`static/js/script.js`, `static/sw.js`**:
   - Added `extractFirstUrl()` on Paste and Analyze, plus per-video automatic cloud fallback (`apiBaseOverride: cfg.apiBaseUrl`) when a Xiaohongshu URL hits `CERTIFICATE_VERIFY_FAILED` / `self-signed certificate` on a bridge/custom backend without altering `localStorage` or YouTube routing.
   - Bumped `CACHE_NAME` in `static/sw.js` to `audiostudio-v5`.

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`, `mobile_bridge.py`) and `node --check` (`config.js`, `script.js`, `sw.js`): passed.
- Unit, security/SSRF redirect, and Flask `test_client()` checks (`ALL_XHS_BACKEND_CHECKS_PASSED`) + JS helper checks (`ALL_XHS_FRONTEND_CHECKS_PASSED`): all passed.

## [2026-11-28] Fix Unknown Duration, Indeterminate Download Progress, 4G Polling & iOS Share Gesture Timeout

### Requirement
- Fix four user-reported UX/reliability issues observed on iPhone 4G / Xiaohongshu downloads:
  1. Duration showing `"Unknown"` when metadata lacks top-level `duration` (`formats[].duration` only).
  2. Download progress bar/percentage stuck or uninformative when `yt-dlp` lacks `total_bytes` or is running FFmpeg postprocessing.
  3. 4G mobile polling failing prematurely after 3 transient network hiccups (`1000ms * 3`).
  4. iOS Safari Share button stuck on `"載入中..."` during file download and then falsely reporting `"此瀏覽器不支援直接分享檔案"` when the `fetch()` duration exceeds Safari's user-gesture expiration window (`NotAllowedError`).

### Root Cause Analysis (RCA)
1. `downloader.py` read only `info_dict.get("duration")` and `info_dict.get("duration_string", "Unknown")` without inspecting `requested_formats`/`formats` or backfilling from `<audio>`/`<video>` `loadedmetadata`.
2. `app.py` parsed only `_percent_str` and omitted `downloaded_bytes`, `total_bytes`, `speed`, `eta`, and `postprocessor_hooks`, while `script.js` collapsed missing `prog.progress` to `0%`.
3. `script.js` treated all non-`AbortError` exceptions from `navigator.share()` as `share_unsupported`, masking iOS `NotAllowedError` after slow `fetch()`, and did not expose `Content-Length` in CORS for download progress.

### Corrective and Preventive Actions (CAPA)
1. **`downloader.py`**: Added `_format_duration()` and `_extract_duration()` (checking top-level, `requested_formats`, and `formats`) for both `get_video_info()` and `_duration_filter`, plus `postprocessor_hook` support in `download_media()`.
2. **`app.py`**: Added `Content-Length` to `CORS(..., expose_headers=...)`, `_extract_progress_metrics()` (`downloaded_bytes`, `total_bytes`, `speed`, `eta`, `fragment_index/count` fallback), `pp_hook`, and extended `/api/progress/<job_id>` payload.
3. **`static/js/script.js`, `static/sw.js`**:
   - Increased polling resilience (`POLL_INTERVAL_MS = 1500`, `MAX_POLL_ERRORS = 8`), added live `MB / total · speed · ETA` display, FFmpeg stage text, and `<audio>`/`<video>` `loadedmetadata` duration backfill.
   - Streamed `shareFileBtn` file fetch with live percentage/MB feedback, cached `lastReadyFile`, and handled iOS `NotAllowedError` by prompting a clean second tap (`檔案已就緒，再點一次立即分享`) without falsely claiming share is unsupported.
   - Bumped `CACHE_NAME` in `static/sw.js` to `audiostudio-v6`.

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`, `mobile_bridge.py`) and `node --check` (`config.js`, `script.js`, `sw.js`): passed.
- Unit, CORS, and Flask tests (`ALL_PROGRESS_DURATION_BACKEND_CHECKS_PASSED`, `ALL_PROGRESS_DURATION_FRONTEND_CHECKS_PASSED`, `ALL_XHS_BACKEND_CHECKS_PASSED`, `ALL_XHS_FRONTEND_CHECKS_PASSED`): all passed.

## [2026-11-28] Fix GitHub Pages Artifact Race by Splitting `build` and `deploy` Jobs

### Problem
- `Deploy to GitHub Pages` Run `46097157716` failed twice in `actions/deploy-pages@v4` with `Found 0 artifact(s)` / `No artifacts named "github-pages" were found for this workflow run`.

### Root Cause Analysis (RCA)
- Log timestamps from Run `46097157716` showed `actions/upload-pages-artifact@v3` finalized artifact `15243867467` at `02:21:28.841Z`, and `actions/deploy-pages@v4` inside the same `build-and-deploy` job queried the GitHub Artifacts API only 270ms later (`02:21:29.111Z`), hitting GitHub's eventual-consistency indexing lag.

### Corrective and Preventive Actions (CAPA)
- Split `.github/workflows/deploy.yml` into separate `build` and `deploy` (`needs: build`) jobs following GitHub's official Pages workflow structure so the build job completes and artifact metadata propagates before `actions/deploy-pages@v4` starts.

### Verification (PDCA Check)
- Parsed `.github/workflows/deploy.yml` with `yaml.safe_load` and asserted `build`/`deploy` job split, `needs: build`, `environment: github-pages`, and step placement (`SPLIT_WORKFLOW_YAML_OK`).

## [2026-11-28] Prevent Windows Port-5000 Shadowing in Mobile Bridge

### Problem
- Launching `start_mobile_bridge.bat` opened `http://127.0.0.1:5000/bridge?...` in the browser and hit `404 Not Found`.

### Root Cause Analysis (RCA)
- An older portable `AudioStudio.exe` instance (`C:\Users\3kids\Desktop\AudioStudio.exe`) was already running in the background and bound specifically to `127.0.0.1:5000`.
- `mobile_bridge.py` launched `app.py` on `0.0.0.0:5000` without checking whether `127.0.0.1:5000` was already occupied; on Windows, `127.0.0.1:5000` shadows `0.0.0.0:5000`, so both `/api/health` (returning 200 from the stale `AudioStudio.exe`) and `/bridge` (returning 404) were intercepted by the old binary.

### Corrective and Preventive Actions (CAPA)
- **`mobile_bridge.py`**:
  1. Added `_is_port_available()` (probing `127.0.0.1` reachability plus exclusive binds on both `127.0.0.1` and `0.0.0.0` with `SO_EXCLUSIVEADDRUSE`) and `select_available_port()` in `main()` to automatically select a clean port (`5001+`) when `5000` is occupied.
  2. Updated `wait_for_local_server()` to verify both `/api/health` and `/bridge` return HTTP 200 and fail fast if the Flask child process exits early.

### Verification (PDCA Check)
- Stopped the stale background `AudioStudio.exe` processes (`PID 1476`, `2340`, `3728`) and confirmed `http://127.0.0.1:5000/api/health` (`js_runtimes: ["node"]`) and `http://127.0.0.1:5000/bridge` both returned `HTTP 200`.
- `py_compile mobile_bridge.py`, socket shadowing & early-exit unit checks (`ALL_BRIDGE_PORT_CHECKS_PASSED`), and `mobile_bridge.py --check` (`MOBILE_BRIDGE_CHECK_OK`): all passed.

## [2026-11-28] Rebuild Portable `AudioStudio.exe` & Bundle `yt_dlp_ejs` in Release Workflow

### Requirement
- Rebuild the Windows portable executable `AudioStudio.exe` with all latest fixes (native YouTube client + JS runtime detection, Xiaohongshu support, live progress/duration/4G resilience, `/bridge` route) and update the Desktop copy.

### Root Cause Analysis (RCA)
- `.github/workflows/release-windows.yml` invoked `PyInstaller` without `--collect-all yt_dlp_ejs`, risking omission of `yt_dlp_ejs/yt/solver/core.min.js` and `lib.min.js` needed for YouTube JS challenge solving, while local `bin/` also contained `cloudflared.exe` (55.5 MB) for the mobile bridge.

### Corrective and Preventive Actions (CAPA)
1. Updated `.github/workflows/release-windows.yml` to pass `--collect-all yt_dlp_ejs` during PyInstaller packaging.
2. Rebuilt `dist/AudioStudio.exe` cleanly locally (`106,556,805` bytes, SHA256 `4ae6e43ce1f3eee3499253ea448bb5657cdbdabc9e818371f4f23603a923da5e`), explicitly bundling `bin/ffmpeg.exe` and `bin/ffprobe.exe` while excluding `cloudflared.exe`, and cleaned temporary `build/` and `AudioStudio.spec`.

### Verification (PDCA Check)
- `.github/workflows/release-windows.yml` YAML assertion (`RELEASE_WORKFLOW_YAML_OK`) passed.
- `CArchiveReader` TOC check (`EXE_ARCHIVE_TOC_OK 789`) confirmed `core.min.js`, `lib.min.js`, `ffmpeg.exe`, and `ffprobe.exe` are bundled without `cloudflared.exe`.
- Live smoke test of `dist/AudioStudio.exe` on port `5099` (`EXE_LIVE_SMOKE_TEST_OK`) verified `/api/health` (`ffmpeg: true`, `js_runtimes: ["node"]`, `yt_dlp_version: "2026.11.23"`), `/`, `/bridge`, and `/sw.js` (`audiostudio-v6`).
- Synced to `C:\Users\3kids\Desktop\AudioStudio.exe` with matching SHA256 (`DESKTOP_SYNC_OK`).

## [2026-11-28] PWA Native-Like Upgrades (`share_target`, `?url=` Auto-Analyze & Background Job Resume)

### Requirement
- Enhance the existing PWA into a native-like mobile experience with:
  1. Direct system share integration (Android Web Share Target + iOS Shortcuts via `?url=` / `?text=` auto-analysis).
  2. Automatic progress resume after switching apps or reloading the PWA on iOS/Android.

### Root Cause Analysis (RCA)
1. `static/manifest.json` lacked `share_target`, and `static/js/script.js` did not parse incoming `?url=` / `?text=` / `?title=` query parameters on startup.
2. Active download `job_id` lived only in JS memory (`activePollTimer`), so iOS Safari suspending/reloading the PWA page lost the active download state and required restarting from scratch.

### Corrective and Preventive Actions (CAPA)
1. **`static/manifest.json`**: Added `share_target` (`action: "../"`, `method: "GET"`, `params: { title, text, url }`) for Android Chrome PWA share-sheet integration.
2. **`static/js/script.js`, `static/sw.js`**:
   - Added `consumeSharedUrlFromQuery()` to extract URLs from `?url=` / `?text=` / `?title=` while preserving `?bridge=` in the URL bar, auto-triggering analysis once bridge/backend initialization completes.
   - Added `saveActiveJob()`, `loadActiveJob()` (20-minute TTL), `clearActiveJob()`, `startJobPolling()` with `pollInFlight` overlap guard, `visibilitychange` instant wake-up polling, and double-call protection in `setLoadingState()`.
   - Bumped Service Worker cache in `static/sw.js` to `audiostudio-v7`.
3. **`DEPLOY.md`**: Documented Android Share Target, iOS Shortcuts one-tap share setup, and background progress resume.

### Verification (PDCA Check)
- `node --check` (`config.js`, `script.js`, `sw.js`), Node.js unit suite (`ALL_PWA_FEATURE_CHECKS_PASSED`), and Flask `test_client()` checks (`FLASK_PWA_CHECKS_PASSED`): all passed.

## [2026-11-28] Follow-Up Dead Code, Outdated Doc & Duplicate Artifact Cleanup (MECE Audit)

### Requirement
- Remove newly accrued dead JS fields/translations, outdated documentation references, and the duplicate local `dist/` executable copy while preserving `.bridge_config.json` and `bin/`.

### Root Cause Analysis (RCA)
1. Replacing `processing` status copy with `converting` in `static/js/script.js` left `translations.en.processing` and `translations.zh.processing` unreferenced, and `saveActiveJob()` stored an unused `apiBase` field alongside `apiBaseOverride`.
2. `handoff.md` still reflected 2026-11-27 pre-cleanup status (`v1.0.0`, `audiostudio-v4`), and `DEPLOY.md` still showed the retired `mp3-to-uncle.onrender.com` example.
3. After copying `AudioStudio.exe` to Desktop and publishing GitHub Release `v1.1.0`, `dist/` (106.5 MB) remained as a redundant local duplicate.

### Corrective and Preventive Actions (CAPA)
1. **`static/js/script.js`, `static/sw.js`**: Removed `translations.*.processing` and unused `apiBase` in `saveActiveJob()`, and bumped `CACHE_NAME` to `audiostudio-v8`.
2. **`DEPLOY.md`, `handoff.md`**: Replaced the retired Render example in `DEPLOY.md` with a placeholder URL and updated `handoff.md` to reflect the current single-`main` Pages, Render US, Mobile Bridge, `v1.1.0`, and PWA state.
3. **Local Artifact Cleanup**: Deleted `dist/` while preserving `.bridge_config.json` and `bin/`.

### Verification (PDCA Check)
- `node --check` (`config.js`, `script.js`, `sw.js`), JS unit suites (`ALL_PWA_FEATURE_CHECKS_PASSED`, `ALL_PROGRESS_DURATION_FRONTEND_CHECKS_PASSED`, `ALL_XHS_FRONTEND_CHECKS_PASSED`), and Flask `test_client()` checks (`ALL_FOLLOWUP_CLEANUP_CHECKS_PASSED`): all passed.

## [2026-11-28] Xiaohongshu Image Note Download — Feasibility Audit & Implementation Plan

### Requirement
- User requested adding support for downloading Xiaohongshu image notes ("能否增加下載小紅書的圖片的功能"), and instructed to draft an implementation plan and update `handoff.md` and `DEV_LOG.md` first before writing code.

### Root Cause Analysis (RCA)
1. **Why Xiaohongshu image notes currently fail**: Inspected installed `yt_dlp/extractor/xiaohongshu.py` (`XiaoHongShuIE`). `XiaoHongShuIE._real_extract()` fetches `www.xiaohongshu.com/(explore|discovery/item)/<id>` and parses `window.__INITIAL_STATE__` (`note.noteDetailMap[id].note`) via `yt_dlp.utils.js_to_json`. It builds `formats` solely from `note.video.media.stream`; pure image notes (`type == "normal"`) have empty `formats`, causing `yt-dlp` extraction to fail even though every high-resolution image URL (`urlDefault`, `urlPre`, `infoList`, dimensions, `livePhoto` flags) is already present under `note.imageList`.
2. **Reusable existing pipeline**: `downloader.py` already handles share-text URL extraction (`extract_media_url()`), SSRF checks (`validate_url()`), `xhslink.cn` & overseas `rednote.com/login?redirectPath=...` canonicalization (`_resolve_xiaohongshu_url()`), and FFmpeg availability (`has_ffmpeg()`). Frontend `static/js/script.js` already implements automatic Render cloud fallback (`currentApiBaseOverride`) when local Taiwan ISP DNS intercepts `xiaohongshu.com` with self-signed certificates.
3. **Security & UX constraints identified**:
   - Browser direct loading of `xhscdn.com` can hit Referer/hotlink/CORS blocks; backend must expose a **token-scoped** image proxy (`GET /api/xhs-image/<gallery_token>/<index>`) backed by server-side CDN host allowlisting rather than an arbitrary-URL open proxy.
   - Xiaohongshu often serves WebP images; iOS Photos and older Windows viewers prefer JPG (convertible via existing FFmpeg).
   - iOS Safari blocks multi-file simultaneous downloads, requiring ZIP packaging and/or Web Share (`navigator.share`).

### Planned Architecture & Pending Decisions
- **`downloader.py`**: Add XHS CDN allowlist, `_extract_xhs_note_state()`, `get_xhs_images_info()` (integrated cleanly into `get_video_info()` with `media_type: "images"` vs `"video"`), and `download_xhs_images()` supporting single-image or ZIP output, optional FFmpeg JPG conversion, per-image progress hooks, and strict index/count/byte bounds.
- **`app.py`**: Issue short-lived `gallery_token` on image note `POST /api/info`, add `GET /api/xhs-image/<gallery_token>/<int:index>` token-scoped proxy, extend `POST /api/download` (`mode="images"`), and register `.zip`/image MIME types in `serve_file()`.
- **`templates/index.html`, `static/css/style.css`, `static/js/script.js`, `static/sw.js`**: Add responsive `#imageGallerySection` (2 cols mobile 375px / 3 cols desktop, 4px spacing, Color Master Palette, `>= 44x44px` targets), selection & single/ZIP download + Web Share integration preserving `currentApiBaseOverride`, and bump `CACHE_NAME` to `audiostudio-v9`.
- **Open Decisions Awaiting User Confirmation**:
  1. Download & preview mode (Gallery preview + single save/share + ZIP vs single-only vs ZIP-only).
  2. Output image format (FFmpeg auto-convert to JPG vs keep original WebP).
  3. Scope for Xiaohongshu Live Photos (static images in Phase 1 vs also downloading Live Photo MP4s).

### Status
- Feasibility verified, plan artifact (`xhs_image_download_plan.md`) created, and `DEV_LOG.md` / `handoff.md` updated. Implementation intentionally paused pending user confirmation of the plan and 3 design choices.

## [2026-11-28] Xiaohongshu Image Note Download — Implementation & Verification

### Requirement
- User confirmed all three recommended choices and explicitly set Q2 default to PNG (the earlier plan artifact said JPG): grid preview with per-image save/share plus one-click ZIP, FFmpeg PNG output with an original-file toggle, and static images only in phase 1.

### Design
- Data shape: `XhsImage {index, url, width, height, is_live_photo}` -> `XhsGallery {note_id, title, images, gallery_token}` -> image job `{mode: "images", image_indices, image_format}`.
- `downloader.py` parses `window.__INITIAL_STATE__` through yt-dlp's own `_download_webpage` / `_search_json` / `js_to_json`, reusing configured cookies, proxy, and canonical Xiaohongshu URLs. Image URLs are restricted to `xhscdn.com` / `ci.xiaohongshu.com`, with redirects disabled, a Referer header, a 20 MB per-image cap, and a 30-image cap.
- `app.py` issues a 30-minute `gallery_token`. The proxy endpoint resolves only server-side images by token plus index. Invalid tokens, indices, and formats return 404 or 400. `mode="images"` reuses the existing 202 plus job-polling pipeline.
- The frontend renders a responsive gallery, applies `currentApiBaseOverride` to thumbnails and all image requests, and keeps the iOS two-tap native share flow.

### Verification (PDCA Check)
- `py_compile` (`app.py`, `downloader.py`) and `node --check` (`config.js`, `script.js`, `sw.js`) passed.
- A synthetic `window.__INITIAL_STATE__` parsed to two allowlisted images, and the hostile CDN URL was rejected. Real FFmpeg converted a generated WebP to a valid PNG. The ZIP contained `01.png` and `02.png`, single-image output was a valid PNG, and negative, out-of-range, and non-integer indices were rejected.
- Flask `test_client()` verified gallery token issuance, PNG/original proxy MIME types, 404/400 guards, a `202 -> ready` image job, ZIP MIME on `/api/files`, and unchanged video-info behavior. Frontend structure assertions and service worker `audiostudio-v9` passed.

### Status
- Implementation and local verification complete. Pending user permission for `git commit` / `git push` and a live Xiaohongshu URL smoke test after deployment.

## [2026-11-29] MP4 silent audio and TikTok photo posts
- Need: downloaded MP4 had no sound; TikTok /photo/ links failed with 'Unsupported URL'.
- RCA: (1) bv*+ba picked Opus audio, which many players cannot play inside MP4; (2) yt-dlp does not support image posts.
- CAPA: prefer m4a audio and re-encode merged audio to AAC; add gallery-dl fallback (download_tiktok_slideshow) that renders images+music into MP4 via ffmpeg.
- Verified: offline render with mocked gallery-dl gives h264+AAC, 1080x1920, 9s for 3 images. NOT verified: real TikTok network fetch, real YouTube silent-audio fix.

## [2026-12-03] Rebuild Portable `AudioStudio.exe` (`1ead063`) with Lean `FFmpeg 8.1.1-essentials`

### Requirement
- Sync `.venv` dependencies (`requirements.txt` + `pyinstaller`) and rebuild Windows portable `dist/AudioStudio.exe` from current `main` (`1ead063`: Xiaohongshu image note gallery/ZIP + TikTok photo slideshow via `gallery-dl` + AAC MP4 audio fix) without inflating executable size.

### Root Cause Analysis (RCA) & CAPA
1. Initial build bundled local WinGet `FFmpeg 8.1.1-full_build` (`~217 MB` each for `ffmpeg.exe`/`ffprobe.exe`), bloating `dist/AudioStudio.exe` to `199,069,779` bytes (`189.8 MB`) because `gyan.dev` `essentials` CDN throttled at ~150 KB/s.
2. Extracted the clean `ffmpeg version 8.1.1-essentials_build-www.gyan.dev` `bin/ffmpeg.exe` (`101,457,920` bytes) and `bin/ffprobe.exe` (`101,251,072` bytes) from the existing Desktop executable into git-ignored `bin/` and rebuilt `dist/AudioStudio.exe` (`--add-binary` only those two binaries, excluding `bin/cloudflared.exe`).
3. Rebuilt `dist/AudioStudio.exe` down to `99,998,204` bytes (`~95.4 MB`, SHA256 `bfb396b6633dd55a177feee4bd02ee5afde75f903990084ebe1981376e07642e`) and generated `dist/AudioStudio.exe.sha256`, cleaning temporary `build/` and `AudioStudio.spec`.

### Verification (PDCA Check)
- Archive inspection (`CArchiveReader`): `EXE_ARCHIVE_TOC_OK toc_entries=517 pyz_entries=2220` confirmed `bin/ffmpeg.exe`, `bin/ffprobe.exe`, `yt_dlp_ejs` (`core.min.js`, `lib.min.js`), and `gallery_dl` are bundled without `cloudflared.exe`.
- Live smoke test (`dist/AudioStudio.exe` on `127.0.0.1:5099`): `EXE_LIVE_SMOKE_TEST_OK` verified `/api/health` (`status: "ok"`, `ffmpeg: true`, `js_runtimes: ["node"]`, `mode: "local"`, `yt_dlp_version: "2026.11.23"`), `/` (`imageGallerySection`, `imageGalleryGrid`), `/bridge`, and `/sw.js` (`audiostudio-v9`).

