# Changes

Notable changes to DKC, newest first. The rules for recording a change and for
cutting a version are in [Maintaining this file](#maintaining-this-file).

## Unreleased

### Added

- After every documentation-site publication, a best-effort `notify IndexNow`
  job submits the pages that publication changed to IndexNow search engines.
  Operators can run the same step with `make site-indexnow`. See
  [docs/SITE.md](docs/SITE.md#search-engine-notification).
- Two Single Redirect rules give each site page one public address: plaintext
  and query-bearing site requests, and `/index.html`, redirect to the canonical
  HTTPS URL. Operators add them after the new site build is published. See
  [docs/CLOUDFLARE_CACHE.md](docs/CLOUDFLARE_CACHE.md#8-redirect-site-aliases).
- The documentation site measures visits with Google Analytics, which loads
  only after a visitor accepts the new cookie consent dialog. See
  [docs/SITE.md](docs/SITE.md#analytics-and-consent).

### Changed

- Pull requests that change only Markdown documentation or the documentation
  site skip the kernel builds and package matrix; the fast tier and the site
  check still run. See
  [.github/workflows/README.md](.github/workflows/README.md).
- The documentation site is easier for search engines to index. The home page
  is addressed as `/` everywhere, each page has its own meta description from
  its lead paragraph, the sitemap dates each page by its source's last commit,
  and `robots.txt` names search and AI-search fetchers in an explicit allow
  group. Site builds now need complete Git history. See
  [docs/SITE.md](docs/SITE.md#search-engines).

### Fixed

- Debian `linux` 7.3.7-1 and later build again. Those uploads add `make` to the
  headers test dependencies, which stopped the overlay before any build. The
  overlay now renames only the headers package on that line, so dependencies
  Debian adds there later do not stop the build. See
  [debian-overlay/README.md](debian-overlay/README.md).

## 0.4.0 - 2026-11-12

### Added

- Linux 7.3 has an independent source profile, packaging overlay, and kernel
  selftest policy. Scheduled builds can qualify Debian's 7.3 source while
  preserving the reviewed policies of older series. See
  [config/source-profiles/README.md](config/source-profiles/README.md).
- The documentation is published as a searchable site at
  `https://dkc-linux.romancello.net/`, generated from the tracked Markdown and
  served from the same origin as the APT repository. `make site` builds and
  audits it offline. The `site` workflow checks every pull request, keeps the
  result as a three-day preview artifact, and publishes each relevant push to
  `main`. Operators must add the rewrite, allow-list, and cache rules first. See
  [docs/SITE.md](docs/SITE.md) and
  [docs/CLOUDFLARE_CACHE.md](docs/CLOUDFLARE_CACHE.md#7-serve-the-documentation-site).
- Pull requests report one aggregate `pull request result` check from `ci` that
  fails unless every pull-request job succeeded. Together with the site's
  `documentation site` check, it is the intended required check for `main`. See
  [docs/MAINTAINER_SETUP.md](docs/MAINTAINER_SETUP.md#required-pull-request-checks).
- `make fast` and `make lint` run Ruff lint and format checks over all project
  Python, and `make fmt` also formats Python. The rule set is in `ruff.toml`.
  See [docs/BUILD.md](docs/BUILD.md#python-layout-and-tooling).

### Changed

- All project Python is now the `dkc` package. The former `scripts/*.py`,
  `scripts/in-container/*.py`, and the Python embedded in shell scripts are
  entry points in `dkc/cli/`, run as `python3 -m dkc.cli.<name>`, and strict
  type checking covers them. See
  [docs/BUILD.md](docs/BUILD.md#python-layout-and-tooling).
- The packaging overlay is split into the reviewed edits in
  `debian-overlay/edits.py`, which keep their GPL-2.0-only license, and the MIT
  engine in `dkc/overlay.py`. See [debian-overlay/README.md](debian-overlay/README.md).
- The downstream revision is now 4. Moving the build inputs changes the
  build-policy digest, so the next publication carries a new package version
  built with an unchanged kernel configuration.
- Repository publication reuses existing immutable objects without sending
  their bodies again or downloading them twice. CI now shows sanitized phase,
  object, byte, and elapsed-time progress and retains phase timings in its
  publication evidence. See [docs/STORAGE.md](docs/STORAGE.md).
- `make storage-publication-replay` tests a saved signed bootstrap repository
  through the actual publisher and a local HTTPS fixture without production
  credentials, external network access, or another kernel build.
- The README opens with a link line and an at-a-glance summary so it also works
  as the site's home page.

### Fixed

- Package audits compare metapackage migration commands with the exact
  source-package templates, including Debian 7.3's bug-directory migration,
  while rejecting extra commands, unsafe paths, and mismatched kernel targets.
- VM preparation errors now retain their diagnostic logs before scratch
  cleanup, including failures that exit directly and signals.
- Clean package clients can read the temporary repository with APT's sandbox
  user even when the operator uses a private file-creation mask.

### Security

- The toolbox image contains one tool that does not come from Debian: Ruff,
  pinned by index digest. Only the lint and format targets run it, never a
  secret-bearing job. See [docs/SECURITY.md](docs/SECURITY.md).

## 0.3.0 - 2026-10-29

### Added

- The kernel build image can rebuild Debian 13 packages with DKC patches from
  one ledger, `container/patched-packages.toml`. The newest source is selected
  across every Debian 13 suite, patches must apply without fuzz, and the
  results exist only inside the build image. See
  [docs/BUILD.md](docs/BUILD.md#patched-build-inputs).

### Changed

- The kernel is compiled and linked with Clang/LLVM 22 from Debian 13 main.
  Headers now depend on `clang-22`, `lld-22`, and `llvm-22`, so installing them
  no longer needs `trixie-backports`; the LLVM 21 packages become
  autoremovable after the upgrade. See
  [docs/USER_INSTALL.md](docs/USER_INSTALL.md#llvm-tools-for-headers).
- Clean-client and KVM package tests now install headers on Debian 13 without
  any backports suite.
- Pull-request CI builds the container image bundle from the pull request's own
  checkout and loads it in every job, so kernels, selftests, VMs, and package
  clients run on the toolchain the pull request proposes. Pull requests no
  longer use the published registry bundle; trusted runs still do. A separate
  `workflow_run` workflow running default-branch code deletes those image
  archives after every pull-request run, whatever its conclusion. See
  [.github/workflows/README.md](.github/workflows/README.md).
- The kernel toolchain (LLVM major and rustc suite) is selected only in
  `config/toolchain.env`. Committed overlay patches carry an `@LLVM_MAJOR@`
  placeholder, the image takes the selection as build arguments without
  defaults, and tests check behavior instead of copies of version literals. See
  [docs/BUILD.md](docs/BUILD.md).
- `DKC_REVISION` is raised to 3 because the build image definition and the
  LLVM major are build-policy inputs. The lifecycle therefore rebuilds the
  already published Debian source with Clang 22 as `+dkc13.3` packages. See
  [docs/MAINTAINER_SETUP.md](docs/MAINTAINER_SETUP.md#rebuilding-one-debian-source-version).

### Fixed

- Storage reads now survive a stalled or dropped connection. A body-read
  timeout aborted the live-pool export of a scheduled lifecycle, because the
  client neither caught it nor retried reads. Reads now retry transport
  failures, HTTP 429, and transient 5xx responses up to three attempts, while
  writes still retry only HTTP 429. See [docs/STORAGE.md](docs/STORAGE.md).

## 0.2.0 - 2026-10-28

### Added

- [TODO.md](TODO.md) plans the switch to Clang/LLVM 22, which would let headers
  users drop Debian backports. It records the bindgen blocker, a compatibility
  review of Linux 7.1, 7.2, and 7.3-rc7, the readiness criteria, and the
  concrete switch steps.

### Changed

- Kernel Rust code is now compiled with the Debian 13 backports `rustc` 1.96,
  which uses LLVM 22, while C stays on Clang 21 and LLD 21. The build image no
  longer requires rustc and Clang to share an LLVM major, because Linux
  compiles Rust to native objects that kernel LTO does not merge. See
  [docs/BUILD.md](docs/BUILD.md).
- `DKC_REVISION` is raised to 2 because the build image definition is a
  build-policy input. The lifecycle therefore rebuilds the already published
  Debian source with the new toolchain as `+dkc13.2` packages instead of
  reporting `blocked`. See
  [docs/MAINTAINER_SETUP.md](docs/MAINTAINER_SETUP.md#rebuilding-one-debian-source-version).
- The kernel build image now requires bindgen to keep the fields of
  forward-declared C structs, and its check that bindgen does not load the
  Debian 13 libclang 19 now fails the build. Debian 13's bindgen fails the new
  check with libclang 22, which keeps the toolchain on Clang 21 for now. See
  [debian-overlay/COMPATIBILITY.md](debian-overlay/COMPATIBILITY.md).
- A manual run of the `container images` workflow from any branch or tag other
  than `main` now builds and verifies all three images with read-only
  permissions instead of skipping every job. Only `main` still publishes. See
  [.github/workflows/README.md](.github/workflows/README.md).
- The `v4` flavor is no longer scheduled for periodic manual qualification.
  Its build code stays in the source tree, but DKC neither builds nor publishes
  it, because `v3` already runs Linux's runtime-selected AVX-512 code. See
  [docs/BUILD.md](docs/BUILD.md#release-flavor-policy).

### Fixed

- The weekly `container images` rebuild failed after Debian 13 backports
  withdrew the LLVM 21 build of `rustc` for amd64. It builds again.
- A newer push to a pull request now actually cancels the superseded CI run.
  Job conditions used `always()`, which GitHub keeps true on cancellation, so
  the old kernel builds ran to completion while the new run waited. A manually
  cancelled trusted run now stops as well. See
  [.github/workflows/README.md](.github/workflows/README.md).

## 0.1.0 - 2026-09-29

The first versioned baseline. It summarizes everything the project implements
at this point rather than listing individual changes.

### Kernel packages

- Rebuilds the newest authenticated Debian Sid `src:linux` for Debian 13
  (`trixie`) on `amd64` without any Sid userspace. See
  [docs/USER_INSTALL.md](docs/USER_INSTALL.md).
- Publishes the `v2` and `v3` flavors, compiled for the x86-64-v2 and
  x86-64-v3 psABI baselines. The `v4` flavor is implemented and kept for
  periodic manual qualification, but it is not distributed. See
  [config/flavors/README.md](config/flavors/README.md).
- Compiles and links the kernel with Debian-packaged Clang/LLVM 21 and LLD. The
  default is ThinLTO.
- Installs every binary in the collision-free `dkc-linux-*` namespace, with
  stable metapackages. Stock Debian kernels stay installable as a fallback.
- Keeps the Debian 13 kernel image layout in `/boot` for `linux-base` 4.12.
  Headers depend on the matching `clang-21`, `lld-21`, and `llvm-21` from
  `trixie-backports`, so DKMS and out-of-tree modules build with the kernel's
  own toolchain.
- Builds the directly installable image instead of going through Debian's
  separate Secure Boot signing stage. DKC kernels therefore do not boot with
  UEFI Secure Boot enforcement enabled.
- `scripts/dkc-cpu-select` checks whether a machine meets a flavor's CPU
  baseline.

### Debian source handling

- Discovers the Sid source from Debian's signed index and passes a hash-bound
  source inventory to every later stage.
- Keeps every assumption about one upstream series in a source profile,
  currently `7.1` and `7.2`. Profile selection is exact and fail-closed. See
  [config/source-profiles/README.md](config/source-profiles/README.md).
- Generates the packaging overlay from anchored edits and applies those edits
  directly. Each committed overlay patch must describe exactly the lines that
  are applied. A newer upload that only moves the context still builds; a
  changed anchor stops it. See
  [debian-overlay/README.md](debian-overlay/README.md).
- Applies the selftest source fixes with their changed lines exact and their
  context relaxed. A fix that the source already carries is recorded as already
  present. See [docs/KERNEL_TESTING.md](docs/KERNEL_TESTING.md).
- Publishes one complete, deterministic downstream source package with every
  binary release.

### Build and validation

- Runs every build and test step through `make` in ephemeral rootless Podman
  containers or KVM guests. Local targets need no `sudo`. See
  [docs/BUILD.md](docs/BUILD.md).
- Records a build identity that covers the Debian source, the build policy, the
  toolchain image, and the LTO mode.
- Each flavor passes the package and dependency audits, a complete Kbuild
  command audit, a disassembly-level SIMD audit, and attestation replay.
- Each flavor then passes KVM boot, the maintained kernel selftest profile, the
  DKMS and module checks, removal, and fallback to the stock kernel.
- Reconciles the packages across flavors, then installs the image and the
  headers in clean Debian 13 clients before signing.
- `make fast` runs the offline unit, type, shell, language, and Make checks.
  `make release-preflight` checks the real source, overlay, toolchain, and
  dependency closure.

### Repository and publication

- Publishes one signed common binary and source APT repository. The primary
  archive key stays offline; CI signs with one protected subkey. See
  [docs/KEYS.md](docs/KEYS.md).
- Publishes to provider-neutral S3-compatible storage with conditional writes,
  lease fencing, signed authoritative state, and idempotent convergence after a
  failure in any phase. See [docs/PUBLISHING.md](docs/PUBLISHING.md) and
  [docs/STORAGE.md](docs/STORAGE.md).
- Retains the newest three upstream series, optionally under a whole-storage
  byte limit. Retired objects get signed tombstones and exact bounded deletion.
  See [docs/RETENTION.md](docs/RETENTION.md).
- Serves the public endpoint through an operator-maintained delivery cache. CI
  holds no CDN credential. See
  [docs/CLOUDFLARE_CACHE.md](docs/CLOUDFLARE_CACHE.md).

### Automation

- An unattended GitHub Actions lifecycle checks Debian four times a day. It
  builds, tests, signs, and publishes a new source version, and treats an
  unchanged one as a no-op. Production runs only from canonical `main`. See
  [.github/workflows/README.md](.github/workflows/README.md).
- Pull requests run the complete build and qualification graph without
  production secrets and never publish.
- Sealed release caches let a failed later stage retry without rebuilding. Each
  flavor uploads a compact, checksummed evidence artifact.

## Maintaining this file

- Record every change that users, operators, or contributors can notice as one
  entry under `## Unreleased`, in the same change that makes it. Noticeable
  changes include packages and installation, repository contents or signing,
  the lifecycle and CI behavior, make targets, source profiles and the overlay,
  build identity, and validation or acceptance rules. Refactoring,
  test-only changes, and typo fixes need no entry.
- Group entries under `### Added`, `### Changed`, `### Fixed`, `### Removed`,
  and `### Security`, in that order, and omit empty groups. `0.1.0` is the one
  exception: it is a baseline summarized by area.
- Write each entry as one or two plain English sentences that say what changed
  and whom it affects. Link the document that holds the details instead of
  repeating them.
- Keep entries self-contained. Do not name private plans, workflow run numbers,
  secrets, non-public endpoints, account identifiers, bucket names, or storage
  providers.
- The project version follows [Semantic Versioning](https://semver.org/). It is
  independent of the kernel package versions, which follow the Debian source
  version plus the DKC revision.
    - A patch version adds only fixes and robustness improvements that keep
      every documented contract.
    - A minor version adds a capability, a supported upstream series, or a
      flavor. Below `1.0.0` it also carries any incompatible change.
    - From `1.0.0` on, a major version carries an incompatible change to the
      installed-system contract: the repository location, suite, or key;
      package names; or the supported Debian release.
- Cutting a version is an operator decision. Rename `## Unreleased` to
  `## X.Y.Z - YYYY-MM-DD` and start a new `## Unreleased` above it. The
  operator may then tag that commit `vX.Y.Z`.
- Edit a released section only to correct a factual error.
