# Interns-Project
This repo contains all the report of my interns work
# GCS App — Custom PX4 Ground Control Station

A browser-based ground control station (GCS) for PX4 SITL. Replaces QGroundControl with a 3D photorealistic view (Google Photorealistic 3D Tiles via Cesium Ion) and a live telemetry HUD.

**Stack:** Node.js + [`node-mavlink`](https://www.npmjs.com/package/node-mavlink) (backend) → WebSocket → [CesiumJS](https://cesium.com/platform/cesiumjs/) in the browser (frontend).

**End state:** PX4 SITL running the `gz_advanced_plane` model, telemetry streaming into the browser, and a 3D plane flying over photorealistic terrain with live attitude, trail, and HUD.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Setup](#setup)
  - [1. Get your Cesium Ion token](#1-get-your-cesium-ion-token)
  - [2. Install Node.js 24](#2-install-nodejs-24)
  - [3. Install GCS app dependencies](#3-install-gcs-app-dependencies)
  - [4. Install PX4-Autopilot (for SITL)](#4-install-px4-autopilot-for-sitl)
  - [5. Start the backend server](#5-start-the-backend-server)
  - [6. Launch PX4 SITL](#6-launch-px4-sitl-with-the-advanced-plane-model)
  - [7. Open the frontend](#7-open-the-frontend-in-your-browser)
  - [8. Fly it](#8-fly-it)
- [Verifying it works](#verifying-it-works)
- [Common gotchas](#common-gotchas)
- [Known open items](#known-open-items)
- [Project layout](#project-layout)

---

> [!IMPORTANT]
> **Where to run commands:** Every command in a `bash` block below is typed into a **WSL Ubuntu 22.04 terminal**, not Windows PowerShell or CMD. Open Ubuntu from your Windows Start menu (or run `wsl` in PowerShell). Step 6 needs a **second** Ubuntu terminal, and one command in Step 4 runs in PowerShell — both are called out when you get there.

## Prerequisites

You should already have:

- Windows 11 with **WSL2 + Ubuntu 22.04** installed
- **VS Code** with the WSL extension
- **Git**

Everything else (Node, PX4, Cesium token, dependencies) is set up in the steps below.

---

## Setup

### 1. Get your Cesium Ion token

The frontend loads Google Photorealistic 3D Tiles through Cesium Ion, which requires a free access token. The current token is baked into `index.html`, but if it stops working (revoked, quota hit, previous intern's account closed), here's how to get your own.

1. Go to **[ion.cesium.com/signup](https://ion.cesium.com/signup)** and create a free account with your email.
2. Verify your email and log in.
3. In the dashboard, click **Access Tokens** in the top nav bar.
4. You'll see a **Default Token** already created for you. Click it to reveal the token string — a long string starting with `eyJ...`.
5. Click the copy icon next to the token to copy it.
6. Open `index.html` in VS Code and search for `Cesium.Ion.defaultAccessToken`. You'll see a line like:

   ```javascript
   Cesium.Ion.defaultAccessToken = 'eyJ...old token here...';
   ```

   Replace the old token with the one you just copied. Save the file.

> [!NOTE]
> The free tier gives you plenty of quota for development. You don't need to pay anything.

Also make sure **Google Photorealistic 3D Tiles** are enabled on your account:

1. In the Cesium Ion dashboard, click **Asset Depot** in the top nav.
2. Search for **"Google Photorealistic 3D Tiles"**.
3. Click **Add to my assets** if it's not already there. It's free.

---

### 2. Install Node.js 24

We use NodeSource because Ubuntu's default Node is too old.

**In your WSL Ubuntu terminal:**

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
```

The last command should print `v24.something`. If it does, you're good.

---

### 3. Install GCS app dependencies

Clone the repo and install dependencies. **In your WSL Ubuntu terminal:**

```bash
cd ~
git clone <this-repo-url> gcs-app
cd gcs-app
npm install
```

This installs `node-mavlink`, `ws`, and everything else `server.js` needs. It takes 1–2 minutes.

---

### 4. Install PX4-Autopilot (for SITL)

Skip this step if `~/PX4-Autopilot` already exists — check with `ls ~/PX4-Autopilot`.

**In your WSL Ubuntu terminal:**

```bash
cd ~
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
cd PX4-Autopilot
bash ./Tools/setup/ubuntu.sh
```

The setup script installs Gazebo, build tools, and Python dependencies. It takes 10–20 minutes depending on your internet.

**After it finishes, reboot WSL.** Open **Windows PowerShell** (not Ubuntu — this one command is a PowerShell command) and run:

```powershell
wsl --shutdown
```

Then reopen Ubuntu from the Start menu.

---

### 5. Start the backend server

**In WSL Ubuntu terminal #1:**

```bash
cd ~/gcs-app
node server.js
```

You should see the server come up and start listening on **UDP 14550** for MAVLink and serving the WebSocket for the frontend.

> [!WARNING]
> **Leave this terminal running.** Don't close it.

---

### 6. Launch PX4 SITL with the advanced plane model

Now open a **second WSL Ubuntu terminal**. Right-click Ubuntu in the Start menu and pick "open new window," or if you're using Windows Terminal, hit `Ctrl+Shift+T` for a new tab.

**In WSL Ubuntu terminal #2:**

```bash
cd ~/PX4-Autopilot
LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe HEADLESS=1 make px4_sitl gz_advanced_plane
```

The `LIBGL_ALWAYS_SOFTWARE=1 GALLIUM_DRIVER=llvmpipe HEADLESS=1` prefix forces software rendering — without it, Gazebo often fails to start under WSL because of GPU driver issues.

The model uses `SYS_AUTOSTART=4008` (this is already set — don't change it).

You'll know it worked when the PX4 shell prints something like `INFO [commander] Ready for takeoff!` and telemetry starts appearing in terminal #1.

---

### 7. Open the frontend in your browser

Open `~/gcs-app/index.html` in your browser. Chrome works best.

On Windows you can double-click the file from File Explorer at this path:

```
\\wsl$\Ubuntu-22.04\home\<your-username>\gcs-app\index.html
```

Replace `<your-username>` with your actual WSL username (find it by running `whoami` in Ubuntu).

Wait 5–10 seconds for Google Photorealistic 3D Tiles to load. The plane will appear once terrain height resolves (see [gotchas](#common-gotchas) below if it doesn't).

---

### 8. Fly it

| Key / Button | Action |
|---|---|
| <kbd>C</kbd> | Cycle camera modes (Perspective −45° → Top −89.5° → Side −20° → Free) |
| <kbd>X</kbd> | Clear the orange trail |
| **Land** button | Land the aircraft |
| **RTL** button | Return to launch |
| **Disarm** button | Disarm the aircraft |
| **Takeoff** button | ⚠️ Broken — see [Known open items](#known-open-items) |

---

## Verifying it works

You're done when **all** of these are true:

- [ ] Terminal #1 (`node server.js`) prints incoming MAVLink messages (`GLOBAL_POSITION_INT`, `ATTITUDE`, `VFR_HUD`, `HEARTBEAT`).
- [ ] Terminal #2 (PX4) shows `Ready for takeoff!` and is **not** spamming datalink loss failsafe warnings. (If it is, the GCS heartbeat isn't reaching PX4 — see gotchas.)
- [ ] The browser shows the Cesium globe with photorealistic terrain **and** a 3D Cesium Air plane sitting on the runway (not buried underground, not floating in space).
- [ ] The top-right compass rotates and the armed/disarmed indicator reflects reality.
- [ ] The HUD strip shows sensible values for altitude, airspeed, groundspeed, throttle, climb rate, and distance from home.
- [ ] Pressing <kbd>C</kbd> cycles through the four camera modes cleanly.
- [ ] Clicking **RTL** or **Disarm** produces a `COMMAND_ACK ACCEPTED` in terminal #1's logs and the aircraft responds.

---

## Common gotchas

These are the things that will eat your afternoon if nobody warns you.

### Stale Gazebo processes hang SITL on relaunch

If SITL freezes at `Spawning Gazebo model`, there's a zombie process from the last run. **In WSL Ubuntu:**

```bash
pkill -9 -f px4; pkill -9 -f 'gz sim'; pkill -9 -f gz
```

Then relaunch. Do this every time SITL misbehaves — it's almost always the answer.

### Gazebo render-thread segfault in the logs

You'll see a scary segfault message. **Ignore it.** Physics and MAVLink keep running fine — it's only the render thread, which we're not using in headless mode anyway.

### The plane appears buried underground (or doesn't appear at all)

This is a race condition. Cesium starts with a flat ellipsoid returning `height = 0` before Google's photorealistic tiles finish loading. The fix is already in `index.html`:

- A retry loop using `createWorldTerrainAsync()` + `sampleTerrainMostDetailed`
- A secondary `sampleHeightMostDetailed` pass against the real Google tile surface with a **2 m clearance constant**
- `globe.show = false` applied **after** the photorealistic tiles finish loading, not before

> [!CAUTION]
> Don't remove the retry logic. If you touch it, verify the plane still lands on the runway and not in it.

### PX4 keeps yelling "datalink loss failsafe"

`server.js` sends a 1 Hz GCS heartbeat (`sysid 255`, `compid 190`) specifically to register as a connected GCS and shut this up. If PX4 is still complaining, the heartbeat isn't going out — check that the server started cleanly and that nothing else is bound to UDP 14550.

### The armed indicator flickers or lies

`HEARTBEAT` messages must be filtered to **`sysid 1` / `compid 1`** in `server.js`. Other components (gimbal, camera, autopilot subcomponents) also send `HEARTBEAT`s with different armed states, and if you don't filter them out they'll clobber the real vehicle state. This filter is already in place — don't remove it.

### The plane points the wrong direction

The Cesium Air glTF model has its forward axis 90° off from MAVLink's north-referenced yaw. There's a hardcoded **−90° yaw offset** in `index.html` to correct it. If you swap models, you'll probably need to re-tune this offset.

### Moving files between Windows and WSL

Two patterns that just work. **In WSL Ubuntu:**

```bash
# Base64 paste from Windows into WSL
echo 'BASE64_STRING' | base64 -d > file

# Grab the newest downloaded index.html from Windows
cp "$(ls -t /mnt/c/Users/User/Downloads/index*.html | head -1)" ~/gcs-app/
```

---

## Known open items

### 🐛 Takeoff button doesn't actually take off

Clicking **Takeoff** sends `MAV_CMD_NAV_TAKEOFF` (command ID 22). PX4 replies with `COMMAND_ACK ACCEPTED` and prints `Ready for takeoff!` with the nav mode switching correctly — **but the vehicle never arms and never climbs.**

Land, RTL, and Disarm all work fine, so the command pipeline itself is healthy.

**Suspicion:** takeoff needs an explicit arm command sent first, or PX4 wants `MAV_CMD_COMPONENT_ARM_DISARM` (400) with `param1=1` before the takeoff command will actually execute for a fixed-wing model. Worth trying first when you pick this up.

---

## Project layout

```
gcs-app/
├── server.js       # UDP 14550 listener, MAVLink parser, WebSocket broadcaster, GCS heartbeat sender
├── index.html      # CesiumJS frontend: globe, plane, HUD, compass, buttons, camera modes
├── package.json
└── node_modules/
```

---

Good luck 🚀
