# Jellyfin Media Server
<!-- Jellyfin Logo-->
<p align="center">
<img alt="Logo Banner" src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/branding/SVG/banner-logo-solid.svg?sanitize=true"/>
</p>

<!-- Bagdes -->
<p align="center">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-5-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/OS-Raspberry%20Pi%20OS%20Lite%2064--bit-A22846?style=for-the-badge&logo=debian&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white&labelColor=black" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Jellyfin-Media%20Server-00A4DC?style=for-the-badge&logo=jellyfin&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/Radarr-Movies-FFC230?style=for-the-badge&labelColor=black" />
  <img src="https://img.shields.io/badge/Sonarr-TV-35C5F4?style=for-the-badge&labelColor=black" />
  <img src="https://img.shields.io/badge/Prowlarr-Indexers-E66000?style=for-the-badge&labelColor=black" />
  <img src="https://img.shields.io/badge/qBittorrent-Downloads-2F67BA?style=for-the-badge&logo=qbittorrent&logoColor=white&labelColor=black" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Gluetun-VPN%20Client-444444?style=for-the-badge&labelColor=black" />
  <img src="https://img.shields.io/badge/ProtonVPN-Port%20Forwarding-6D4AFF?style=for-the-badge&logo=protonvpn&logoColor=white&labelColor=black" />
  <img src="https://img.shields.io/badge/Tailscale-Remote%20Access-242424?style=for-the-badge&logo=tailscale&logoColor=white&labelColor=black" />
</p>

## 🌟 Functionality
- 🐋  **Docker** compose file that contains all the applications in a single file that can be managed and run from a single command
- 🎬 **Stream** movies and TV shows to any device with Jellyfin
- 🤖 **Automate** your library: Radarr and Sonarr find, download, rename and organize new releases
- 🔒 **Download privately**: qBittorrent runs behind ProtonVPN (via Gluetun) so your home IP is never exposed
- 🛑 **Kill switch**: if the VPN drops, qBittorrent loses internet access instead of leaking
- 💾 **Save disk space** with hardlinks: finished downloads are imported instantly, without duplicate copies
- 📱 **Watch from anywhere** on your phone, smart TV or laptop, privately through Tailscale with no open router ports


## ✨ Overview

Hi, I'm Cruz, a Computer Science student at Western Governors University. 
I built this project to get familiar with the Linux Command-Line Interface (CLI) to help prep for my LPI Linux Essentials (010-160) 
certification and to stop paying for streaming subscriptions. 😃

For this project, I'm using a **Raspberry Pi 5 (aarch64)** with a **500 GB external hard drive**,
connected to my router by Ethernet for a stable connection. That's all the hardware you need to
get started, by the end, you'll have a private media server that automatically organizes your
library, keeps your download traffic behind a VPN, and streams securely to your phone or smart TV
through Tailscale, at home or away.


## 📚 Technical Guide

