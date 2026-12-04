# Lyrion Music Server for TerraMaster TOS 7

Offline preparation materials for the official Lyrion Music Server Docker image.

## Upstream

- Project: https://github.com/LMS-Community/slimserver
- Official site: https://lyrion.org/
- Docker Hub image: `lmscommunity/lyrionmusicserver`
- Pinned image digest: `sha256:431e95037a4b5109575e1353c1da6ca49b6071e9a619dd8e1dbec9ae205ee7fa`
- Upstream license: GNU General Public License v2; see the upstream `License.txt`.

## TOS packages

| Architecture | App ID | Package |
|---|---|---|
| x86_64 | `lyrion-extra-tnas` | `releases/lyrion-extra-tnas_1.0.0.tar.gz` |
| aarch64 | `lyrion-extra-tnas-arm64` | `releases/lyrion-extra-tnas-arm64_1.0.0.tar.gz` |

Both packages contain exactly `config.ini`, `docker-compose.yml`, a 14-locale language file, and an SVG icon. The Compose file uses Docker Hub, an immutable digest, non-root UID/GID, absolute `/Volume1/DockerAppData/...` bind mounts, health checking, and no host networking or privileged mode.

## Verification

- x86_64 NAS `10.18.8.154`: HTTP 302, restart passed, persistence passed.
- aarch64 NAS `10.18.8.138`: HTTP 302, restart passed, persistence passed.
- Official `TOSAppSelfTestingTool` v1.0.3: both packages returned `check passed`.

Evidence: `../extra100-lyrion-dual-runtime-evidence-20261204.json` and `../extra100-lyrion-official-tool-validation-20261204.json`.

This repository material is prepared offline. No TerraMaster application or review submission has been created.
