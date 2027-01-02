# FalkeAI Browser Agent releases

The `main` branch contains update feeds and release automation. Signed `.crx` packages live as assets on versioned GitHub Releases.

## Release flow

Run the signed enterprise release from the source repository's Actions workflow. It builds the enterprise CRX, creates a versioned GitHub Release here, and uploads the asset as `falkeai-browser-agent.crx`. Publishing that release triggers this repository's workflow, which checks the package version and extension ID, then updates the channel feed.

If Actions cannot run, create the signed CRX on a Mac by running `bash scripts/package-enterprise-crx-manual.sh` in the source repository; it prompts for the existing PEM key path and destination folder. Then commit the CRX here with a versioned filename such as `falkeai-browser-agent-v2.2.21.crx`, and update `channels/stable.xml` and `updates.xml` to point to its `raw.githubusercontent.com` URL. This manual path updates the extension feed but does not create a GitHub Release or a `/releases/download/...` asset. Use only a CRX produced by the enterprise signing process; its manifest version must match the feed version and its signing key must match the extension ID below.

The enterprise package is Jio-targeted and includes the Jio browser permission. The stable feed should point to a signed CRX built by the default enterprise build. Rebuild and sign the enterprise package before publishing updates; older CRXs do not gain the Jio permission just because the feed points to them.

Stable clients use [`updates.xml`](updates.xml), which mirrors [`channels/stable.xml`](channels/stable.xml). Beta clients can use [`channels/beta.xml`](channels/beta.xml). The extension manifest's `update_url` remains:

The enterprise extension ID is `kjlfgipmgkpacemhakompfblnaoeoljm`. The CRX signing key must continue to produce this ID so installed clients accept updates.

```json
"update_url": "https://raw.githubusercontent.com/falkeai/falkeai-browser-security-releases/main/updates.xml"
```

Automated GitHub Release assets get a permanent versioned URL. For example:

```text
https://github.com/falkeai/falkeai-browser-security-releases/releases/download/v<version>/falkeai-browser-agent.crx
```

The asset's manifest version must match the Git tag version. Use the signing key for the extension ID already in the feed; keep private signing keys out of Git and GitHub Release assets.

Stable releases update `updates.xml`. Prereleases update `channels/beta.xml`; beta builds must include the beta feed URL in their packaged manifest.

## Chrome install error: `CRX_REQUIRED_PROOF_MISSING`

The enterprise CRX is signed with FalkeAI's extension key, not Google's Chrome Web Store key. The CRX itself is CRX3 and includes a developer proof for the extension ID above. `CRX_REQUIRED_PROOF_MISSING` can appear if Chrome is asked to install the `.crx` directly instead of fetching it through the managed self-hosted update flow.

In Google Admin Console, add the extension by ID, choose **From a custom URL**, and set that URL to the update manifest (`updates.xml` for stable), then select **Force install**. Do not enter the `.crx` asset URL there: Chrome expects the XML update manifest, whose `codebase` points to the CRX. The current stable manifest URL is:

```text
https://raw.githubusercontent.com/falkeai/falkeai-browser-security-releases/main/updates.xml
```

Chrome Enterprise's [self-hosted extension instructions](https://support.google.com/chrome/a/answer/9867568) describe this setup. On the managed client, check `chrome://policy` for policy errors and `chrome://extensions` for the install status after policy sync.

For the manual Git path, the stable feed URL instead points directly to the versioned file committed on `main`, for example:

```text
https://raw.githubusercontent.com/falkeai/falkeai-browser-security-releases/main/falkeai-browser-agent-v2.2.28.crx
```
