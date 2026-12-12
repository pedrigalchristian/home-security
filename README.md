# home-security

A private, self-hosted home security camera system: a Raspberry Pi 5 runs
[Frigate](https://frigate.video) to record PoE cameras around the clock,
detect people and cars locally, and keep storage bounded with loop
recording. Nothing goes to the cloud; remote viewing is over a VPN
(Tailscale or WireGuard).

The full build, from shopping list to hardening, is in
[`self-hosted-home-security-guide.md`](self-hosted-home-security-guide.md).
This repository also holds the ready-to-use Docker setup from Section 9 of
that guide.

## Repository layout

```
.
├── self-hosted-home-security-guide.md   # Step-by-step build guide
├── docker-compose.yml                   # Frigate container (Section 9.3)
├── config/config.yml                    # Frigate cameras, detector, retention (9.4)
└── .env.example                         # Template for the camera password
```

`hikvision/` (camera firmware and the SADP discovery tool) is kept locally
but not committed; download those from Hikvision's support site.

## Quick start (on the Pi)

Follow guide Sections 5 to 8 first: Raspberry Pi OS, Docker, the isolated
camera network, the recording drive mounted at `/media/frigate`, and the
camera's RTSP user.

```bash
git clone <this repo> ~/frigate && cd ~/frigate
cp .env.example .env && chmod 600 .env    # set FRIGATE_RTSP_PASSWORD
nano config/config.yml                     # camera IP, user, detect size, detector

docker compose up -d
docker logs frigate 2>&1 | grep -i password   # first-run admin login
```

Open `https://<pi-address>:8971` and change the admin password. Use port
8971 only; port 5000 is unauthenticated and must stay blocked.

### Why a compose file instead of a Dockerfile

Frigate publishes an official image (`ghcr.io/blakeblackshear/frigate`), so
there is nothing to build. `docker-compose.yml` captures how to run it:
host networking, the shared-memory size, the config and recordings volumes,
and the RAM cache. Pin an exact image tag once your setup works, and read
the release notes before updating (`docker compose pull && docker compose up -d`).

## Default recording policy

| What | Kept for |
|---|---|
| Continuous 24/7 footage | 5 days |
| Segments with motion | 21 days |
| Alerts (person/car) | 90 days |
| Detections | 60 days |
| Snapshots | 90 days |

Change these under `record:` and `snapshots:` in `config/config.yml`. The
guide's Section 7 explains how to size the drive for them.

## Security notes

- `.env` holds the camera password and is git-ignored. Never commit it.
- Keep cameras on the isolated network with no internet access (Section 6).
- Use the hardening checklist (Section 11) and run the verification tests
  (Section 12) after setup.
