  # Self-Hosted Home Security System: Setup Guide (Raspberry Pi 5 Edition)

Local-only video recording with automatic loop storage, no cloud, and private remote viewing over a VPN. No drilling required. This version is built around:

- **Raspberry Pi 5** as the server (NVR)
- **A new PoE switch** that powers the cameras and carries their video over one cable each
- **Your existing Hikvision network camera**, with room to add more cameras later

> **Assumptions to verify:**
> - Your Hikvision camera is **PoE** (802.3af/at). Check the label on the camera or its datasheet. If it is 12 V DC only, see the note in Section 2.
> - Your Pi 5 is the 4 GB or 8 GB model. Either works for 1-2 cameras.
> - Product names are examples of the right class of product, not endorsements of exact SKUs. Models and prices change often, so verify specs before buying. Estimated prices are rough US figures.

---

## Table of Contents

1. [Architecture](#1-architecture)
2. [Shopping list](#2-shopping-list)
3. [Cable lengths and routing without drilling](#3-cable-lengths-and-routing-without-drilling)
4. [Physical placement](#4-physical-placement)
5. [Raspberry Pi OS and base setup](#5-raspberry-pi-os-and-base-setup)
6. [Network: isolated camera network](#6-network-isolated-camera-network)
7. [Storage drive and loop recording sizing](#7-storage-drive-and-loop-recording-sizing)
8. [Camera configuration (Hikvision)](#8-camera-configuration-hikvision)
9. [Install Frigate (NVR)](#9-install-frigate-nvr)
10. [Remote access (VPN)](#10-remote-access-vpn)
11. [Hardening checklist](#11-hardening-checklist)
12. [Verification tests](#12-verification-tests)
13. [Maintenance](#13-maintenance)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Architecture

```
[Hikvision cam]--\                                   eth0                     wlan0
[Future cam(s)]---[PoE switch]-----------[ RASPBERRY PI 5 ]------------------ Home Wi-Fi --- Internet
                   (camera network         (Frigate NVR,                                        |
                    192.168.50.0/24,        Tailscale, USB drive)                        [Tailscale VPN]
                    no internet)                                                                |
                                                                                       [Your phone/laptop]
```

Key ideas:

- **Cameras never touch the internet.** They sit on their own small network with no gateway.
- **The Pi is the only bridge.** Ethernet (`eth0`) faces the cameras and Wi-Fi (`wlan0`) faces your home network. The Pi does **not** forward traffic between them.
- **The PoE switch powers the cameras.** One cable per camera carries both power and video, and everything is powered from one indoor spot.
- **Footage stays on your drive.** Nothing is uploaded anywhere.
- **Remote access is by VPN only.** No port forwarding, nothing exposed to the public internet.
- **Loop recording** is handled by Frigate's retention settings, which delete the oldest footage automatically.

### How the Pi 5 differs from a mini PC (what to expect)

| Topic | Raspberry Pi 5 reality |
|---|---|
| **Video decoding** | No hardware H.264 decoder. Detection decoding runs on the CPU, so detection must use the small sub-stream (this guide does). Recording copies the main stream without decoding, so it costs almost no CPU. |
| **Object detection** | Runs on the CPU by default, which works for 1-2 cameras but is slow. An accelerator (Coral USB TPU or Hailo AI HAT+) is the upgrade path. |
| **Storage** | No SATA. The recording drive goes in a powered USB 3 enclosure. |
| **Network** | One Ethernet port (cameras) plus Wi-Fi (home uplink), so no USB Ethernet adapter is needed. |
| **Capacity (rough guide)** | About 1-2 cameras on CPU detection, about 3-4 with an accelerator. Beyond that, move to a mini PC. |

---

## 2. Shopping list

### Already owned

- Raspberry Pi 5
- 1 Hikvision network camera
- Your old "dummy" (non-PoE) switch is no longer needed for this build. Keep it as a spare.

### To buy

| # | Item | Suggested examples | Est. price |
|---|---|---|---|
| 1 | **PoE switch**: unmanaged gigabit, 5 or 8 port, 60 W or more total PoE budget (802.3af/at) | TP-Link TL-SG1005P / TL-SG1008P, Netgear GS308P | $40-70 |
| 2 | **Pi 5 power supply**: the official 27 W USB-C supply | Raspberry Pi 27 W USB-C Power Supply | $12-15 |
| 3 | **Cooling and case**: active cooler or a case with a fan | Raspberry Pi Active Cooler, or a fan case | $10-25 |
| 4 | **OS drive**: 128-256 GB USB 3 SSD (avoid microSD for an always-on recorder) | Any reputable USB SSD, or NVMe plus the Pi M.2 HAT+ if you will not use a Hailo kit | $30-50 |
| 5 | **Surveillance HDD**: 4 TB, dedicated to recordings | WD Purple 4 TB, Seagate SkyHawk 4 TB | $90-120 |
| 6 | **Powered USB 3 enclosure or dock** for a 3.5" drive (own power supply, UASP support) | Any UASP-capable 3.5" enclosure | $20-40 |
| 7 | **Detection accelerator** (recommended, optional to start): Coral USB TPU, or Hailo-8L AI HAT+ | Google Coral USB Accelerator (stock varies), Raspberry Pi AI HAT+ | $70-110 |
| 8 | **RTC battery** (optional): keeps the clock across power cuts | Official Raspberry Pi RTC battery | $5 |
| 9 | **Ethernet cable**: pure copper (not CCA) Cat6, 50 ft per camera, UV-rated outdoors | One for your camera, a second if you plan a second camera | $12-25 each |
| 10 | **Short patch cable** (1-3 ft Cat6) from the Pi to the switch | Any | $5 |
| 11 | **Cable raceway (covers)**: paintable, adhesive-backed, about 50 ft plus corner pieces and end caps | D-Line, Wiremold | $25-40 |
| 12 | **No-drill camera mounts**: clamp mount for a rail or post; heavy-duty outdoor adhesive plates only for light cameras | Manufacturer clamp mounts; 3M VHB outdoor tape | $15-30 |
| 13 | **Door-gap or window cable pass-through** (flat cable, weather seal) | Flat Cat6 plus pass-through kit | $10-25 |
| 14 | **UPS**: 600 VA or more, for Pi, switch, and drive | APC Back-UPS, CyberPower | $60-100 |
| 15 | **Additional cameras** (when ready) | See requirements below | $60-130 each |

**Rough total: $450-700**, depending on the accelerator and how many cameras you add.

> **If your Hikvision camera is 12 V DC only (no PoE):** it can still work. Use a **PoE splitter** at the camera end (more gear outdoors) or a 12 V adapter plugged in near the camera (needs an outlet, which is hard to arrange outdoors without drilling). A PoE-capable camera is much simpler, so buy PoE models for future cameras.
>
> **Hi-PoE note:** a few Hikvision models (mostly PTZ and some high-end units) use "Hi-PoE" at higher power. Check the camera's rating against the switch's per-port output.

### Camera requirements for any future cameras

- PoE (802.3af/at) with RTSP and ONVIF support
- H.265 main stream plus a separate low-resolution **H.264 sub-stream** (best for detection on the Pi)
- IP66 or better weatherproofing
- Ability to disable cloud, P2P, and UPnP in settings
- **Doorbell caveat:** if you add a PoE video doorbell later, check that its chime works on an isolated network, or rely on Frigate notifications instead.

### A note on Hikvision

Hikvision cameras work well with Frigate, and many are good value. Two cautions:

- Hikvision has had serious past firmware vulnerabilities. Update the camera's firmware **before** you isolate it (Section 8), since it will not be able to update itself afterward.
- Hikvision and some other vendors are on US restricted lists for government procurement and new device authorizations. Private ownership is generally allowed, but availability and rules vary by country, so check your location before buying more. Reolink, Amcrest, and Axis are alternatives. The isolated network limits the risk either way, and you can mix brands in Frigate.

---

## 3. Cable lengths and routing without drilling

### Cable length estimate

Assumptions: about 9 ft ceiling, cameras at about 8 ft, the doors are about 25 ft apart, and the switch and Pi sit roughly midway on a shelf about 4 ft high.

| Segment | Length |
|---|---|
| Switch up to ceiling line | ~5 ft |
| Along the ceiling to each camera (about half of 25 ft) | ~12.5 ft |
| Drop at the door | ~1-2 ft |
| Service slack at each end | ~3 ft |
| Path to the outdoor camera (door gap or window) | ~5-8 ft |
| **Per camera** | **~28-30 ft** |

A **50 ft cable per camera** covers a midpoint placement, and also covers placing the switch near one door. For a single camera now, one 50 ft cable is enough. If you expect a second camera at the other door, buy two cables, since the length estimate already covers both. Coil excess out of sight. Measure with string first if your ceiling is higher than 9 ft or the path winds around furniture.

### Routing

- **Inside the room:** run **paintable adhesive raceway** along the wall-ceiling corner, with inside/outside corner pieces and end caps. Paint it to match the wall.
- **Getting outside without drilling:**
  - **Under the door:** use **flat Cat6** through the door gap or under the weatherstripping, with a pass-through kit that keeps the seal intact.
  - **Through a window:** use a window-frame cable pass-through strip with a draft seal.
- **Mounting cameras without drilling:**
  - Hikvision bullet and turret cameras are heavier than a doorbell. **Prefer a clamp mount** on a railing or post.
  - Use adhesive (3M VHB) only for light cameras and check the weight rating. Heat, cold, and rain weaken adhesive over time. Clean the surface with isopropyl alcohol and let the adhesive cure for 24-72 hours before hanging weight.
  - Make a **drip loop** just below each camera so water drips off before reaching the connector.
- **Renting?** Check with your landlord first. Everything above is removable, but confirm.

---

## 4. Physical placement

| Item | Where | Why |
|---|---|---|
| **PoE switch** | Next to the Pi, roughly centered between the doors | Shortest balanced runs; one place powers every camera |
| **Pi, USB drive, UPS** | Interior spot away from the entrances (shelf, closet, cabinet) | If someone enters, footage isn't next to the door; the UPS protects against power cuts and drive corruption |
| **Cameras** | Outside the doors, 8-10 ft high, out of easy reach | Harder to tamper with |
| **Front camera angle** | Face level, tilted down about 20-30° | Captures faces under hat brims and eaves |
| **Patio camera** | Under an eave, not pointed at glass | Avoids IR glare at night |

Put your first camera where it matters most (usually the front entrance). Keep the Pi, switch, and drive together so they need one outlet (via the UPS) and one short patch cable. Give them airflow, since closets get hot, and the Pi 5 runs warm under load.

**Wi-Fi uplink:** the Pi reaches your home router over Wi-Fi, so place it where Wi-Fi signal is good. Check signal strength with `iwconfig wlan0` or your phone near the spot. If it's weak, see the Ethernet fallback in Section 6.

**Privacy and legal:** check local rules on audio recording and on filming neighboring property, and use privacy masks in Frigate where needed.

---

## 5. Raspberry Pi OS and base setup

Use **Raspberry Pi OS Lite (64-bit)**, the current release. It has the best Pi 5 support and uses NetworkManager (`nmcli`) for networking.

### 5.1 Flash the OS to the SSD

1. On your computer, install **Raspberry Pi Imager**.
2. Choose Raspberry Pi 5, **Raspberry Pi OS Lite (64-bit)**, and select your **USB SSD** as the target.
3. Open the OS customization settings and set:
   - Hostname (e.g. `nvr`)
   - A **username and password** of your own (no default user)
   - **SSH enabled with your public key** (paste it in; disable password login)
   - **Wi-Fi SSID, password, and country** (the country code must be set or Wi-Fi stays disabled)
   - Time zone and keyboard layout
4. Write the image, connect the SSD to a Pi **USB 3 port** (blue), and power on **without a microSD card inserted**. The Pi 5's default boot order tries USB after SD and NVMe, so it should boot from the SSD.

**Disk choice note:** if you use the Hailo AI HAT+, it occupies the Pi's PCIe slot, so the OS goes on a USB SSD as above. Without a Hailo kit, an NVMe SSD on the M.2 HAT+ is faster, but a USB SSD is plenty.

### 5.2 First login and updates

```bash
ssh youruser@nvr.local
sudo apt update && sudo apt full-upgrade -y
sudo rpi-eeprom-update -a          # update the Pi 5 firmware
sudo reboot
```

### 5.3 Base packages

```bash
sudo apt install -y ufw chrony dnsmasq smartmontools unattended-upgrades \
    curl vim htop net-tools
sudo dpkg-reconfigure -plow unattended-upgrades    # enable automatic security updates
```

### 5.4 SSH hardening

If you set up SSH keys in Imager, confirm key login works, then edit `/etc/ssh/sshd_config`:

```
PasswordAuthentication no
PermitRootLogin no
```

```bash
sudo systemctl restart ssh
```

Test a new SSH session in a second window **before** closing the first.

### 5.5 Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# log out and back in so the group applies
docker --version
docker compose version
```

### 5.6 Disk encryption (decision)

Encrypting the Pi's OS disk is possible but fiddly, and an encrypted OS disk needs someone to enter a passphrase after every power loss, so it can't restart itself while you're away. Many people encrypt only the **recording drive** with LUKS and unlock it after a reboot (Frigate would not record until you do), or skip encryption and rely on physical placement. Decide before you start recording, since converting later means reformatting.

### 5.7 Optional: RTC battery

The Pi 5 has a built-in real-time clock that keeps time if you add the official RTC battery. Without it, the clock is wrong after a power cut until Wi-Fi and internet time sync come back, which affects footage timestamps.

---

## 6. Network: isolated camera network

The Pi uses `eth0` for the camera network and `wlan0` for your home network.

### 6.1 Check interface names

```bash
ip -br link
```

Expect `eth0` and `wlan0`. Substitute yours below if they differ.

### 6.2 Connect Wi-Fi (home uplink)

If you did not set Wi-Fi in Imager:

```bash
sudo raspi-config                  # Localisation Options > WLAN Country
sudo nmcli device wifi connect "YOUR-SSID" password "YOUR-PASSWORD"
```

Disable Wi-Fi power saving, which causes random disconnects on always-on devices:

```bash
sudo nmcli connection modify "YOUR-SSID" wifi.powersave 2
sudo nmcli connection up "YOUR-SSID"
```

### 6.3 Static IP on the camera network

```bash
sudo nmcli connection add type ethernet ifname eth0 con-name cameranet \
    ipv4.method manual ipv4.addresses 192.168.50.2/24 \
    ipv4.never-default yes ipv6.method disabled
sudo nmcli connection up cameranet
ip -br addr
```

There is **no gateway and no DNS** on this connection, so cameras can never be routed to the internet.

### 6.4 Keep the Pi from forwarding between networks

```bash
cat /proc/sys/net/ipv4/ip_forward      # should print 0
```

Docker can turn forwarding on for its own bridge networks. The setup below uses Docker's **host network mode** and a firewall rule that denies routed traffic, so cameras still can't reach the internet. Section 12 includes a test.

### 6.5 DHCP for cameras (dnsmasq, DHCP only, no DNS)

A tiny DHCP server on the camera network lets each camera get a fixed address without per-camera configuration.

Note each camera's **MAC address** (printed on its label). Then edit `/etc/dnsmasq.d/cameras.conf`:

```
port=0                       # disable DNS, DHCP only
interface=eth0
bind-dynamic                 # tolerates the interface coming up after boot
dhcp-range=192.168.50.100,192.168.50.150,12h
dhcp-option=3                # send NO default gateway
dhcp-option=6                # send NO DNS server
dhcp-option=option:ntp-server,192.168.50.2

# Reservations: replace with your cameras' MACs
dhcp-host=aa:bb:cc:dd:ee:01,192.168.50.11,cam-1
# dhcp-host=aa:bb:cc:dd:ee:02,192.168.50.12,cam-2
```

```bash
sudo systemctl enable --now dnsmasq
sudo systemctl restart dnsmasq
journalctl -u dnsmasq -f      # watch the camera get its address
```

### 6.6 Local time server (chrony)

Cameras have no internet, so give them time from the Pi. The Pi gets accurate time from the internet over Wi-Fi.

Append to `/etc/chrony/chrony.conf`:

```
allow 192.168.50.0/24
local stratum 10
```

```bash
sudo systemctl enable --now chrony
sudo systemctl restart chrony
chronyc tracking
```

`local stratum 10` lets the Pi keep serving time if its own internet goes down. Set each camera's NTP server to `192.168.50.2` (Section 8).

### 6.7 Firewall (ufw)

**Allow SSH from your home network first**, or you may lock yourself out over Wi-Fi when the firewall turns on. Replace the subnet with your home LAN's (often `192.168.1.0/24`):

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Then set the rules:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw default deny routed          # never forward between interfaces

# Camera network: only DHCP and NTP requests to the Pi
sudo ufw allow in on eth0 to any port 67 proto udp
sudo ufw allow in on eth0 to any port 123 proto udp

# VPN interface (after installing Tailscale in Section 10)
sudo ufw allow in on tailscale0

sudo ufw enable
sudo ufw status verbose
```

Once the VPN works, remove the home-LAN SSH rule if you want SSH over the VPN only:

```bash
sudo ufw delete allow from 192.168.1.0/24 to any port 22 proto tcp
```

### 6.8 Fallback if Wi-Fi is weak

If remote viewing is choppy because of Wi-Fi, run an Ethernet cable from the router to the Pi using a **USB 3 gigabit Ethernet adapter**. Then use that interface (often named `eth1` or `enx<mac>`) as the home uplink and turn Wi-Fi off. The camera network stays on `eth0`. This uses one of the Pi's USB ports.

---

## 7. Storage drive and loop recording sizing

### 7.1 Prepare the drive

Put the 3.5" surveillance HDD in the **powered** USB 3 enclosure and connect it to a Pi USB 3 port. Do not power a 3.5" drive from the Pi's USB ports.

Identify the drive carefully. **The next commands erase it.**

```bash
lsblk -o NAME,SIZE,MODEL,MOUNTPOINT
sudo parted /dev/sdX --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L frigate /dev/sdX1
sudo mkdir -p /media/frigate
sudo blkid /dev/sdX1                  # copy the UUID
```

Add to `/etc/fstab`:

```
UUID=your-uuid-here  /media/frigate  ext4  defaults,noatime,nofail  0  2
```

```bash
sudo mount -a
df -h /media/frigate
```

Using a **dedicated drive** means a full recording disk can never crash the OS. `nofail` lets the Pi boot even if the drive is missing.

If you choose to encrypt the drive (Section 5.6), set it up with `cryptsetup` before formatting and unlock it after each reboot.

### 7.2 Sizing

Formula: **GB/day per camera ≈ bitrate (Mbps) × 10.8**

| Scenario | GB/day | 7 days continuous |
|---|---|---|
| 1 camera at 4 Mbps (4K H.265) | ~43 GB | ~300 GB |
| 2 cameras at 4 Mbps | ~86 GB | ~600 GB |
| 2 cameras at 6 Mbps | ~130 GB | ~900 GB |
| 4 cameras at 4 Mbps | ~173 GB | ~1.2 TB |

A 4 TB drive comfortably holds 3-7 days of continuous recording plus weeks of motion clips and months of event clips, even with several cameras.

### 7.3 Loop recording behavior

- Frigate applies the retention rules in Section 9 and deletes anything older.
- If space runs low, Frigate also removes the oldest recordings. Don't rely on that as the main mechanism. Set retention so you stay well below capacity (aim for 70-80% used at steady state).

---

## 8. Camera configuration (Hikvision)

### 8.1 Update firmware first (while you still can)

1. On a computer with internet, download the latest firmware for your **exact model** from Hikvision's official support site for your region. Check the model and version carefully, since the wrong firmware can brick the camera.
2. Connect the camera to the PoE switch and your computer to the same switch, then power the switch.
3. Upload the firmware in the camera's web interface (System > Maintenance > Upgrade).

Do this before the camera goes onto the isolated network. After that it can't reach the internet, and you'll need to repeat this offline process for future updates.

### 8.2 Activate and find the camera

New or reset Hikvision cameras must be **activated** (you set the admin password) before use.

1. Download **SADP** (Hikvision's discovery tool, Windows) on your computer. Connect the computer and the camera to the same PoE switch.
2. SADP shows the camera and its current address. Many Hikvision cameras use `192.168.1.64` out of the box, which is not on your camera network.
3. Activate the camera, then set its network mode. Choose **DHCP** (so the Pi's dnsmasq hands out the reserved address), or set a static `192.168.50.11` with subnet `255.255.255.0` and **no gateway**.
4. Move the switch connection to the Pi, and confirm the camera shows up in `journalctl -u dnsmasq`.

If you only have a Mac or Linux computer, set the computer's address to the camera's subnet (for example `192.168.1.10/24`) and use the camera's web interface at `192.168.1.64` instead of SADP.

### 8.3 Settings to apply

For **each camera**:

1. **Strong admin password**, unique per camera and stored in a password manager. Avoid the characters `@ : / #` in the password, since they break RTSP URLs unless URL-encoded. Create a separate lower-privilege user if you prefer, for Frigate.
2. **Disable**: Hik-Connect / platform access, DDNS, UPnP, email and FTP push, and any other cloud features (Network > Advanced Settings). Disable SSH on the camera unless you need it.
3. **Time:** set the NTP server to `192.168.50.2` (port 123) and select your time zone.
4. **Main stream** (Video & Audio): H.265 (or H.264 if you have compatibility problems), full resolution, 15 fps, constant bitrate about 4096 kbps (adjust per Section 7.2).
5. **Sub stream**: **H.264**, about 640×360 (or the closest option), 5-10 fps, about 512 kbps. Frigate uses this for detection, and for low-bandwidth remote live view.
6. **Turn off "H.265+" or "Smart Codec" / "H.264+"** modes. They can cause playback and recording problems in third-party software.
7. **Audio off** unless you want it, and check local recording laws first.
8. **Night mode:** for color night vision, set smart or auto IR (or the built-in light, if present) to a low level. Avoid aiming at reflective surfaces.
9. **Enable RTSP** (Network > Advanced > Integration protocol, depending on the firmware).
10. Keep any camera's **onboard motion or line-crossing detection** off unless you need it, since Frigate does detection itself.

### 8.4 RTSP URLs

Hikvision streams use these paths:

```
Main stream: rtsp://USER:PASSWORD@192.168.50.11:554/Streaming/Channels/101
Sub stream:  rtsp://USER:PASSWORD@192.168.50.11:554/Streaming/Channels/102
```

Test from the Pi:

```bash
sudo apt install -y ffmpeg
ffprobe -rtsp_transport tcp "rtsp://USER:PASSWORD@192.168.50.11:554/Streaming/Channels/101"
ffprobe -rtsp_transport tcp "rtsp://USER:PASSWORD@192.168.50.11:554/Streaming/Channels/102"
```

Note the sub-stream's resolution from the output, since you will enter it in the Frigate config.

### 8.5 Adding cameras later

1. Update firmware and activate the camera on the switch (Section 8.1-8.2).
2. Apply the same settings (Section 8.3).
3. Note its MAC address and add a `dhcp-host` reservation (Section 6.5), then restart dnsmasq.
4. Add its main and sub streams to `go2rtc` and add a new block under `cameras:` in the Frigate config (Section 9.4).
5. Restart Frigate: `docker compose restart frigate`.

Other brands use different RTSP paths. For example, Reolink uses `/Preview_01_main` and `/Preview_01_sub`, so check each vendor's documentation.

---

## 9. Install Frigate (NVR)

Frigate is open-source NVR software with local AI object detection (person, car, dog, and others). Settings below target recent Frigate (0.16 or newer). **Config keys change between versions, so check the docs at docs.frigate.video for your version, especially the Raspberry Pi 5 and accelerator sections.**

### 9.1 Folder structure

```bash
mkdir -p ~/frigate/config
cd ~/frigate
```

### 9.2 Environment file (keeps passwords out of the config)

`~/frigate/.env`:

```
FRIGATE_RTSP_PASSWORD=your-camera-password
```

```bash
chmod 600 ~/frigate/.env
```

If cameras use different passwords, define one variable per camera (for example `FRIGATE_CAM1_PASSWORD`) and use each in its stream URLs.

### 9.3 docker-compose.yml

`~/frigate/docker-compose.yml`:

```yaml
services:
  frigate:
    container_name: frigate
    image: ghcr.io/blakeblackshear/frigate:stable   # pin an exact version once it works
    restart: unless-stopped
    network_mode: host            # keeps behavior simple and lets ufw control access
    shm_size: "256mb"
    env_file: .env
    volumes:
      - /etc/localtime:/etc/localtime:ro
      - ./config:/config
      - /media/frigate:/media/frigate
      - type: tmpfs
        target: /tmp/cache
        tmpfs:
          size: 1000000000
    # Coral USB users: uncomment
    # devices:
    #   - /dev/bus/usb:/dev/bus/usb
```

Notes:

- There is **no `/dev/dri` device and no hardware decoding preset** on the Pi 5, unlike the mini PC version.
- **Hailo users:** Frigate publishes a Hailo-specific image tag and requires the Hailo driver on the host. Follow the Frigate documentation for the exact image tag, driver install, and device passthrough for your version.

### 9.4 Frigate config

`~/frigate/config/config.yml`:

```yaml
mqtt:
  enabled: false

# ---- Object detector: choose ONE ----

# Option A: CPU (start here; works for 1-2 cameras, slower, not ideal)
detectors:
  cpu1:
    type: cpu
    num_threads: 3

# Option B: Coral USB TPU (also uncomment the devices: section in docker-compose.yml)
# detectors:
#   coral:
#     type: edgetpu
#     device: usb

# Option C: Hailo-8L AI HAT+ (verify against the Frigate docs for your version)
# detectors:
#   hailo8l:
#     type: hailo8l
#     device: PCIe
# model:
#   width: 300
#   height: 300
#   input_tensor: nhwc
#   input_pixel_format: bgr
#   model_type: ssd
#   path: /config/model_cache/h8l_cache/ssd_mobilenet_v1.hef

# Restream each camera once through go2rtc, so cameras are only pulled one time
go2rtc:
  streams:
    cam1_main: rtsp://USER:{FRIGATE_RTSP_PASSWORD}@192.168.50.11:554/Streaming/Channels/101
    cam1_sub:  rtsp://USER:{FRIGATE_RTSP_PASSWORD}@192.168.50.11:554/Streaming/Channels/102
    # cam2_main: rtsp://USER:{FRIGATE_RTSP_PASSWORD}@192.168.50.12:554/Streaming/Channels/101
    # cam2_sub:  rtsp://USER:{FRIGATE_RTSP_PASSWORD}@192.168.50.12:554/Streaming/Channels/102

# Tiered retention: this is the "loop" that keeps storage bounded
record:
  enabled: true
  continuous:
    days: 5              # everything, 24/7
  motion:
    days: 21             # only segments with motion
  alerts:
    retain:
      days: 90           # clips with a detected person/car in an alert
  detections:
    retain:
      days: 60

snapshots:
  enabled: true
  retain:
    default: 90

objects:
  track:
    - person
    - car
    - dog
    - cat

cameras:
  front_door:              # rename to match where your first camera is mounted
    enabled: true
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/cam1_main
          input_args: preset-rtsp-restream
          roles: [record]
        - path: rtsp://127.0.0.1:8554/cam1_sub
          input_args: preset-rtsp-restream
          roles: [detect]
    detect:
      width: 640           # must match the sub stream resolution from ffprobe
      height: 360
      fps: 5
    # Optional: mask the camera's burned-in timestamp or a busy street
    # motion:
    #   mask: 0,0,0.3,0,0.3,0.05,0,0.05

  # patio:                 # uncomment when you add a second camera
  #   enabled: true
  #   ffmpeg:
  #     inputs:
  #       - path: rtsp://127.0.0.1:8554/cam2_main
  #         input_args: preset-rtsp-restream
  #         roles: [record]
  #       - path: rtsp://127.0.0.1:8554/cam2_sub
  #         input_args: preset-rtsp-restream
  #         roles: [detect]
  #   detect:
  #     width: 640
  #     height: 360
  #     fps: 5
```

If your Frigate version is older (0.14 or 0.15), the retention block looks like this instead:

```yaml
record:
  enabled: true
  retain:
    days: 5
    mode: all
  alerts:
    retain:
      days: 90
      mode: motion
  detections:
    retain:
      days: 60
      mode: motion
```

### 9.5 Start Frigate

```bash
cd ~/frigate
docker compose up -d
docker logs -f frigate
```

On first start, Frigate creates an **admin user and prints its password in the log**:

```bash
docker logs frigate 2>&1 | grep -i password
```

Open the UI at `https://PI-ADDRESS:8971`, from a device on your home network until the VPN is set up, or later over the VPN. Use the authenticated port **8971** (a self-signed certificate warning is expected). **Do not use or expose port 5000, which is unauthenticated.** The firewall already blocks it from everything but the VPN. Change the admin password under Settings after logging in.

### 9.6 Tuning on a Pi 5

- **Watch CPU use** in Frigate's System page. If detection is too slow, lower detect `fps` to 3-5, keep the sub-stream resolution at or below 640×360, or add an accelerator.
- **Motion masks:** draw masks over timestamps, trees, and streets to cut false triggers and CPU load.
- **Zones:** create a "porch" zone and trigger alerts only when a person enters it.
- **Package detection** requires a custom model (Frigate+), so skip it unless you subscribe.
- **Temperature:** check with `vcgencmd measure_temp`. Keep it below about 70 °C under load. Use the active cooler.

### 9.7 Updating Frigate

```bash
cd ~/frigate
docker compose pull
docker compose up -d
```

Read release notes first, because config keys sometimes change between versions. Back up `config/` before updating (Section 13).

---

## 10. Remote access (VPN)

**Never port-forward Frigate or any camera interface to the internet.**

### Option A: Tailscale (recommended to start)

Pros: no open ports, works behind CGNAT, simple, WireGuard-based end-to-end encryption.
Cons: a third party (Tailscale) runs the coordination server. It sees connection metadata, not your video.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Steps:

1. Sign in with an account that has **MFA** enabled (Google, Microsoft, Apple, GitHub).
2. In the Tailscale admin console, **disable key expiry** for the Pi so it doesn't drop off the network.
3. Install the Tailscale app on your phone and laptop and sign in with the same account.
4. Find the Pi's Tailscale address (`tailscale ip -4`) or machine name, and open:
   `https://PI-TAILSCALE-NAME-OR-IP:8971`
5. Optional: use **Tailscale ACLs** to limit which of your devices can reach the Pi.
6. Optional: `sudo tailscale serve` can provide a trusted HTTPS certificate for a cleaner URL (needs HTTPS enabled for your tailnet). Check Tailscale's docs for the current syntax.

Frigate's live view uses the low-res sub-stream, so expect roughly 0.5-1.5 Mbps per camera. Your home upload speed should be at least 5 Mbps for smooth viewing of two cameras. Reviewing recorded clips streams the high-quality main stream and uses more bandwidth. The Pi's Wi-Fi link also needs a decent signal for this.

### Option B: Self-hosted WireGuard (no third party)

Requirements: your ISP router allows port forwarding, you are not behind CGNAT, and you have a dynamic DNS name or static IP.

CGNAT check: if the router's WAN IP differs from the IP a "what is my IP" site shows (or starts with 100.64-100.127), you're behind CGNAT. Use Option A or C.

```bash
sudo apt install -y wireguard
wg genkey | sudo tee /etc/wireguard/server.key | wg pubkey | sudo tee /etc/wireguard/server.pub
sudo chmod 600 /etc/wireguard/server.key
```

`/etc/wireguard/wg0.conf` (Pi):

```
[Interface]
Address = 10.10.10.1/24
ListenPort = 51820
PrivateKey = <contents of server.key>

[Peer]
# your phone
PublicKey = <phone public key>
AllowedIPs = 10.10.10.2/32
```

```bash
sudo systemctl enable --now wg-quick@wg0
sudo ufw allow in on wg0
sudo ufw allow in on wlan0 to any port 51820 proto udp
```

Forward **UDP 51820** on your router to the Pi, and create a client config on your phone using the WireGuard app (scan a QR code made with `qrencode`). Revoke a lost device by removing its `[Peer]` block.

### Option C: Headscale

Self-hosted Tailscale coordination server. Fully self-controlled, but it needs a small public server (cheap VPS) to run. Use if you want Tailscale's convenience with no third party.

### Alerts when away

Frigate's built-in notifications (recent versions) use web push and require HTTPS access, which Tailscale's HTTPS feature can supply. Standard phone push still passes through Apple or Google servers. For fully private alerts, use a self-hosted **ntfy** server reachable over your VPN with Frigate's MQTT integration. Ask if you want a step-by-step for that.

---

## 11. Hardening checklist

- [ ] SSH keys only; password login and root login disabled
- [ ] `ufw` enabled with default deny incoming and default deny routed
- [ ] `ip_forward` is 0, or forwarding is blocked by `ufw default deny routed`
- [ ] Camera network (`eth0`) has **no gateway**, and dnsmasq sends no gateway or DNS
- [ ] Hikvision firmware updated **before** isolating the camera
- [ ] Camera cloud (Hik-Connect), P2P, UPnP, and DDNS disabled; camera passwords changed
- [ ] Frigate reachable **only** via the VPN; port 5000 not reachable
- [ ] MFA enabled on your Tailscale (or identity provider) account
- [ ] Automatic security updates enabled (`unattended-upgrades`)
- [ ] Strong unique passwords in a password manager
- [ ] Disk encryption decision made (recording drive and/or OS disk)
- [ ] Official 27 W power supply; Pi, switch, and drive on a UPS
- [ ] OS runs from an SSD, not a microSD card
- [ ] Optional: encrypted off-site backup of event clips (see Section 13)

---

## 12. Verification tests

Run these after setup.

**1. Cameras can't reach the internet**

On the Pi, watch the Wi-Fi interface while the camera runs. You should see nothing from the camera addresses:

```bash
sudo tcpdump -ni wlan0 host 192.168.50.11
```

No output is the right result. Also confirm routed traffic is denied:

```bash
sudo ufw status verbose | grep -i routed
```

**2. Nothing is exposed to the internet**

From a device **not on your home network or VPN** (for example, phone on cellular with Tailscale off), try to reach `https://YOUR-PUBLIC-IP:8971`. It should fail. You can also scan your own public IP with a port-scan service. With Tailscale and no port forwards, nothing should be open.

**3. Remote viewing works**

Turn on cellular on your phone, connect Tailscale, and open the Frigate URL. Live view should load.

**4. Loop recording works**

After several days, check disk use and the oldest recording date in Frigate's Storage page. Disk use should plateau instead of growing forever.

```bash
df -h /media/frigate
du -sh /media/frigate/*
```

**5. Time is correct**

Compare camera timestamps with a phone clock. They should match within a second.

**6. Power health**

```bash
vcgencmd get_throttled       # expect 0x0 (no undervoltage or throttling)
vcgencmd measure_temp
```

Anything other than `0x0` suggests a weak power supply or overheating. Fix it before relying on the system.

**7. USB drive stability**

Leave it recording for 24 hours, then check:

```bash
dmesg | grep -i -E "usb|uas|reset|i/o error" | tail -30
```

You should see no repeated resets or I/O errors.

**8. Power loss**

Pull the plug on the UPS input. Recording should continue. Restore power and confirm everything starts back up on its own (Docker `restart: unless-stopped` handles Frigate; the `nofail` mount option lets the Pi boot even if the drive is slow to appear).

---

## 13. Maintenance

| Task | How often | Command / action |
|---|---|---|
| OS security updates | Automatic | `unattended-upgrades`; reboot when prompted |
| Pi firmware (EEPROM) | A few times a year | `sudo rpi-eeprom-update -a` |
| Frigate updates | Every few months | `docker compose pull && docker compose up -d` after reading release notes |
| Drive health | Monthly | `sudo smartctl -d sat -H /dev/sdX` and `sudo smartctl -d sat -a /dev/sdX` (USB enclosures usually need `-d sat`) |
| Disk usage | Monthly | `df -h /media/frigate` (stay below about 80%) |
| Backup Frigate config | After each change | `cp -r ~/frigate/config ~/frigate-config-backup-$(date +%F)` |
| Test the VPN from outside | Quarterly | Phone on cellular, open Frigate |
| Test the UPS | Twice a year | Unplug UPS from wall briefly |
| Camera firmware | Rarely, manually | Download on another computer, then connect the camera to the switch with your computer (not the Pi) and upload. Only update for security fixes you care about. |
| Replace the HDD | Every 3-5 years, or on SMART warnings | Surveillance drives wear faster than normal drives |

### Optional: encrypted off-site backup of event clips

Event clips and snapshots are small. Use `restic` to push only those to a cloud bucket or a relative's server, encrypted before leaving your Pi. This protects you if the Pi and drive are stolen or damaged.

```bash
sudo apt install -y restic
restic -r sftp:user@host:/backups/home-security init
restic -r sftp:user@host:/backups/home-security backup /media/frigate/clips /media/frigate/exports
```

Check the folder names in your Frigate version, then schedule with cron or a systemd timer. Skip this if you want nothing leaving your home. The tradeoff is losing footage if the Pi and drive are stolen.

---

## 14. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Camera doesn't get an IP | Check the switch lights and PoE power; check `journalctl -u dnsmasq`; confirm the MAC in the reservation and that `eth0` has `192.168.50.2`; check that the camera is set to DHCP |
| Can't find the Hikvision camera | Use SADP on a computer on the same switch; the camera may be on `192.168.1.64` or inactive; activate it first |
| Camera won't power on | Check the camera's PoE class against the switch (af vs at vs Hi-PoE), the cable (pure copper, under 100 m, no breaks), and the PoE budget |
| Frigate shows camera offline | Test the RTSP URL with `ffprobe`; verify the password (avoid `@ : / #`); confirm `/Streaming/Channels/101` and `/102`; check RTSP is enabled on the camera |
| Choppy or corrupt recordings | Turn off H.265+ / Smart Codec on the Hikvision; try H.264 for the main stream |
| High CPU or slow detection | Detect on the sub-stream only, lower detect fps, add motion masks, or add a Coral or Hailo accelerator |
| Pi throttling or random reboots | `vcgencmd get_throttled` not `0x0`: use the official 27 W supply, a good cable, and the active cooler |
| USB drive disconnects or I/O errors | Use a powered enclosure; update enclosure firmware; try another cable; if `dmesg` shows UAS resets, add a `usb-storage.quirks=VENDOR:PRODUCT:u` option to `/boot/firmware/cmdline.txt` (get IDs from `lsusb`) |
| Wi-Fi drops | Power save should be off (Section 6.2); move the Pi closer to the router or use the USB Ethernet fallback (Section 6.8) |
| Live view stutters remotely | Upload bandwidth or Wi-Fi too low; use sub-stream live view; check whether your VPN is relayed rather than direct (`tailscale status`) |
| Disk filling faster than expected | Lower continuous retention days or main stream bitrate; check for constant motion from trees or timestamp overlays and add masks |
| Timestamps wrong | Check `chronyc tracking`; confirm the camera points to `192.168.50.2`; check the camera time zone; consider the RTC battery |
| Can't reach Frigate over VPN | `sudo ufw status` should allow `tailscale0`; confirm Frigate is running with `docker ps`; use `https://` and port 8971 |
| Coral or Hailo not detected | Check the USB device (`lsusb`) or PCIe device; confirm the Docker device passthrough, the Frigate image tag, and the host driver per the Frigate docs for your version |
| Locked out after enabling ufw | Connect a keyboard and monitor, or mount the SSD on another computer, and edit the rules; always add the SSH allow rule first |

---

## Quick start order

1. Buy the PoE switch, power supply, cooling, SSDs, drive enclosure, and mounts
2. Flash Raspberry Pi OS Lite to the USB SSD with Imager; boot and update
3. Harden SSH; install Docker and base packages
4. Configure Wi-Fi and the `eth0` camera network, dnsmasq, chrony, and ufw
5. Update the Hikvision firmware and activate it on the switch; apply the camera settings
6. Format and mount the storage drive
7. Run cables, mount the camera, and connect it through the PoE switch to the Pi
8. Install Frigate; confirm the camera records and detection works
9. Install Tailscale; test remote viewing
10. Tune masks and zones; run the verification tests
11. Add more cameras and an accelerator when ready
12. Set up maintenance reminders
