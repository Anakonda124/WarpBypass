# Changelog

All notable changes to this fork of [WarpBypass](https://github.com/BushHub/WarpBypass).

The fork continues the upstream version numbering. Everything up to **5.1.1** is the work of
[BUSH](https://github.com/BushHub); entries below are changes made in this fork.

## [5.2.6] — 2026-12-09

### Fixed

- **winws2 refused to start: "windivert: error opening filter: The parameter is
  incorrect."** Since 5.2.2 every port advertised in `conf.json` was merged into
  `--wf-tcp-out` / `--wf-udp-out`. Cloudflare started advertising 50 endpoints (one IP
  on 50 different ports: 854, 859, 864 … 8742), the filter grew to ~60 ports per
  direction, and WinDivert rejected it — which stops the engine before any strategy
  runs. Only the fixed port list (443, 500, 1701, 2408, 4443, 4500, 8095, 8443) goes
  into the filter now; the advertised ports are logged but never merged.
- Added a hard cap of 40 ports per filter direction, so a strategy with an unusually
  long port list can no longer make the engine unstartable.
- The endpoint **IPs** are still taken from `conf.json`: that is the part that matters
  for the ipset, and it stays small (50 endpoints collapse to a single `/32`).

## [5.2.5] — 2026-12-09

### Added

- **WARP protocol switch** — "Settings → Connection → WARP protocol": auto (client
  default), MASQUE or WireGuard. The client negotiates MASQUE (HTTP/3 or HTTP/2 over
  443) by default, and on some ISPs that handshake is passed badly: the tunnel reports
  "Connected" while TLS handshakes through it time out, so every site carried by the
  tunnel stops loading while direct traffic keeps working. WireGuard over UDP 2408 is
  the legacy path, and that is exactly what the masking profiles cover.

### Notes

- This is the setting to try first when one specific site stops opening through WARP
  while everything else works. The 5.2.4 change (never mask port 443) removes a real
  risk but is not by itself a cure for that symptom.

## [5.2.4] — 2026-12-09

### Fixed

- **Masking no longer touches port 443.** A MASQUE tunnel runs on exactly that port
  (HTTP/3 over UDP 443, HTTP/2 over TCP 443), and injecting fake segments into the
  tunnel's own TLS/QUIC stream can leave WARP reporting "Connected" while every site
  carried by it stops loading. Port 443 is now handled only by the normal strategies,
  which match their own hostlists and ipsets.
- Tunnel strategies are less aggressive: `repeats` 12 → 8 for UDP, 8 → 6 for TCP.

### Added

- **File log** in `%LOCALAPPDATA%\WarpBypass\logs\` (kept for 7 days):
  `warpbypass-YYYYMMDD.log` with the app start and settings, every winws2 start/stop,
  the exact command line (`winws2-cmd-<time>.txt`), winws2's own
  `winws2-stdout.log` / `winws2-stderr.log`, the WARP connect result and whether the
  engine was kept running.
- "Settings → System → Open the log folder".

## [5.2.3] — 2026-12-08

### Fixed

- Closing the console window with the X button while the tunnel was still coming up left
  WARP connected: the watchdog was created only after a successful connect, and the normal
  `finally` block never runs on a window close. The watchdog now starts before connecting,
  so any close — including mid-connect — disconnects the tunnel within about a second.

### Changed

- The strategy menu is sorted by family and number instead of by raw file name:
  `general`, `general (ALT)` … `(ALT14)`, `general (EXP)`, `general (FAKE TLS AUTO ALT)` …
  `(ALT4)`, `general (FAKE TLS AUTO)`, `general (SIMPLE FAKE ALT)` … `(ALT2)`,
  `general (SIMPLE FAKE)`. Before, `general (ALT10)` sat between `(ALT)` and `(ALT2)`, and
  the bare `general.bat` was last because a space sorts before a dot.
- `KeepBypass` ("Keep bypass after connecting") is now **off** by default: the engine stops
  once the tunnel is up, like in 5.1.x. Turn it on in "Settings → Connection" when a drop
  hours later has to reconnect with the masking already in place.

## [5.2.2] — 2026-12-05

### Fixed

- **The WARP profile was aimed at WireGuard only.** Current clients negotiate MASQUE
  (HTTP/3 over UDP 443, HTTP/2 over TCP 443) and never touch UDP 2408, so on such a setup
  the profile matched nothing at all. The port set now covers 443, 500, 1701, 2408, 4443,
  4500, 8095 and 8443, and all of them are opened for WinDivert as well.
- The WARP ipset no longer contains the wide CDN ranges `188.114.96.0/22` and
  `190.93.240.0/20`: ordinary sites live there, and their QUIC was colliding with the
  normal strategies. The exact endpoint is covered by a `/32` instead.

### Added

- The endpoint and its ports are read from the client config
  (`C:\ProgramData\Cloudflare\conf.json`) on every start. They are assigned per account
  and change on every re-registration, so any hard-coded list goes stale.
- `KeepBypass` setting — "Settings → Connection → Keep bypass after connecting", on by
  default. The engine is no longer stopped once the tunnel is up, so a drop hours later
  reconnects with the masking already in place. Turn it off to get the old behaviour back
  (engine only runs while connecting, less CPU and no permanent WinDivert).

## [5.2.1] — 2026-12-05

### Changed

- Branding belongs to the fork: the window title, the console title and the main menu no longer carry
  the original author's signature.
- Removed the original author's Telegram/Discord links and the author badge from both READMEs. The MIT
  licence does not require them, and they pointed at support channels that cannot help with this fork.
- `.github/workflows/comment.yml`: the automatic reply now mentions `winws2.exe` instead of `winws.exe`.

### Notes

- The attribution MIT does require is kept: `LICENSE` retains the original copyright and adds the
  fork's, and the script carries a short SPDX / "Based on ..." comment header.

## [5.2.0] — 2026-12-05

### Added

- **zapret 2.0 support.** `Flowseal/zapret-discord-youtube` 2.0.0 replaced the single-exe `winws.exe`
  with the `winws2.exe` engine and Lua strategies. WarpBypass now launches `winws2.exe` (falling back
  to `winws.exe` if an older cache is present) and understands the new strategy format.
- **Zapret for the WARP connection itself.** The general strategies only cover YouTube/Discord/Google,
  but the WARP client talks to Cloudflare on hosts that are in none of those lists, so on a Russian ISP
  the tunnel handshake was dropped before the tunnel existed. Three strategies are now added to the
  chosen profile:
  - `WARP API` — registration/connectivity over HTTPS (TCP 443) for `cloudflareclient.com`, `warp.plus`;
  - `WARP UDP` — the WireGuard tunnel on UDP 2408 (plus 500, 1701, 4500), limited to Cloudflare ranges;
  - `WARP TCP` — the TCP fallback of the tunnel.
  The WARP ports are also added to `--wf-tcp-out` / `--wf-udp-out`, otherwise WinDivert never sees them.
- `WarpAssist` config key and a "Settings → Connection → Zapret for WARP" switch (on by default).
- `CHANGELOG.md`.

### Changed

- Strategy parsing rewritten for zapret 2.x: caret continuations are joined, the calling `.bat` is no
  longer truncated at its first line, every `set "VAR=..."` is honoured, and variables exported by
  `service.bat` (`GameFilterTCP`, `GameFilterUDP`, `YoutubeWSProfile`, `YoutubeWSOptions`) are expanded
  through `load_game_filter` + `load_youtube_ws` + `load_user_lists`.
- `--template` / `--import` blocks are passed through instead of being dropped.
- Relative `--lua-init` paths (`..\lua\wssize-*.lua`) are resolved to absolute ones, so loading no longer
  depends on the working directory.
- Process handling everywhere follows `winws2` as well as `winws`: stop, job object, start detection,
  watchdog, `taskkill`.
- `Check-Updates` requires `bin\winws2.exe`, so a 5.1.x cache is refreshed instead of being reused.
- Self-update now points at this repository instead of `BushHub/WarpBypass`, otherwise a fork install
  would silently replace itself with the upstream build.

### Notes

- The "Russia direct" rule lists (`ru_bypass_domain.txt`, `ru_bypass_ip.txt`) still come from the
  original repository: they are plain data and stay fresh that way.
- `LICENSE` retains the original MIT copyright notice and adds the forks' modifications notice.

## Upstream baseline — 5.1.1

Forked from [`BushHub/WarpBypass`](https://github.com/BushHub/WarpBypass) at commit `b785dff`
("Fix WARP install failures and restore update checks (5.1.1)").
