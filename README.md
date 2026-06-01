# Codex Portable Windows Bundle Skill

A Codex skill for packaging Windows applications and selected configuration into portable, shareable ZIP bundles.

## Included Skill

- `windows-portable-app-bundle`

## Why This Exists

Portable packaging is not just compression. A useful bundle should verify the real install location, copy the selected config safely, include a launcher when needed, warn about sensitive configuration, generate checksums for sharing, and inspect the archive before handoff.

## Install

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\windows-portable-app-bundle "$env:CODEX_HOME\skills\"
```

If `CODEX_HOME` is not set, copy it into your user `.codex\skills` directory.
