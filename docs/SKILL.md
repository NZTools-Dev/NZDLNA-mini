---
name: nzdlna-mini
description: Stream local Windows videos, music, and SRT/SMI subtitles to Smart TVs using NZDLNA Mini (v2.20.26.1215) via MCP or CLI, including optional FFmpeg transcoding virtual folders.
---

# NZDLNA Mini Agent Skill

Use this skill when the user wants to watch local PC videos/movies (with SRT/SMI subtitles) on a Smart TV or DLNA media player over LAN/Wi-Fi.

## Preferred Method: MCP (`nzdlna-mini`)
1. Call `dlna_add_media` with `path` (file or folder) and `recursive: true`.
2. Call `dlna_start` with optional `port` and `transcode` (`off`, `audio`, or `full`).
3. Call `dlna_list_media` / `dlna_status` to inspect, `dlna_clear_media` to reset, and `dlna_stop` when finished.

## Fallback Method: CLI
- GUI + auto-start: `NZDLNA.exe --add "<folder_or_file>" --transcode audio --start`
- Headless mode: `NZDLNA.exe --add "<folder_or_file>" --headless`
