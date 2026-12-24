# Bench USB — updates

This public repository is the update feed for **Bench USB**. The program checks `version.json` here when it starts, and if a newer version is listed it offers the user an update.

- `version.json` — the latest version number, the download link, and a short note.
- `BenchUSB.exe` — the latest program.

**This repository must stay public** so that every customer's copy can read it. It holds no source code and no secrets — only the finished program and its version number.

## Releasing a new version
1. Build a new `BenchUSB.exe` from the private source repo with a higher `AssemblyVersion`.
2. Replace `BenchUSB.exe` here.
3. Set the new number in `version.json`.
4. Commit. Every copy already out there will offer the update on its next start.
