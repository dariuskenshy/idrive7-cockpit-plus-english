# Cockpit+ Open-Source FullView Navigation Suite: GitHub Cloud Build + MGU Store Install Guide

> The repository keeps a lean set of sources and patches (98 files, under GitHub's 100-file limit for a single web upload, so Git is not required).

---

## 1. Open-source FullView navigation components built by this repository

You no longer need to buy or depend on paid, closed-source FullView map packages from third-party sellers. When you trigger a release in GitHub **`Actions`**, the cloud build compiles the whole MGU component set from open-source upstream sources inside an Ubuntu 18.04 Docker environment and publishes it:

1. **`cluster-render` (`0.8.14`)**: based on `robertnisipeanu/idrive-apps` (MPL-2.0/GPL-3.0), patched with the `1632x720` FullView texture limit; composites the cluster `0x203` + `0x100` layers and the HUD `0x323` layer.
2. **`waze-on-cluster` (`0.14.16`)**: based on `robertnisipeanu/idrive-apps` (GPL-3.0), with **`1632x720` FullView resolution + GPU scaling (`hosted_vpp_scale = 1`) + `--res 1632x720`** enabled by default (CarPlay Amap / Baidu / Apple Maps / Google Maps / Android Auto), and **without any redundant C++ pop-up windows that would cover Cockpit+**.
3. **`robertn_waze_cluster` (`0.6.16`)**: the *Maps on cluster* control panel on the head unit, used to activate/check the CarPlay / Android Auto memory patch, toggle the HUD map, and view logs.
4. **`mgu-render` (`0.6.26`, optional)**: from `robertnisipeanu/mgu-store` (the latest open-source `idrive7-renderd` / `mgu-renderd` upstream), shared by other 60 fps OpenGL ES 2 cluster apps.
5. **`cockpit-fullview` (`1.0.0`)**: compatibility for cars that still have the old paid `waze-on-cluster 2.x` (automatically switches to the `ID7-cockpit` profile without C++ pop-ups); cars running the open-source `0.14.16` above skip it silently.
6. **`id7_cockpit_plus` (`0.9.4`, Cockpit+ itself — English UI by default)**: uses `cluster-render`'s native **`host` protocol** to render the FullView CarPlay map directly underneath `panel` (`0x203`, `144,0`, `1632x720`), with a **GLSL arc fade-out mask**, and draws the 5AU lane bar, 350 m centered iOS-style turn card, ETA pill, digital speed, left/right vehicle-status cards and HUD on top without obstruction. All iDrive menus, settings and diagnostic pages are delivered through the BMW `StringBundle` in English; Simplified/Traditional Chinese remain selectable under **General → Display language**.

---

## 2. In-car cleanup and anti-brick checklist (important)

1. **Safe to remove**:
   - The old `chyiz` cluster app (`idrive7-cluster-plus`)
   - Old third-party modified FullView map packages (`waze-on-cluster 2.x`), `cluster-render 2.x`, `idrive7-renderd 2.x` and other HUD overlay plugins
2. **⚠️ Never remove these two base components**:
   - **`mgu-store` (the store itself)** and **`mgu-deploy` (the installer)** — if you uninstall them, MGU Store disappears from the head unit and you will have to reflash it from a computer over USB/SSH!
3. If an old third-party tool changed `/var/opt/cluster-render/cluster-render.local.conf` to `panel_slot = 0x202`, first run `sh scripts/configure-cluster-slot.sh --revert` once over SSH to restore it to `0x203`.

---

## 3. Upload the update to the GitHub repository via the web UI (98 files, one upload)

1. Make sure your local `idrive7-cockpit-plus` folder does **not** contain leftover `dist/` or `oap-sdk/` directories.
2. In Windows File Explorer, make sure **`Show hidden items`** is enabled (so you can see `.github`).
3. Open your repository (e.g. [`Hyperionism/idrive7-cockpit-plus`](https://github.com/Hyperionism/idrive7-cockpit-plus)) -> **`Add file` -> `Upload files`**.
4. Open your local `idrive7-cockpit-plus` folder, select everything and drag it into the upload box:
   - Folders: `.github`, `apps`, `bench`, `docs`, `native`, `release`, `scripts`, `shared`, `test`, `tools`, `vendor`
   - Files: `.gitignore`, `LICENSE`, `README.md`, `mgu-repo.json`, `package.json`
   - *(If the browser skips the contents of `.github`, open `.github/workflows/` separately and drag `release.yml` and `ci.yml` in to overwrite them.)*
5. Click the green **`Commit changes`** button at the bottom.

---

## 4. Trigger the GitHub cloud Docker build and release

1. Open **`Actions`** at the top of the repository -> select **`Build and Publish MGU Store Release`** on the left -> **`Run workflow`** on the right (leave `tag` empty to read the version, e.g. `v0.9.4`, automatically).
2. This compiles all native C/C++ components in cloud Docker and runs the C++ unit tests, so it takes about **3–5 minutes**.
3. Once it turns green `✅`, open **`Releases` -> `v0.9.4`** on the right to see all 6 component `.tgz` files, `catalog.json` and `mgu-store.json`.

---

## 5. One-click install of the full suite from MGU Store in the car

1. Connect the head unit to a hotspot -> open **MGU Store -> Sources -> add a Releases source**: `Hyperionism/idrive7-cockpit-plus` (or your own fork).
2. Install **`Cockpit+` (`id7_cockpit_plus`)** directly: MGU Store automatically pulls and installs `cluster-render`, `waze-on-cluster`, `cockpit-fullview` and `Cockpit+` in order.
3. It is recommended to also install **`Maps on cluster` (`robertn_waze_cluster`)** from the same catalog (to check/activate the CarPlay & Android Auto memory patch and toggle the HUD map); if needed, other 60 fps cluster apps can also use **`mgu-render`**.
4. After installation, hold the volume knob for ~30 seconds to reboot the head unit once.
5. Once the head unit is back on, to change the map mode (`1632x720 FullView` / `1088x480 centered` / `off`) or the cluster bezel corner fade mask, go to **`Cockpit+ -> Cluster -> Nav & Speed Positions / Trigger...`** in iDrive and adjust it live.
