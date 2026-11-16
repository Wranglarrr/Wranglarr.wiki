<p align="center"><img src="https://raw.githubusercontent.com/Wranglarrr/Wranglarr/main/wiki/images/brand/wordmark.png" alt="wranglarr" width="420"></p>

# wranglarr wiki

wranglarr is a Docker Compose stack for a Postgres-backed \*arr suite plus a web
app that backs up, versions and restores every app in it.

| Page | What's there |
| --- | --- |
| [Architecture](https://github.com/Wranglarrr/Wranglarr/wiki/Architecture) | the containers, networks, volumes and how traffic flows |
| [Quickstart](https://github.com/Wranglarrr/Wranglarr/wiki/Quickstart) | **start here**: a first install step by step, with screenshots |
| [Login](https://github.com/Wranglarrr/Wranglarr/wiki/Login) | wranglarr's sign-in: password, two-factor (TOTP), passkeys, API keys, recovery |
| [App Logins](https://github.com/Wranglarrr/Wranglarr/wiki/App-Logins) | the apps' logins: one for every app, AuthTunnel (sign in once, to wranglarr), or your own |
| [Security](https://github.com/Wranglarrr/Wranglarr/wiki/Security) | what the Docker socket and the web UI expose, how wranglarr runs without root, a service user for each OS |
| [TrueNAS SCALE](https://github.com/Wranglarrr/Wranglarr/wiki/TrueNAS) | running the stack on TrueNAS SCALE 24.10+: datasets, permissions, `sudo`, the Apps screen |
| [Setup](https://github.com/Wranglarrr/Wranglarr/wiki/Setup) | the first-run wizard, `init.sh`, opting services in |
| [Bringing in existing apps](https://github.com/Wranglarrr/Wranglarr/wiki/Importing-Existing-Apps) | moving a Radarr, Sonarr, Prowlarr, Bazarr or Seerr you already run into the stack, keeping its library and history: config, SQLite → Postgres, paths, connections |
| [Environment Variables](https://github.com/Wranglarrr/Wranglarr/wiki/Environment-Variables) | **every** `.env` key, with defaults and which service reads it |
| [Service: Postgres](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Postgres) | the database server and the databases it creates |
| [Service: Radarr, Sonarr, Lidarr](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Radarr-Sonarr-Lidarr) | the config.xml-based arrs on Postgres |
| [Service: Prowlarr](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Prowlarr) | indexer manager (opt-in), registered in every arr automatically |
| [Service: Bazarr](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Bazarr) | subtitles, Postgres via environment |
| [Service: qBittorrent](https://github.com/Wranglarrr/Wranglarr/wiki/Service-qBittorrent) | torrent client |
| [Service: SABnzbd](https://github.com/Wranglarrr/Wranglarr/wiki/Service-SABnzbd) | usenet client |
| [Service: NZBGet](https://github.com/Wranglarrr/Wranglarr/wiki/Service-NZBGet) | usenet client |
| [Service: Weaver](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Weaver) | usenet client (NZBGet API) |
| [Service: Seerr](https://github.com/Wranglarrr/Wranglarr/wiki/Service-Seerr) | requests (opt-in): your Plex / Jellyfin / Emby users ask, Radarr and Sonarr get it |
| [Service: wranglarr](https://github.com/Wranglarrr/Wranglarr/wiki/Service-wranglarr) | the backup/restore app: environment, `wranglarr.toml`, HTTP API |
| [VPN: Shared Tunnel](https://github.com/Wranglarrr/Wranglarr/wiki/VPN-Shared-Tunnel) | one gluetun WireGuard/OpenVPN tunnel: every app, download clients and Prowlarr, or download clients only |
| [VPN: Per App](https://github.com/Wranglarrr/Wranglarr/wiki/VPN-Per-App) | hotio images, one tunnel per app |
| [Remote Access](https://github.com/Wranglarrr/Wranglarr/wiki/Remote-Access) | Tailscale, Cloudflare Tunnel, Cloudflare DNS: reaching the stack from outside, with or without the VPN |
| [Reverse Proxy](https://github.com/Wranglarrr/Wranglarr/wiki/Reverse-Proxy) | config for Caddy, nginx, Traefik, caddy-docker-proxy, Cloudflare Tunnel, Nginx Proxy Manager; public, LAN only or not per app |
| [Dashboard](https://github.com/Wranglarrr/Wranglarr/wiki/Dashboard) | posters for the media arrs with what's coming up and missing, cards for the rest with their queues and lists; where each app opens (IP and port, or a domain); each app's login |
| [Notifications](https://github.com/Wranglarrr/Wranglarr/wiki/Notifications) | Telegram, Discord, Slack, ntfy, Gotify, Pushover, Apprise, email, webhook: failed backups, apps offline, stuck downloads, blocked imports… |
| [Connections](https://github.com/Wranglarrr/Wranglarr/wiki/Connections) | Plex, Jellyfin, Emby and Kodi into the arrs (library rescans); Seerr |
| [Container Updates](https://github.com/Wranglarrr/Wranglarr/wiki/Updates) | registry checks, backup-first image updates with health checks, rollback, holds, auto-update |
| [Release Notes](https://github.com/Wranglarrr/Wranglarr/wiki/Release-Notes) | what each release adds, changes and fixes |
| [Backups and Restore](https://github.com/Wranglarrr/Wranglarr/wiki/Backups-and-Restore) | what a version contains, retention, restore semantics, restore plans, running a version without wranglarr |
| [Live status and API keys](https://github.com/Wranglarrr/Wranglarr/wiki/Live-Status) | the arrs tell wranglarr when something changes, so the pages update straight away; every app's API key in one place; a key changed in an app reconnects the apps using it |
| [App Connections](https://github.com/Wranglarrr/Wranglarr/wiki/App-Connections) | download clients into every arr, Sonarr/Radarr into Bazarr, the arrs into Prowlarr; categories and folders |
| [Indexers](https://github.com/Wranglarrr/Wranglarr/wiki/Indexers) | the Indexers page: Torznab/Newznab feeds, Jackett, NZBHydra2 or an outside Prowlarr, pushed to the arrs you pick |
| [Community configs](https://github.com/Wranglarrr/Wranglarr/wiki/Community-Configs) | custom formats, quality profiles, sizes and release profiles for one job (x265 first at the smallest size, anime English dub…) as JSON: import with a preview and undo, test a release name, export your own |
| [Shared Settings](https://github.com/Wranglarrr/Wranglarr/wiki/Shared-Settings) | define download clients / notifications once |
| [HTTP API](https://github.com/Wranglarrr/Wranglarr/wiki/API) | every endpoint for scripts, Home Assistant and cron: API keys, jobs and runs, errors, bodies and answers |
| [Troubleshooting](https://github.com/Wranglarrr/Wranglarr/wiki/Troubleshooting) | the gotchas, each with its fix |
| [Development](https://github.com/Wranglarrr/Wranglarr/wiki/Development) | how the code is organized; building, testing, adding a service, releases |

Conventions used throughout: `appdata/` is `${APPDATA}` (default `./appdata`);
"the arrs" means Radarr, Sonarr and Lidarr (Prowlarr is an indexer manager:
it is backed up like them but downloads nothing); a *version* is one backup set.
