# BLE Explorer — Web Bluetooth PoC

A single-page browser tool to scan, connect to, and inspect Bluetooth Low Energy (BLE) devices — built to play with a **Raspberry Pi Zero W2**.

No npm install. No build step. One HTML file.

---

## What You Need

| Requirement | Notes |
|---|---|
| **Google Chrome** or **Microsoft Edge** | Firefox and Safari do NOT support Web Bluetooth |
| **Bluetooth adapter** | Built-in on most laptops made after 2015; Bluetooth 4.0+ |
| **Node.js** | Just to run the local server — install once, then forget it |
| **Raspberry Pi Zero W2** | Powered on, Bluetooth enabled, ideally advertising |

---

## Step 1 — Install Node.js (once only)

Open **Terminal** (`Cmd + Space`, type `Terminal`, press Enter) and check if Node is already installed:

```bash
node --version
```

If you see something like `v22.x.x` you're already done — skip to Step 2.

If you get `command not found`, install it with one of these options:

**Option A — Homebrew** (recommended if you have it):
```bash
brew install node
```

**Option B — Installer** (no Homebrew needed):
1. Go to **https://nodejs.org**
2. Click the big **LTS** download button
3. Run the `.pkg` installer — accept all the defaults
4. Close and reopen Terminal, then run `node --version` to confirm

---

## Step 2 — Start the Local Web Server

1. Open **Terminal** (`Cmd + Space`, type `Terminal`, press Enter)

2. Navigate to this project folder:
   ```bash
   cd ~/path/to/z-poc-ble
   ```
   **Tip:** you can type `cd ` (with a space) and then drag the folder from Finder into the Terminal window — it will paste the path for you. Then press Enter.

3. Run:
   ```bash
   npx serve .
   ```

4. **First time only** — it will ask:
   ```
   Need to install the following packages: serve
   Ok to proceed? (y)
   ```
   Type `y` and press Enter.

5. You should see:
   ```
   Serving!
   - Local:    http://localhost:3000
   ```
   **Leave this Terminal window open** the whole time you're using the page. To stop the server later, press `Ctrl + C`.

---

## Step 3 — Open the Page

1. Open **Google Chrome**
2. In the address bar type:
   ```
   http://localhost:3000
   ```
3. You should see the BLE Explorer page with a grey **IDLE** status bar at the top.

> **If you see a "Web Bluetooth is not supported" banner** — you are not in Chrome or Edge. Switch browsers.

---

## Step 4 — Prepare the Raspberry Pi Zero W2

The Pi needs to have Bluetooth enabled and be **advertising** so Chrome can find it.

### Check that Bluetooth is on (on the Pi)

SSH into the Pi and run:
```bash
hciconfig
```
You should see `hci0` listed with `UP RUNNING`. If it shows `DOWN`, bring it up with:
```bash
sudo hciconfig hci0 up
```

### Make the Pi advertise (quick test)

This makes the Pi visible to a BLE scan without needing to write any code:
```bash
sudo hciconfig hci0 leadv 3
```

After this, the Pi will show up in Chrome's device picker, but you won't be able to read any data from it (no services). To actually expose readable characteristics, see **[Running a GATT Server on the Pi](#running-a-gatt-server-on-the-pi)** below.

---

## Step 5 — Scan and Connect

1. On the BLE Explorer page, click **🔵 Scan & Connect**
2. Chrome will show a popup listing nearby Bluetooth devices
3. Find your Pi in the list — it usually appears as `raspberrypi`
4. Click on it, then click **Connect** (or **Pair**)

> **Chrome will ask for Bluetooth permission the first time** — click **Allow**.

5. Watch the status bar at the top:
   - 🔵 **Blue** = connecting
   - 🟢 **Green** = connected — the page will now discover services automatically
   - 🔴 **Red** = something went wrong — check the log panel at the bottom

---

## What You'll See on the Page

Once connected, the page shows:

- **Status bar** (top) — big colour block showing exactly what's happening
- **Connected Device** card — the device name and its internal ID
- **Services & Characteristics** — a full tree of everything the device exposes:
  - Service name and UUID
  - Each characteristic's name, UUID, and property flags (`read`, `write`, `notify`, etc.)
  - If a characteristic is readable, its current value — shown as text if it's printable, otherwise as raw hex bytes
- **Log** panel (bottom) — a timestamped record of every action and value read

---

## Running a GATT Server on the Pi

To expose actual readable data, you need a GATT server running on the Pi. The easiest way is the Python `bluezero` library.

### Install bluezero

```bash
pip3 install bluezero
```

### Create a minimal GATT server

Save this as `ble_server.py` on the Pi:

```python
from bluezero import peripheral

app = peripheral.Peripheral('My Pi BLE')

# Exposes a standard Battery Service with a Battery Level characteristic
app.add_predef_service('battery')

print("BLE peripheral running — press Ctrl+C to stop")
app.start_peripheral()
```

### Run it

```bash
python3 ble_server.py
```

Now scan from the browser. You should see a **Battery Service** with a **Battery Level** characteristic that reads back a value.

For custom services and characteristics (sending your own data from Pi to browser),
see the `bluezero` docs: **https://ukbaz.github.io/bluezero**

---

## Troubleshooting

| Problem | What to try |
|---|---|
| "Web Bluetooth is not supported" banner | Switch to Chrome or Edge |
| Pi doesn't appear in the scan popup | Run `sudo hciconfig hci0 leadv 3` on the Pi to start advertising |
| Connected but "No GATT services found" | The Pi needs a GATT server running (see above) |
| Chrome asks for Bluetooth permission | Click **Allow** |
| `npx serve .` fails immediately | Check Node.js is installed (`node --version`) and you're in the right folder |
| Status bar goes red | Read the **Log** panel — the error message will be there |
| Pi name doesn't appear — just a MAC address | Normal. You can still select it and connect |
| Everything worked once, now Chrome won't find the Pi | Try toggling Bluetooth off/on in Windows Settings, then re-run `leadv` on the Pi |
