# SakuraWorkshop Releases

This is the public release channel for Sakura Workshop.

- This repository contains release packages and checksums only.
- Application source code remains in the private repository: https://github.com/xlixin84-del/SakuraWorkshop-Updates
- Windows builds are produced by GitHub Actions and attached to GitHub Releases.
- Never upload project databases, scripts, generated videos, local `data/` folders, API keys, or private source code here.

## Automated publishing

The workflow in `.github/workflows/build-and-release.yml` checks out the tagged private source, reads `SakuraWorkshop-V15.1.1-source.tar.gz` from the root of that repository, builds the Windows desktop app, packages it without local user data, calculates SHA256, and publishes a GitHub Release.

One-time setup:
1. The source archive must exist at the root of the private repository as `SakuraWorkshop-V15.1.1-source.tar.gz`.
2. Add `SOURCE_REPO_TOKEN` to this public repository's Actions secrets. It needs read-only Contents access to the private source repository.
3. Add `RELEASES_REPO_TOKEN` to the private source repository's Actions secrets. It needs Contents write access to this public release repository.

After setup, pushing a version tag such as `v15.2.0` to the private source repository triggers the Windows build and release.
