# browser-harness Architecture

## Function & public port map

| Module | Source | Owner | Responsibility | Public port |
| --- | --- | --- | --- | --- |
| `cli-run` | `src/browser_harness/run.py`, `admin.py`, `helpers.py`, `mcp_cli.py`, `paths.py`, `telemetry.py`, `browser-harness` | Isabel (`bot-2e8ca15c`) | CLI runner, admin commands, MCP CLI bridge, and skill entrypoint | `browser-harness CLI` |
| `daemon` | `src/browser_harness/daemon.py` | Isabel (`bot-2e8ca15c`) | Persistent browser harness daemon managing CDP sessions | `browser-harness daemon` |
| `macos` | `src/browser_harness/macos.py` | Isabel (`bot-2e8ca15c`) | macOS Chrome approval-sheet matching and PID-targeted AX handling | `macOS Chrome approval adapter` |
| `auth-ipc` | `src/browser_harness/auth.py`, `_ipc.py` | Isabel (`bot-2e8ca15c`) | Local IPC transport and auth helpers between CLI and daemon | `local daemon IPC` |
| `media` | `src/browser_harness/recorder.py`, `video.py`, `video_render.py`, `video-template.html` | Isabel (`bot-2e8ca15c`) | Session recording and video rendering | `session media recorder` |

## Data-flow diagram

```
AI Harness / User
  │  browser-harness CLI (run.py / admin.py / mcp_cli.py)
  ▼
auth-ipc (_ipc.py / auth.py)
  ▼
daemon (daemon.py)
  ├──► macos (macos.py, Chrome approval-sheet & PID targeting)
  └──► media (recorder.py / video.py / video_render.py)
```
