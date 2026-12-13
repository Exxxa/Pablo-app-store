# Minecraft Java Server — Umbrel App

A Minecraft Java Edition server (`itzg/minecraft-server`) with a web control panel, packaged
as an Umbrel community app.

## What it does

- **Control & Console** — start / stop / restart with live progress, a clean-shutdown check
  after every stop, the live log with filters and search, RCON commands, online players,
  CPU / memory, a daily restart in your own time zone, and a recent-activity list.
- **Server Config** — server type (Vanilla, Paper, Purpur, Fabric, Forge, NeoForge, Modrinth
  modpack), the exact Minecraft version, the mod-loader version, memory; mods/plugins upload.
- **Worlds & Backups** — switch, rename, delete, download and import worlds; manual and
  automatic backups; restore (with a safety backup first).
- **Players & Properties** — whitelist, operators, bans, game rules, `server.properties`.

## Version safety

The world must never be upgraded by accident. Three layers make sure of it:

1. **`mc.env`** (in the app's data folder) is the single source of truth for how the server
   boots. The panel always writes an exact version, never `LATEST`.
2. **`mc-init`** runs before Minecraft on every start of the app (install, update, Umbrel
   restart). It reads the world's `level.dat` and pins `mc.env` to that version when it is
   floating or older than the world, pins the installed Fabric/Forge/NeoForge loader build,
   and repairs file ownership. Upgrades only pass when they were confirmed in the panel,
   which makes a backup first.
3. The **minecraft container's launcher** reads `mc.env` at *every* container start —
   including Docker restarting it after a power cut — and refuses `LATEST`/`SNAPSHOT` while a
   world exists.

What is pinned is the Minecraft version, not the Docker images. `itzg/minecraft-server` and the
panel image stay on `:latest`: each app update brings the newest server image (newest Java), so
you can move to any Minecraft version when you choose, and a newer image never changes the
Minecraft or loader version, which always comes from `mc.env`. Restarts and reboots reuse the
installed images; only an app update downloads new ones. If you pick a Minecraft version that
needs a newer Java than the installed image has, the panel refuses it and says why.

## Safe stops

Stop runs: warn players → `save-all flush` → `docker stop` (the image's wrapper sends `stop`
and waits up to `STOP_DURATION`) → check the exit code and the save lines in the log →
remove the leftover `session.lock`. The result ("Stopped cleanly — the world was saved") is
shown in the panel. `stop_grace_period` is longer than `STOP_DURATION`, so Docker never kills
the server while it is still saving — also when Umbrel stops or updates the app.

## Project structure

```
sparkles-minecraft-server/       # Umbrel packaging (this folder)
├── docker-compose.yml           # mc-init (one-shot), minecraft, ui
├── umbrel-app.yml               # Umbrel app manifest
├── icon.jpg
└── Minecraft_background_*.jpg

minecraft-server-ui/             # control panel source → exxxa/sparkles-minecraft-server-ui
                                 # (separate folder: c:\Users\pierr\minecraft-server-ui)
├── server/                      # Node (Express 5): lifecycle, RCON, backups, preflight…
├── public/                      # panel UI (HTML, CSS, ES modules)
├── test/                        # node --test
├── dev/                         # local copy of this stack + the launcher reference script
└── scripts/build-push.ps1       # test, build, push :latest (overwrites the previous image)
```

## Releasing a new panel version

1. In `minecraft-server-ui`: run `.\scripts\build-push.ps1` (tests, builds and pushes
   `exxxa/sparkles-minecraft-server-ui:latest`).
2. Here: bump `version` in `umbrel-app.yml`, commit and push. `docker-compose.yml` stays as it is.
3. Update the app from the Umbrel dashboard: Umbrel pulls the new `:latest` images.

Step-by-step notes: [DOCKER_BUILD.md](../DOCKER_BUILD.md).

## Ports

- `25565` — Minecraft (players connect here; forward it on your router to play from outside).
- `25566` — the control panel, through the Umbrel dashboard (Umbrel login required).
