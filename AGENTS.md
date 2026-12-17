# Drycc Filer — Agent Instructions

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project

Filer is a specialized wrapper for rclone services with an automatic exit
mechanism, designed for rclone file serving in containerized environments
where automatic cleanup is essential. It launches `rclone serve` commands
with various backends and protocols, and exposes a `/_/ping` endpoint: if
no ping arrives within the configured `--interval`, both the wrapper and
the rclone service shut down.

## Build and Test

README commands: `make build` and `make test`. Makefile targets:
`test-style` (lint), `test-unit` (`go test --race ./...`), `test`
(build plus both, then `_tests/test.sh`), `test-cover`, `build`
(= `podman-build`), and `podman-build`.
