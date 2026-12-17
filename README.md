# SakuraWorkshop Releases

This is the public release channel for Sakura Workshop.

- This repository contains release packages, checksums, and version metadata only.
- Application source code remains in the private repository: https://github.com/xlixin84-del/SakuraWorkshop-Updates
- Stable releases are built on Windows GitHub Actions runners and attached to GitHub Releases.
- Do not upload project databases, scripts, generated videos, local `data/` folders, API keys, or private source code here.

## Automated publishing

The workflow in `.github/workflows/build-and-release.yml` receives a publish event from the private source repository, checks out the tagged source, builds the Windows desktop application, creates an update ZIP without user data, computes SHA256, and publishes both files to a GitHub Release.

One-time setup is required:
1. Add the source archive to the private source repository at `build-source/SakuraWorkshop-source.tar.gz`.
2. Add a fine-grained token as `SOURCE_REPO_TOKEN` in this public repository's Actions secrets (Contents: read on the private source repository).
3. Add a fine-grained token as `RELEASES_REPO_TOKEN` in the private source repository's Actions secrets (Contents: write on this public release repository).

After setup, pushing a version tag such as `v15.2.0` to the private source repository automatically triggers a Windows build and publishes the release here.
