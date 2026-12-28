# FalkeAI Browser Agent releases

The `main` branch contains update feeds and release automation. Signed `.crx` packages live as assets on versioned GitHub Releases.

## Release flow

Run the signed enterprise release from the source repository's Actions workflow. It builds the enterprise CRX, creates a versioned GitHub Release here, and uploads the asset as `falkeai-browser-agent.crx`. Publishing that release triggers this repository's workflow, which checks the package version and extension ID, then updates the channel feed.

Stable clients use [`updates.xml`](updates.xml), which mirrors [`channels/stable.xml`](channels/stable.xml). Beta clients can use [`channels/beta.xml`](channels/beta.xml). The extension manifest's `update_url` remains:

```json
"update_url": "https://raw.githubusercontent.com/falkeai/falkeai-browser-security-releases/main/updates.xml"
```

Each release asset gets a permanent versioned URL. For example:

```text
https://github.com/falkeai/falkeai-browser-security-releases/releases/download/v2.2.23/falkeai-browser-agent.crx
```

The asset's manifest version must match the Git tag version. Use the signing key for the extension ID already in the feed; keep private signing keys out of Git and GitHub Release assets.

Stable releases update `updates.xml`. Prereleases update `channels/beta.xml`; beta builds must include the beta feed URL in their packaged manifest.
