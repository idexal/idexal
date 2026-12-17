# Updates and upgrades

Idexal releases use `MAJOR.MINOR.PATCH` version numbers. The release channel
is shown with the version, for example `Idexal 4.1.0 · Alpha`.

## Channels

| Channel | Meaning |
|---|---|
| Alpha | Early access; features may change and rough edges are documented. |
| Beta | Feature-complete candidate; installer, upgrade, and rollback paths are being verified. |
| Stable | Supported release for everyday use. |
| LTS | A Stable line maintained for an extended support window. |

## Upgrade rules

- Read the target release notes before upgrading.
- Verify the SHA-256 checksum before running an installer or binary.
- Nothing should be downloaded or installed without the user's acceptance,
  unless the user explicitly enabled automatic updates.
- Keep the previous installer available until the new version has started and
  your workspace has been verified.
- To roll back, install the previous published release from the official
  Releases page and follow any version-specific notes.

## Release record

Every published version belongs in the official
[Releases page](https://github.com/idexal/idexal/releases), with its downloads,
checksums, supported platforms, changes, and known limitations. The
[CHANGELOG](../CHANGELOG.md) is the long-term release record.
