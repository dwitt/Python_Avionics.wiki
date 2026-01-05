# Raspberry Pi based Electronic Flight Information System (PiEFIS)

## Setup steps on Raspberry Pi OS Lite (32-bit) — Wayland Version  
(Tested with Raspberry Pi OS Lite released 19-Nov-2024)

This guide configures PiEFIS on Raspberry Pi OS Lite using **Wayland** instead of X11.  
The system boots directly into **Chromium kiosk mode** with no desktop environment.

---

## Create an SD Card

Use the Raspberry Pi Imager program from:  
https://www.raspberrypi.com/software/

Use the **advanced options (gear icon)** to configure:
- Hostname (so the EFIS is easy to find on the network)
- Enable SSH (recommended during setup)
- Username and password
- Wi-Fi (if required)
- Locale and keyboard layout

Write the SD card using **Raspberry Pi OS Lite (32-bit)**.

Insert the card and boot the Pi.

---

## Setup the CAN Interface

This should be done first.

Edit `/boot/config.txt`:
```bash
sudo nano /boot/config.txt
```

Add the following line at the end of the file:
```ini
dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25,spimaxfrequency=2000000
```

Notes:
- Verify the oscillator frequency on your CAN board
- Some boards require `spimaxfrequency=1000000`

Save and reboot:
```bash
sudo reboot
```

Verify initialization:
```bash
dmesg | grep -i "\(can\|spi\)"
```

Optional CAN test:
```bash
sudo ip link set can0 up type can bitrate 250000
sudo apt install can-utils
candump can0
```

If CAN traffic appears, continue.

---

## System Setup

Update the system:
```bash
sudo apt update
sudo apt full-upgrade
```

Run configuration:
```bash
sudo raspi-config
```

Recommended settings:
- **1 System Options → S5 Boot / Auto Login → B2 Console Autologin**
- **3 Interface Options → I5 I2C → Enable**

Optional:
- Set Wi-Fi country
- Configure Wi-Fi SSID
- Set hostname
- Enable SSH

---

## Install Required Packages (Wayland)

This replaces **X11 and startx**.

```bash
sudo apt install \
  cage \
  chromium-browser \
  libgles2-mesa \
  libegl1-mesa
```

Notes:
- `cage` is a minimal Wayland compositor for kiosk systems
- `libGLESv2` is required for hardware-accelerated graphics
- No desktop environment is installed

---

## Fix Chromium Configuration Directory Permissions

Chromium must be able to write to `~/.config`.

```bash
cd ~
sudo chown -R pi:pi .config
```

Adjust `pi:pi` if using a different user.

---

## Rotate the Display (Wayland Method)

Xorg configuration files are **not used**.

Edit `/boot/config.txt`:
```bash
sudo nano /boot/config.txt
```

Add one of the following:
```ini
display_rotate=1
```

Rotation values:
- `0` = normal
- `1` = 90° clockwise
- `2` = 180°
- `3` = 270° clockwise

This rotates:
- Display output
- Touch input
- Framebuffer

No transformation matrix is required.

---

## Create Local Directories

```bash
mkdir ~/Python_Avionics
mkdir ~/Python_Avionics/support
```

Copy files from the repository:
- `RPi4/*` → `~/Python_Avionics`
- `RPi4/support/*` → `~/Python_Avionics/support`

---

## Python 3 Setup

Verify Python:
```bash
sudo apt install -s python3
```

Install tools:
```bash
sudo apt install --no-install-recommends python3-virtualenv python3-pip
```

Create and activate environment:
```bash
virtualenv Python_Avionics
source Python_Avionics/bin/activate
```

Install required packages:
```bash
pip3 install asyncio
pip3 install aiohttp
pip3 install python-can
pip3 install adafruit-circuitpython-seesaw
pip3 install adafruit_extended_bus
```

---

## Configure Boot for Faster Startup

Edit `/boot/config.txt`:
```bash
sudo nano /boot/config.txt
```

Add:
```ini
initial_turbo=60
disable_splash=1
```

Optional (recommended):  
Add `quiet` to `/boot/cmdline.txt`.

---

## Configure the CAN Interface to Start Automatically

Copy `linux/can0.service` from the repo to:
```bash
/etc/systemd/system/can0.service
```

Enable and start:
```bash
sudo systemctl enable can0
sudo systemctl start can0
```

Edit bitrate if required.

---

## Configure Wayland + Chromium Startup (Kiosk Mode)

This replaces:
- `.xinitrc`
- `.bash_profile`
- `startx`

### Create systemd service

```bash
sudo nano /etc/systemd/system/piefis-wayland.service
```

Paste:
```ini
[Unit]
Description=PiEFIS Wayland Kiosk
After=multi-user.target can0.service
Wants=can0.service

[Service]
User=pi
Environment=XDG_RUNTIME_DIR=/run/user/1000
ExecStart=/usr/bin/cage -- \
  /usr/bin/chromium-browser \
    --kiosk \
    --noerrdialogs \
    --disable-infobars \
    --disable-session-crashed-bubble \
    --disable-restore-session-state \
    --enable-features=UseOzonePlatform \
    --ozone-platform=wayland \
    http://localhost:8080
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable the service:
```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable piefis-wayland.service
```

---

## Disable Unused Services (Optional but Recommended)

Disabling unused services significantly reduces boot time.

```bash
sudo systemctl disable ssh
sudo systemctl disable hciuart
sudo systemctl disable nmbd
sudo systemctl disable smbd
sudo systemctl disable systemd-timesyncd
sudo systemctl disable wpa_supplicant
sudo systemctl disable rpi-eeprom-update
sudo systemctl disable raspi-config
sudo systemctl disable dhcpcd
```

---

## Final Result

On reboot, the system will:
1. Boot Raspberry Pi OS Lite
2. Initialize the CAN interface
3. Start a minimal Wayland compositor
4. Launch Chromium fullscreen at `http://localhost:8080`
5. Run with no desktop, no window manager, and no X11

This configuration is optimized for embedded, kiosk, and avionics-style systems.
