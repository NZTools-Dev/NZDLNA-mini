# NZDLNA Mini — AI Agent & MCP Integration Guide (`v2.20.26.1215`)

**NZDLNA Mini** is a single-file (~265 KB) native Windows DLNA/UPnP media server for Smart TVs with built-in **GUI + CLI + MCP** support — zero Node.js, zero Python, zero installation required.

## 1. MCP Server Setup (`-mcp`)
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

### Available MCP Tools (6)
| Tool | Parameters | Description |
|---|---|---|
| `dlna_add_media` | `path` (required), `recursive?` (default `true`) | Adds a media file or scans a folder into the playlist. |
| `dlna_list_media` | *(none)* | Lists all media items currently in the playlist. |
| `dlna_clear_media` | *(none)* | Clears the playlist. |
| `dlna_start` | `port?`, `transcode?` (`off`\|`audio`\|`full`), `ffmpeg_path?` | Starts DLNA streaming & SSDP Smart TV discovery. |
| `dlna_stop` | *(none)* | Stops the DLNA server and sends `ssdp:byebye`. |
| `dlna_status` | *(none)* | Returns running state, descriptor URL, port, media count, and transcode mode. |

## 2. CLI Mode Reference
```powershell
NZDLNA.exe --add "D:\Movies" --transcode audio --start
NZDLNA.exe --add "D:\Movies" --port 49090 --headless
```

## Links
- **Official Page**: https://blog.nztools.dev/p/nzdlna-mini.html?lang=en
- **Support**: https://ko-fi.com/nztools
