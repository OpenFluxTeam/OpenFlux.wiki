# Build and Releases

**How to build the core and how each release channel works — the CLI, the exit-node binary, and the nightly prereleases.**

> **Status / Canonical location** — Released, core **v0.15.1** / **node-v1.8.1**. Canonical prose: `core/docs/building-and-releases.md`. Workflows live in `core/.github/workflows/`. Release *base* rule: [[ADR-001]]. Version lines: [[Versioning-and-Release-Lines]].

---

## Build

```bash
go mod tidy
go build -o openflux .
```

Cross-build the exit node (Linux amd64), stripped:

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -trimpath -o openflux-linux .
```

A slimmer **exit-only** binary (no desktop node-wizard, no pinned install script) builds with `-tags exitnode` — this is what `node-release.yml` publishes.

**Requirements:** Go (exact version in `go.mod`); Android NDK r27+ for the Android client (`build_android.sh`); Xcode 26.6+ for iOS (`build_ios.sh`, `build_ios_app.sh`); a Linux VPS for a VPS-hosted exit (`l3` needs root, `l4` doesn't — and the no-VPS exit needs neither, see [[Run-without-a-VPS]]).

## CI

- **`ci.yml`** — every push and PR: `go test ./...` (with and without `-race`), `go vet`, a cross-build matrix (linux/windows/darwin × amd64/arm64, plus linux/arm), and an isolated Linux raw-socket/UDP/ICMP test inside a disposable network namespace (`tunnel/l3` via `unshare --net`).
- **`node-install.yml`** — exercises the whole SSH-wizard install path (`deploy/node-install.sh`: plan → apply with a sudo password → update/rollback → remove) against ten Linux distributions in Docker/systemd containers, on any push/PR touching `deploy/` or `provision/`.

## Release channels

| Channel | Tag | Workflow | What it publishes |
|---|---|---|---|
| **CLI** (client + exit) | `vX.Y.Z` | `release.yml` | CLI for Linux (amd64/arm/arm64), Windows (386/amd64/arm64), macOS (amd64/arm64) + `SHA256SUMS.txt`; release notes from the matching `CHANGELOG.md` section. |
| **Exit-node core** | `node-vX.Y.Z` | `node-release.yml` | Just the Linux exit core (`-tags exitnode`, amd64/arm64/arm), **reproducible** build. |
| **Nightly** | `nightly-<date>-<commit>` | `nightly.yml` | A GitHub *prerelease*: the same cross-compile + the script dev tools (`scriptsign`/`scripttest`/`scriptbundle`) for every OS. No self-update; a current build to point at. |

### The node-release hash gate (don't bypass)

`node-release.yml` **fails instead of publishing** if the built binaries' SHA-256 hashes don't match the ones pinned in `deploy/node-install.sh`. A mismatch would mean an app's pinned installer and the actual release had silently diverged — so a node release and the installer that fetches it are always in lockstep. See [[Node-Install-Script]].

### Nightly branch mechanics

A nightly runs on a push to the `nightly` branch (how a test build is cut), nightly via cron if that branch has an un-built commit, or manually. **One build per commit** ever; only the **newest 7** nightly releases/tags are kept (older auto-deleted). Full detail: [[Nightly-Channels]].

## Releasing (the base rule)

Cut a release branch from the **previous release tag** of that line, never `main` or a worktree, and verify ancestry before tagging — [[ADR-001]]. A fix that must ship is landed on `main` **and** cherry-picked onto the release branch, never assumed present.

> **Invariants — do not break**
> - `node-release.yml`'s hash gate is a safety interlock between the installer and the release — never disable it to "just publish".
> - Release notes come from `CHANGELOG.md`; keep the changelog section accurate for the tag.
> - Reproducible node builds (`-trimpath`, no VCS stamp, empty build id) must stay reproducible — don't add nondeterministic build inputs.
> - Cut from the previous release **tag** ([[ADR-001]]).

**See also:** [[Versioning-and-Release-Lines]] · [[ADR-001]] · [[Nightly-Channels]] · [[Signing-and-Keys]] · [[Node-Install-Script]] · [[Signing-and-Packaging-flux]]
