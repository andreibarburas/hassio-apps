# Changelog

For the Subwave changelog, go to: https://github.com/perminder-klair/subwave/releases

---

## Subwave Home Assistant app changelog

### [1.39.0] - 2026-12-23
- Bumped to Subwave v1.39.0

### [1.37.0] - 2026-12-18
- Bumped to Subwave v1.37.0

### [1.35.0] - 2026-12-08
- Bumped to Subwave v1.35.0

### [1.34.0] - 2026-11-23
- Bumped to Subwave v1.34.0

### [1.31.0] - 2026-11-13
- Bumped to Subwave v1.31.0

### [1.30.0] - 2026-11-06
- Bumped to Subwave v1.30.0

### [1.28.0] - 2026-10-28
- Bumped to Subwave v1.28.0

### [1.27.0] - 2026-10-24
- Bumped to Subwave v1.27.0

### [1.25.0] - 2026-10-18
- Bumped to Subwave v1.25.0

### [1.24] - 2026-10-17
- Bumped to Subwave v1.24

### [1.23] - 2026-10-14
- Bumped to Subwave v1.23

### [1.22] - 2026-10-12
- Bumped to Subwave v1.22

### [1.21] - 2026-10-11
- Bumped to Subwave v1.21

### [1.20.0] - 2026-10-09
- Bumped to Subwave v1.20.0
- Fixed: the 1.19 bump used a two-part image tag (`...subwave-aio:1.19`)
  instead of the full three-part release tag, and the Dockerfile's
  `ARG BUILD_FROM` default / `LABEL io.hass.version` were left stale at
  1.10.0 since the very first release — both are now kept in lockstep with
  `config.yaml` on every bump

### [1.19] - 2026-10-08
- Bumped to Subwave v1.19

### [1.16.0] - 2026-09-16
- Bumped to Subwave v1.16.0

### [1.15.0] - 2026-09-11
- Bumped to Subwave v1.15.0

### [1.13.0] - 2026-09-08
- Bumped to Subwave v1.13.0

### [1.12.0] - 2026-09-06
- Bumped to Subwave v1.12.0

### [1.11.0] - 2026-08-27
- Initial release as a Home Assistant addon
- Based on 'ghcr.io/perminder-klair/subwave-aio:1.10.0'
- Direct host port (7700) — HA Ingress avoided due to Icecast stream
  buffering requirements
- '/var/sub-wave' symlinked to the addon's persistent '/data'
- Configurable admin user/pass, site URL, and timezone
