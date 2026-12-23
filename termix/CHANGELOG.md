# Changelog

For the Termix changelog, go to: https://github.com/Termix-SSH/Termix/releases

---

## Termix Home Assistant app changelog

### [26.12.2] - 2026-12-23
- Bumped to Termix 26.12.2

### [26.12.1] - 2026-12-18
- Bumped to Termix 26.12.1

### [26.12.0] - 2026-12-08
- Bumped to Termix 26.12.0

### [26.11.3] - 2026-11-23
- Bumped to Termix 26.11.3

### [26.11.1] - 2026-11-13
- Bumped to Termix 26.11.1

### [26.11.0] - 2026-11-06
- Bumped to Termix 26.11.0

### [26.10.6] - 2026-10-31
- Bumped to Termix 26.10.6

### [26.10.5] - 2026-10-24
- Bumped to Termix 26.10.5

### [26.10.2] - 2026-10-18
- Bumped to Termix 26.10.2

### [26.10.1] - 2026-10-14
- Bumped to Termix 26.10.1

### [26.10.0] - 2026-10-11
- Bumped to Termix 26.10.0

### [2.9.2] - 2026-10-08
- Bumped to Termix 2.9.2

### [2.9.0] - 2026-10-02
- Bumped to Termix 2.9.0

### [2.8.0] - 2026-09-24
- Bumped to Termix 2.8.0

### [2.7.1] - 2026-08-26
- Bumped to Termix 2.7.1

### [2.7.0] - 2026-08-20
- Bumped to Termix 2.7.0

### [2.6.1] - 2026-08-11
- Bumped to Termix 2.6.1

### [2.5.1] - 2026-07-24
- Bumped to Termix 2.5.1

### [2.5.0] - 2026-07-03
- Fixed data persistence across restarts and updates
- Root cause: upstream image declares '/app/data' as a Docker VOLUME, preventing HA bind mounts
- Solution: set 'DATA_DIR=/data' so Termix writes directly to HA's persistent volume
- Fixed permissions on '/data' so the node user can write to it
- Changed port to 9513

### [2.4.1] - 2026-06-24
- Bumped to Termix 2.4.1

### [2.4.0] - 2026-06-19
- Bumped to Termix 2.4.0

### [2.3.2-1] - 2026-06-05
- Fixed data persistence after update (hopefully)

### [2.3.2] - 2026-06-05
- Bumped to Termix 2.3.2

### [2.3.1] - 2026-06-04
- Added 'map: data:rw' to persist data across updates and reinstalls
- Symlink '/app/data → /data' in 'run.sh' to use HA persistent storage
- Bumped to Termix 2.3.1

### [2.2.1] - 2026-05-25
- Initial release as a Home Assistant addon
- Based on 'ghcr.io/lukegus/termix:latest'
- Entry point resolved to '/app/dist/backend/backend/starter.js'
- 'SALT' and 'PORT' injected via 'run.sh' from HA addon options
- HA ingress support on port 8080
