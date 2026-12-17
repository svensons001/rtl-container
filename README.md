# Ride The Lightning (RTL) container base

A minimal Docker Compose starter for the upstream RTL web interface for Lightning nodes.

This is a deployment template, not a copy or fork of RTL's application source. It contains no production passwords, macaroons, channel backups, wallet data, RTL database/configuration, private host paths, or account-specific node settings.

## Upstream and licensing

- Application source: [Ride-The-Lightning/RTL](https://github.com/Ride-The-Lightning/RTL)
- Container image used by this template: [shahanafarooqui/rtl](https://hub.docker.com/r/shahanafarooqui/rtl)
- RTL is MIT-licensed by Shahana Farooqui; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- This repository's deployment template is licensed to Sven Hotzkow under the PolyForm Noncommercial License 1.0.0; see [LICENSE](LICENSE).

## Start

1. Copy `.env.example` to `.env` and adjust the local paths, Docker network, and LND REST endpoint.
2. Ensure the LND data directory is present at the path configured by `LND_DATA_DIR`. The Compose mount is read-only. Keep wallet, channel, macaroon, and TLS files out of this Git repository.
3. Ensure the external Docker network named by `LIGHTNING_DOCKER_NETWORK` exists and that the LND container is attached to it.
4. Start RTL with `docker compose up -d`.

The UI binds to loopback by default on port 3001. Change `RTL_BIND` in the ignored local `.env` file only if LAN access is intended. Do not expose the UI directly to the public internet.

## Local persistence and secrets

- `data/` stores RTL's local configuration and channel-backup directory; its contents are ignored by Git.
- LND data is mounted read-only from a separately configured host directory and is never copied into this repository.
- The example file contains only generic connection defaults. Put no passwords or macaroon values in Compose, README files, or Git history.

See the [RTL upstream documentation](https://github.com/Ride-The-Lightning/RTL#readme) for application and node configuration.
