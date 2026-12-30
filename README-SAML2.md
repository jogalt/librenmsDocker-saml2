# LibreNMS SAML2 Docker image

This fork publishes `jogaltanon/librenms-saml2:latest` with
`socialiteproviders/saml2:^4.8` installed in LibreNMS.

## Design

The repository keeps LibreNMS upstream-owned files unchanged in Git. In
particular, `Dockerfile`, `docker-bake.hcl`, `rootfs/`, `examples/`, and `test/`
are allowed to sync directly from `librenms/docker:master`.

This fork owns the workflows, `.saml2/prepare-dockerfile.py` and this README.
Each runner applies SAML2 and security changes to its own Dockerfile and
rootfs checkout. Those generated changes stay in the build workspace.

## Parallel builds

Four independent jobs run the upstream `image-all` Bake target, each with a
single platform and a separate cache. GitHub schedules up to four at once.
A failed job leaves the others running so their logs remain available.

| Platform | GitHub runner | Execution |
| --- | --- | --- |
| `linux/amd64` | `ubuntu-24.04` | Native |
| `linux/arm64` | `ubuntu-24.04-arm` | Native |
| `linux/arm/v7` | `ubuntu-24.04` | QEMU arm |
| `linux/s390x` | `ubuntu-24.04` | QEMU s390x |

Each job pushes its image by digest. The merge job checks that all four
digests are distinct, come from the same commit and cover the platforms
in upstream's `docker-bake.hcl`. A change to the upstream platform list
blocks promotion until the runner matrix and checks match the new list.

## Update LibreNMS

Run the `sync-upstream` workflow against `master`.

It fetches and merges `librenms/docker:master`, checks that fork-owned files
are unchanged, verifies there are no unexpected fork-only files, pushes the
updated `master`, and invokes `build-saml2` if upstream changed.

## Build manually in GitHub

Run the `build-saml2` workflow against `master`. No local Docker build is
required.

## Safety behavior

If upstream changes the Composer-install portion of its Dockerfile enough that
the injector can no longer identify it unambiguously, the build fails instead
of guessing or silently publishing an image without SAML support.

## Security hardening and promotion gate

The build updates Alpine packages within the selected release and checks
Python dependencies with `pip check`. It uses `s6-setuidgid` for the CLI and
collector scripts and checks both PHP handlers as the LibreNMS user.

The merge job publishes the combined candidate as `sha-<12-character-commit>`
and verifies its platform list. Scout scans each platform by the combined
index digest. A fixable High or Critical finding in an Alpine or Python
package blocks promotion. Go findings remain informational. Only after all
four platforms pass does the promotion job tag the scanned digest as `latest`.

`sync-upstream` runs hourly at minute 17 and supports manual dispatch.
If upstream has not changed, it skips the build.

## Composer security remediation

The build starts with LibreNMS's release lock. A single targeted update
resolves SAML2, Socialite, phpseclib and the production packages listed in
`.saml2/prepare-dockerfile.py`. Composer keeps the application's version
constraints. PHP checks that the SAML provider and LightSAML load successfully.

The complete production audit is logged. High, Critical or unscored
advisories fail the build. Low and Medium findings and abandoned packages
remain visible for review.
