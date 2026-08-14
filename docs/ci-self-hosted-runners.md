# Self-hosted CI runners

Autonoma CI uses self-hosted GitHub Actions runners instead of GitHub-hosted or Blacksmith runners.

Required labels:

- General Linux: `self-hosted`, `linux`, `x64`
- Docker/build Linux: `self-hosted`, `linux`, `x64`, `docker`

Runner requirements:

- Node 24, pnpm, Docker/buildx, AWS CLI-compatible credentials via workflow secrets, kubectl, and Tailscale support for deploy workflows.
- Docker image workflows use standard `docker/setup-buildx-action` and `docker/build-push-action`.
- Do not use `useblacksmith/*`, `ubuntu-latest`, or `blacksmith-*` labels.
- Prefer local runner disk caches over GitHub Actions cache storage.
