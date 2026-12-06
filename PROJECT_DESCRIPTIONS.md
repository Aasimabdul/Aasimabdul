# GitHub About descriptions and repository topics

Use these short descriptions in each repository's GitHub **About → Description** field. Suggested topics are relevant repository topics, not keyword stuffing. These recommendations are based on the repository README/source inspected for this discovery pass; re-check each project's current release state before describing it as production-ready.

| Repository | Suggested About description | Suggested topics |
|---|---|---|
| [Plyra](https://github.com/Aasimabdul/plyra) | Minimal cross-platform media player for Android, Windows and Linux, built with libVLC. | `media-player`, `libvlc`, `android`, `windows`, `linux`, `open-source` |
| [NotesHub](https://github.com/Aasimabdul/Noteshub) | Flask-based student notes sharing web app with accounts, SQLite storage and document uploads. Prototype; review security before public deployment. | `flask`, `python`, `student-project`, `notes-sharing`, `sqlite`, `web-app` |
| [LostFind](https://github.com/Aasimabdul/Lostfind) | Flask lost-and-found web app prototype for posting and browsing lost or found items. | `flask`, `python`, `lost-and-found`, `sqlite`, `web-app` |
| [Smart City AI](https://github.com/Aasimabdul/smartcity-ai) | Node.js and Express smart-city dashboard demo with map-based infrastructure indicators and simulated incident data. | `nodejs`, `express`, `smart-city`, `leaflet`, `dashboard`, `demo` |
| [MuPlayer](https://github.com/Aasimabdul/Muplayer) | Offline Android music player with playlists, lyrics, equalizer, background playback and local library tools. | `android`, `music-player`, `kotlin`, `jetpack-compose`, `offline-first`, `media3` |
| [Nuvora](https://github.com/Aasimabdul/Nuvora) | Open-source online music discovery and player for Android, with separate Windows and Linux desktop clients. Provider playback is best-effort. | `music-player`, `music-discovery`, `android`, `kotlin`, `tauri`, `open-source` |
| [Veyra](https://github.com/Aasimabdul/Veyra) | Open-source Android browser prototype using GeckoView; desktop shells are early scaffolds and not yet production-ready. | `android-browser`, `geckoview`, `kotlin`, `browser`, `open-source`, `prototype` |
| [Nuvex VPN](https://github.com/Aasimabdul/Nuvex-VPN) | Lightweight Android VPN UI prototype in Kotlin. Live VPN gateways and working country servers are not implemented yet. | `android`, `vpn`, `kotlin`, `privacy`, `prototype` |
| [Folia](https://github.com/Aasimabdul/folia) | Offline Android document reader for PDFs, ebooks, office files, text, images and archives. | `android`, `document-reader`, `offline`, `privacy`, `kotlin`, `mupdf` |
| [Lumora](https://github.com/Aasimabdul/lumora) | Customisable Android standby clock with AMOLED-friendly themes, typography, backgrounds and optional notification previews. | `android`, `clock`, `standby-clock`, `kotlin`, `jetpack-compose`, `amoled` |
| [Fliq](https://github.com/Aasimabdul/filq) | Offline Android share-to-convert and rename tool for common image, PDF and office file formats. | `android`, `file-converter`, `offline`, `pdf`, `kotlin`, `utility` |
| [ZeroPad](https://github.com/Aasimabdul/Zeropad) | Android touch gamepad with a Windows companion for authenticated Wi-Fi or USB/ADB input; real hardware compatibility still needs testing. | `android`, `gamepad`, `windows`, `dotnet`, `kotlin`, `xinput` |
| [Beam](https://github.com/Aasimabdul/Beam) | Local-network DLNA/UPnP media receiver for Android, Windows and Linux with playback controls for compatible media. | `dlna`, `upnp`, `media-receiver`, `android`, `windows`, `linux` |
| [ShareNest](https://github.com/Aasimabdul/Sharenest) | Local-network file sharing over SMB, FTP, HTTP and DLNA/UPnP, with Android controls and desktop hosts. | `file-sharing`, `smb`, `ftp`, `dlna`, `android`, `local-network` |
| [RustPS2](https://github.com/Aasimabdul/Rps2) | Experimental Rust/Android learning project exploring early PS2-related CPU and interpreter concepts; not a playable emulator. | `rust`, `android`, `emulation`, `playstation-2`, `systems-programming`, `research` |
| [Castora](https://github.com/Aasimabdul/Castora) | Sender-only Android video caster with DLNA/UPnP discovery and Google Cast device selection for compatible receivers. | `android`, `video-casting`, `dlna`, `upnp`, `google-cast`, `kotlin` |

## Discoverability checklist

- Add the matching description and a small set of relevant topics to each repository's About panel.
- Keep the README's first paragraph consistent with that description.
- Add real screenshots or short GIFs only when they reflect the current build; give each image meaningful alt text.
- Link to the latest tested release, not an old hard-coded asset URL that may stop matching the current release.
- Keep release notes, platform support, build instructions and limitations current.
- Avoid claims such as “AI-powered”, “real-time”, “secure”, “production-ready”, or “works on all devices” unless the implementation and tests substantiate them.
- For web projects, publish a stable demo only after security review; add a clear demo/data disclaimer if any values are simulated.
- Once a public website exists, add a sitemap and search-engine verification, and request indexing. Indexing and search ranking are not guaranteed.
- Promote updates through relevant developer communities only when they match each community's rules; share useful demos and technical write-ups rather than repetitive link drops.
