# Immich Android rehash fix

A patched build of the [Immich](https://github.com/immich-app/immich) Android app that stops the endless upload loop on phones whose camera rewrites a photo shortly after capture.

This is not an official Immich build and it is not affiliated with the Immich team.

**Can I trust this random APK?** I'm the creator of [Immich Public Proxy](https://github.com/alangrainger/immich-public-proxy), but you don't have to take my word for it. The [patches](patches) are about 150 changed lines, so you can read them in a few minutes. The [build workflow](.github/workflows/build.yml) is public: it checks out the official Immich release, applies the patches and builds the APK on GitHub's own runners. Every release carries a build attestation, so you can [verify](#verify-a-download) that your download came from that workflow and not from my laptop.

> **Status: experimental.** The patched app has not yet completed its test period. Do not rely on it as your only backup.

## The problem

Some camera apps (reported on OPPO, OnePlus and Xiaomi phones) write each new photo a second time, a few seconds after capture. The file content changes but its modified date does not.

The Immich app hashes each file once. If it hashes a photo before the second write, it keeps a hash that no longer matches the file. The app then finds no match on the server and uploads the full file again. The server rejects it as a duplicate, and the same happens on every backup run.

Clearing the app data only repairs photos that already exist. New photos get stuck again.

Upstream reports of this problem:

- [immich-app/immich#28576](https://github.com/immich-app/immich/issues/28576) - the open issue that collects the reports. Both pull requests below target it.
- [immich-app/immich#30374](https://github.com/immich-app/immich/issues/30374) - the root-cause analysis. Closed as a duplicate of #28576.
- [immich-app/immich#22024](https://github.com/immich-app/immich/issues/22024) - an earlier report of the same symptom. Closed as a duplicate of #28576.

## The fix

The patch in [`patches/`](patches) contains the logic of two open upstream pull requests:

- [immich-app/immich#30608](https://github.com/immich-app/immich/pull/30608) stores the file size of each local asset and clears the hash when the size changes.
- [immich-app/immich#32932](https://github.com/immich-app/immich/pull/32932) reads the MediaStore generation to catch files that were rewritten in place.

All credit for the fix belongs to the authors of those pull requests. This repository only carries their changes forward to the current Immich release until upstream merges them.

Two things differ from the pull requests:

- The patch does not take a database schema version number, so it cannot collide with upstream migrations. A fresh install creates the new `size` column, and a start-up check adds it again if an upstream migration ever removes it.
- The app installs under its own ID (`io.github.alangrainger.immichrehash`) and name, so it can sit next to the official app.

## Install

1. In the official Immich app, turn off backup. Two apps that back up the same albums waste battery, and the official app will keep looping.
2. Download the APK from the [latest release](../../releases/latest) and install it.
3. Log in and select your backup albums again.

To get updates, add this repository to [Obtainium](https://github.com/ImranR98/Obtainium).

## Verify a download

Every release is built by the [workflow in this repository](.github/workflows/build.yml) and carries a build attestation:

```
gh attestation verify immich-rehash-fix-v4.0.0.apk --repo alangrainger/immich-apk-rehash-fix
```

The release notes also list the SHA-256 fingerprint of the signing certificate.

## How the build works

The repository holds no copy of the Immich source. The workflow:

1. Checks out the official Immich release tag.
2. Applies the patches. If a patch does not apply, the build stops.
3. Builds the release APK with the upstream build scripts and tool versions.
4. Signs the APK in a separate job, so the signing key is never exposed to the build scripts or their dependencies.
5. Publishes the APK, a checksum and a build attestation as a GitHub Release.

## When upstream merges the fix

This repository will publish a final release note. Go back to the official app at that point.

## Licence

Immich is licensed under AGPL-3.0. The patches here are derived from Immich and carry the same licence.
