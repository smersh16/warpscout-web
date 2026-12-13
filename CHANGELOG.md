# Changelog

## v1.0.0

First release of WarpScout Web: the warpscout-android core as a web service for Ubuntu and Docker.

- Web UI with Scan, Tools, History and Account tabs; Russian and English.
- Presets and the rules behind them are resolved on the server (`core.ScanSpec`).
- Telegram reachability check through every tunnel (ported from warpscout-tg), with the "only with Telegram" filter.
- Expert settings grouped into sections with hints, dependent fields, a changed-fields counter, reset to defaults,
  and quick-pick buttons for countries and nodes.
- Engine updated to vernette/warpscout v0.19.0: `-conf-type xray` and `sing-box`, JSON output, reworked console table, amneziawg-go v3.
- Security: token login, server-side sessions, per-IP lockout, CSRF header, loopback listening by default, optional TLS.
- Deployment: Docker image on `ghcr.io/smersh16/warpscout-web`, `docker-compose.yml`, Portainer, Ubuntu systemd installer, prebuilt Linux binaries.
- Releases are built by GitHub Actions: Linux archives with SHA256SUMS and a versioned Docker image.
