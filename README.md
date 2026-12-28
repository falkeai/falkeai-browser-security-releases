# FalkeAI Browser Agent releases

This repository hosts signed browser extension releases and the update manifest used by managed installations.

## Automatic updates

The extension package must include an `update_url` in its `manifest.json` before it is packed:

```json
"update_url": "https://<release-host>/updates.xml"
```

For each release, update [`updates.xml`](updates.xml) with the packaged extension version and the HTTPS download URL for its CRX. The version in the XML must match the version in the CRX manifest.

Keep the signing key secure and use the same key for releases that must retain the same extension ID. Do not add private keys, credentials, or internal deployment details to this repository.

The update manifest and CRX must be reachable by the target browsers without an interactive sign-in. Self-hosted extension installation and update behavior depends on browser and organization policy.