> **Before you start:** (Purchase [External Drive](https://www.amazon.com/dp/B0DWRL81G5?lv=shuf&rsd=zWQy3SdsY5TgfZy%2FliQTAg5Fxv95YqcOR8suK9cNR%2BMeIhxuuUtgskVo0VXX0Cmo%2Bh7v2uKQKa%2BAV%2F1WcGMQ2P4zUSBYwmitVe2V38k2aT2zKnFe2rfFh%2Bhzr9QC5Uw%3D&newPreview=2&edk=AQIDAHi1lw%2FM8UbbSMD9ScOOFEmBMHMthHeEhqDaQYPJUAX3jQHMFyBLepLHiNo%2B%2BeKa%2FJUSAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMcL76QsIyjk4yownKAgEQgDtK8Xas8UF69oDLD4%2FiWYspBPg%2BHBEKPeC%2BOeyS%2B8AGDpHz3n8sGnffGtme9MkdoOnKt7eQjIjwrSOV8Q%3D%3D&social_share=cm_sw_r_cso_sms_apin_dp_QTPQEF07GVCACD3AGVMB_1&channelId=704&ref_=cm_sw_r_cso_sms_apin_dp_QTPQEF07GVCACD3AGVMB_1&plpRedirect=mhFallback&th=1)) and (Mount external drive at `/mnt/hd1` [Learn how to mount external drive](https://www.youtube.com/watch?v=eQZdPlMH-X8)).

### 1. Install Docker
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### 2. Use Docker without sudo
```bash
sudo usermod -aG docker $USER
```

### 3. Test the installation
```bash
docker run hello-world
```
You should see **"Hello from Docker!"**

### 4. Create the folders
```bash
sudo mkdir -p /mnt/hd1/data/torrents/{incomplete,complete,movies,tv} /mnt/hd1/data/media/{movies,tv}
sudo chown -R 1000:1000 /mnt/hd1/data
sudo mkdir -p /opt/jellyfin && sudo chown $USER:$USER /opt/jellyfin
cd /opt/jellyfin
```

### 5. Create the `.env` file
```bash
nano .env
```
```env
PUID=1000
PGID=1000
TZ=America/Los_Angeles
QBITTORRENT_WEBUI_PORT=8080
VPN_SERVICE_PROVIDER=protonvpn
VPN_TYPE=openvpn
OPENVPN_USER=your_openvpn_username
OPENVPN_PASSWORD=your_openvpn_password
SERVER_COUNTRIES=Netherlands,Germany
VPN_PORT_FORWARDING=on
```
> Use your **OpenVPN credentials** from account.protonvpn.com → OpenVPN / IKEv2, not your Proton login. Never commit this file.

Save with **Ctrl+X → Y → Enter**

### 6. Create the Docker Compose stack
```bash
nano docker-compose.yml
```
```yaml
services:
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /opt/jellyfin/config:/config
      - /opt/jellyfin/cache:/cache
      - /mnt/hd1/data/media:/media
    network_mode: "host"
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /opt/prowlarr:/config
    ports:
      - 9696:9696
    restart: unless-stopped

  protonvpn:
    image: qmcgaw/gluetun:latest
    container_name: protonvpn
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    env_file: .env
    environment:
      - PORT_FORWARD_ONLY=on
      - VPN_PORT_FORWARDING_UP_COMMAND=/bin/sh -c '/usr/bin/wget -O- --retry-connrefused --post-data "json={\"listen_port\":{{PORT}},\"current_network_interface\":\"{{VPN_INTERFACE}}\",\"random_port\":false,\"upnp\":false}" http://127.0.0.1:${QBITTORRENT_WEBUI_PORT}/api/v2/app/setPreferences 2>&1'
      - VPN_PORT_FORWARDING_DOWN_COMMAND=/bin/sh -c '/usr/bin/wget -O- --retry-connrefused --post-data "json={\"listen_port\":0,\"current_network_interface\":\"lo\"}" http://127.0.0.1:${QBITTORRENT_WEBUI_PORT}/api/v2/app/setPreferences 2>&1'
    volumes:
      - ./vpn:/gluetun
    ports:
      - ${QBITTORRENT_WEBUI_PORT}:${QBITTORRENT_WEBUI_PORT}
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    depends_on:
      protonvpn:
        condition: service_healthy
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
      - WEBUI_PORT=${QBITTORRENT_WEBUI_PORT}
    volumes:
      - /mnt/hd1/data:/data
      - /opt/qbittorrent:/config
    network_mode: "service:protonvpn"
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /opt/radarr:/config
      - /mnt/hd1/data:/data
    ports:
      - 7878:7878
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=${PUID}
      - PGID=${PGID}
      - TZ=${TZ}
    volumes:
      - /opt/sonarr:/config
      - /mnt/hd1/data:/data
    ports:
      - 8989:8989
    restart: unless-stopped
```
Save with **Ctrl+X → Y → Enter**.

### 7. Start the stack
```bash
docker compose up -d
docker compose ps
```
All containers should be **running**, and `protonvpn` should show **(healthy)**.

### 8. Open the apps
| App | URL |
|---|---|
| Jellyfin | `http://<pi-ip>:8096` |
| qBittorrent | `http://<pi-ip>:8080` |
| Radarr | `http://<pi-ip>:7878` |
| Sonarr | `http://<pi-ip>:8989` |
| Prowlarr | `http://<pi-ip>:9696` |

## 💭 Feedback and Contributing

Any contributions are greatly appreciated. If you have a suggestion, bugfix, feature, or documentation improvement, please open an issue or submit a pull request.
