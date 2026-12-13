# Docker Build Notes

How to publish an update of the Minecraft app: build and push the control-panel image, then
release the new app version. Umbrel itself doesn't read this file.

---

## When to do this

Run these steps whenever you change anything in the panel source folder
`c:\Users\pierr\minecraft-server-ui` (server/, public/, package.json, Dockerfile, …).
If you only change `umbrel-app.yml` or `docker-compose.yml`, skip step 3 (no rebuild needed),
but still bump the version (step 4) so Umbrel offers the update.

---

## Steps

### 1. Make sure Docker Desktop is running

Open Docker Desktop and wait for it to show "Engine running".

### 2. Log in to Docker Hub (first time only, or after logout)

```bash
docker login
```

Enter your Docker Hub username (`exxxa`) and your password when prompted.

### 3. Test, build and push the image

From `c:\Users\pierr\minecraft-server-ui`:

```powershell
.\scripts\build-push.ps1            # tests + build + push :latest
.\scripts\build-push.ps1 -NoPush    # tests + build only
```

The script stops before building if a test fails. After a successful build it removes the
previous local build, so old images don't pile up on your PC.

Always push to `:latest`: Docker Hub replaces the previous image, and you never need to change
the tag or touch docker-compose.yml.

### 4. Bump the version in umbrel-app.yml

Open `sparkles-minecraft-server/umbrel-app.yml` and increment the version number:

```yaml
version: "1.9.1"   # was 1.9.0 — change this each time you release an update
```

This is the only thing that tells Umbrel "there is an update available".
Without this change, Umbrel won't offer the update (and won't download the new image).

### 5. Commit and push to GitHub

```bash
git add sparkles-minecraft-server/umbrel-app.yml
git commit -m "Release 1.9.1 — describe what changed"
git push
```

### 6. Update on Umbrel

- Umbrel shows an "Update available" badge on the app.
- Clicking Update stops the app (Minecraft saves the world first), pulls the new `:latest`
  images (the panel and `itzg/minecraft-server`), runs `mc-init` (version pin + file
  permission check) and starts everything again.
- The Minecraft version does not change: it comes from `mc.env` in the app's data folder.
- No need to remove/re-add the store for updates (only needed for first install).

---

## Minecraft server image and Java

- The `minecraft` service uses `itzg/minecraft-server:latest`, which ships the newest Java
  (Java 25 as of December 2026), so any Minecraft version can be chosen in the panel.
- The Minecraft and Fabric/Forge/NeoForge versions themselves are pinned in `mc.env`; a newer
  image never changes them.
- Restarts and reboots reuse the installed image. Only an app update (steps 4–6) downloads a
  newer one.
- If you pick a Minecraft version that needs a newer Java than the installed image has, the
  panel refuses it and says so. The next app update brings the newest image.
- Older Forge/NeoForge builds may not start on the newest Java (the log then shows e.g.
  "Unsupported class file major version"). In that case set the Java line in
  `sparkles-minecraft-server/docker-compose.yml`, e.g. `image: itzg/minecraft-server:java21`
  (also `java17`, `java8`), and release it like any update (steps 4–6).

---

## Test locally (optional)

From `c:\Users\pierr\minecraft-server-ui`:

```powershell
docker compose -f dev/compose.yml up -d --build      # local copy of the stack → http://localhost:25566
docker compose -f dev/compose.yml down -v --rmi all  # afterwards: removes containers, test data and images
```

---

## What Umbrel actually needs from this repo

Only these files are downloaded by Umbrel:

| File | Purpose |
|------|---------|
| `umbrel-app-store.yml` | Identifies your store |
| `sparkles-minecraft-server/umbrel-app.yml` | App metadata (name, version, release notes) |
| `sparkles-minecraft-server/docker-compose.yml` | Which Docker images to run and how |
| `sparkles-minecraft-server/icon.jpg` | App icon |
| `sparkles-minecraft-server/Minecraft_background_*.jpg` | Gallery images |

The panel source (`c:\Users\pierr\minecraft-server-ui`) builds the panel image separately
(step 3) and is not part of what Umbrel downloads from the store.
