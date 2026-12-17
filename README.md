# DFL OS desktop releases

This repository holds only the releases of the DFL OS Mac app. It holds no code and no workflow.

- Source: `devfellowship/monorepo`, folder `desktop/` (private).
- Each release has the `.dmg`, the update archive `DFL OS.app.tar.gz`, its signature `.sig`, and `latest.json`.
- The installed app reads `https://github.com/devfellowship/dfl-os-desktop-releases/releases/latest/download/latest.json` to find an update.
- Every update archive is signed with the updater key. The app refuses an archive with a wrong signature.
- The release tag `probe` is a test channel for the update proofs. It is not for daily use.

Plan: `20261217-os-fast-lists-company-cache-build`, Phase 4, task P4-T4.
