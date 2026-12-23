# TEXTER MORGAN Updates

This public repository is used only to distribute compiled TEXTER MORGAN Windows releases.

- The application source code remains in a separate private repository.
- `latest.json` is the public update manifest consumed by the in-app updater.
- Windows Setup executables are attached to GitHub Releases, not committed to this repository.
- Each manifest includes the release version, HTTPS download URL, SHA-256 digest and exact package size.

The release workflow in the private build repository publishes the installer and updates `latest.json`.
