# NZDLNA Mini

Ultra-lightweight (~265 KB) single-file **DLNA / UPnP media server** for Windows, built with Pure WinAPI + GDI+ + WinSock2 — now with built-in **CLI & Native MCP (`-mcp`)** support (zero Node.js / Python required).

Stream local PC movies, shows, and subtitles (`SRT`/`SMI`) directly to Samsung & LG Smart TVs without USB drives or heavy media servers.

## Features
- **Instant Smart TV Discovery**: Binds SSDP multicast to the active LAN NIC with clean `ssdp:byebye` on exit
- **Auto Subtitle Support**: Matches `SRT`/`SMI` files automatically with Samsung/LG `CaptionInfo.sec` headers
- **Optional FFmpeg Transcoding Virtual Folders**: `Audio Fix` & `Full Transcode` folders for unsupported TV audio/video codecs
- **Built-in CLI & Native MCP (`-mcp`)**: Connect directly to Claude Desktop, Cursor, Antigravity, or VS Code — see [docs/AI_MCP_GUIDE.md](docs/AI_MCP_GUIDE.md) and [docs/SKILL.md](docs/SKILL.md)
- **Tiny Single Portable EXE**: ~265 KB (32-bit) / ~343 KB (64-bit) — drag & drop, auto-saved `last.nzl` playlist, no install

## Quick MCP Setup
```json
{
  "mcpServers": {
    "nzdlna-mini": {
      "command": "C:\\Tools\\NZDLNA.exe",
      "args": ["-mcp"]
    }
  }
}
```

## Download & Links
- **GitHub Releases**: [Latest Release (`v2.20.26.1215`)](../../releases/latest)
- **Official Page**: https://blog.nztools.dev/p/nzdlna-mini.html?lang=en
- **NZ Mini Server Suite (HTTP / FTP / DLNA / WebDAV)**: https://blog.nztools.dev/p/nz-mini-server.html?lang=en
- **Support Development**: https://ko-fi.com/nztools
