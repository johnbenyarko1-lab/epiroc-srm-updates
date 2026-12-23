# Epiroc Service Report Manager — Official Releases

Owner-controlled distribution repository for the Epiroc Service Report Manager (SRM).

## Permanent application link

**Open SRM directly:** https://johnbenyarko1-lab.github.io/epiroc-srm-updates/

This permanent GitHub Pages address opens the current online application directly. Users do not need to browse the repository or select a release file.

## Current application build

- Latest uploaded application build: **v3.8.6 — Daily Fleet Register Fix**
- Application file: `releases/Epiroc_SRM_v3_8_6_Daily_Fleet_Register_Fix.html`
- The permanent Pages entry point redirects to that file.
- The repository's existing GitHub Releases page and signed update manifest have not yet been advanced to v3.8.6. The manifest currently identifies v3.7.4, and the latest GitHub Release entry previously published is v3.8.2. Do not treat those older records as proof that v3.8.6 is already an official signed release.

## Important update and data behaviour

- Users who open or refresh the permanent application link load the version currently targeted by the Pages entry point.
- Users who already have an older copy open must refresh/reopen the permanent link to load the latest web build.
- A new web build does **not** automatically synchronise locally saved reports between different users or devices. Each user's browser-local data remains separate unless a shared database/synchronisation service is deliberately configured.
- The in-app signed update mechanism is separate from the Pages entry point. It requires a valid Owner-signed manifest matching the exact release file. Do not replace the manifest or publish a claimed signed release without signing the exact HTML bytes using the Owner's private ECDSA key on the Owner's trusted computer.

## Release security

- Releases are approved and signed by the Owner.
- The public verification key is published in `keys/OWNER_PUBLIC_KEY.pem`.
- The Owner private signing key must NEVER be committed, uploaded, attached to an issue, or stored in GitHub Actions.
- Each signed release manifest carries an ECDSA P-256 signature and SHA-256 digest of the exact application file.
- Client applications verify the signature and digest before offering an update.
- Never publish private keys, access packages, credentials, customer reports, fleet records or personal data in this repository.

## Release checklist

1. Review and test the release HTML.
2. Upload the new versioned HTML file.
3. Calculate SHA-256 and sign the exact final HTML bytes using the Owner private key offline.
4. Verify the signature locally with the published public key.
5. Publish the signed manifest and create the matching GitHub Release/tag.
6. Update the permanent Pages entry point to the new versioned HTML file.
7. Confirm the Pages URL returns the expected version.
8. Test update notification and signature verification from a separate installation.

See [docs/RELEASE_PROCESS.md](docs/RELEASE_PROCESS.md) for the Owner release procedure.
