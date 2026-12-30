# App releases

Public, signed Android APK release hub for Waktu Solat and Couch Browser.

- APK binaries are attached to versioned GitHub Releases; no APK source, private signing key or credential belongs here.
- Each app has an independent update manifest under `updates/`: `waktu-solat.json` and `couch-browser.json`.
- An app checks its manifest's `versionCode`, then verifies the downloaded APK's SHA-256, package identity, version and original signing certificate before passing it to Android's installer for user confirmation.
- Never replace an existing release asset or reuse a version code for different bytes.

## Publishing a new version

1. Build and test the already-signed APK in its existing app workspace. Confirm package, increasing versionCode, signer, SHA-256, and absence of embedded credentials.
2. Push the APK and matching manifest to `staging/package.apk` and `staging/manifest.json` on the reusable `release-staging` branch. If the connector cannot transfer a large APK in one request, replace the APK file with exactly two binary parts named `staging/package.part.00` and `staging/package.part.01`; remove the old single APK or leftover parts when switching formats. The publisher concatenates parts in fixed order, then independently verifies the full signed APK. Mixed, missing or unexpected staging files are rejected.
3. The single **Publish verified APK** workflow validates the staged inputs, publishes the exact signed APK as a GitHub Release asset, and independently downloads it to verify SHA-256. It never rebuilds an app or uses an app signing key. It may verify an existing identical release but never overwrites its assets.
4. After independent public download verification, publish the reviewed manifest on `main` at `updates/<app>.json`. The manifest URL uses the immutable asset URL under `releases/download/<app>-v<version>/<filename>.apk`.

The staging branch carries only public release inputs; main contains the update manifests and reusable publisher. Do not stage private development files or signing keys.
