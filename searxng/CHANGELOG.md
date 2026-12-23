# Changelog

For the SearXNG changelog, go to: https://github.com/searxng/searxng/commits/master

---

## SearXNG Home Assistant app changelog

## 2026.12.23
- Bumped SearXNG to 2026.12.23

## 2026.12.18
- Bumped SearXNG to 2026.12.16

## 2026.12.08
- Bumped SearXNG to 2026.12.6

## 2026.11.29
- Bumped SearXNG to 2026.11.29

## 2026.11.21
- Bumped SearXNG to 2026.11.21

## 2026.11.13
- Bumped SearXNG to 2026.11.13

## 2026.11.06
- Bumped SearXNG to 2026.11.5

## 2026.10.31
- Bumped SearXNG to 2026.10.30

## 2026.10.28
- Bumped SearXNG to 2026.10.27

## 2026.10.24
- Bumped SearXNG to 2026.10.23

## 2026.10.20
- Bumped SearXNG to 2026.10.19

## 2026.10.17
- Bumped SearXNG to 2026.10.16

## 2026.10.14
- Bumped SearXNG to 2026.10.13

## 2026.10.12
- Bumped SearXNG to 2026.10.11

## 2026.10.08
- Bumped SearXNG to 2026.10.7

## 2026.10.02
- Bumped SearXNG to 2026.9.30

## 2026.09.24
- Bumped SearXNG to 2026.9.23

## 2026.09.17
- Bumped SearXNG to 2026.9.17

## 2026.09.15
- Bumped SearXNG to 2026.9.15

## 2026.09.10
- Bumped SearXNG to 2026.9.10

## 2026.09.08
- Bumped SearXNG to 2026.9.8

## 2026.09.06
- Bumped SearXNG to 2026.9.5

## 2026.09.03
- Bumped SearXNG to 2026.9.2

## 2026.08.26
- Bumped SearXNG to 2026.8.22

## 2026.08.10
- Bumped SearXNG to 2026.8.10

## 2026.07.22
- Bumped SearXNG to 2026.7.22

## 2026.07.15
- Bumped SearXNG to 2026.7.15

## 2026.07.7
- Bumped SearXNG to 2026.7.7

## 2026.6.15-2

- Fixed entrypoint to use SearXNG's venv granian directly
- Embedded settings and run script into Dockerfile (no rootfs needed)

## 2026.6.15-1

- Initial release
- Wraps SearXNG latest (Granian/ASGI server) on port 6789
- Hardened settings: image proxy, POST method, no autocomplete, no public instance
- Auto-generated secret key on first run
- Persistent settings and cache in /data
