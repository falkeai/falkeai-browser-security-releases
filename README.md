# FalkeAI Browser Security releases

## Configure automatic Chrome updates

Chrome checks the update manifest for extensions that were packaged with an `update_url`. Add this field to the extension's `manifest.json` **before packing the CRX**:

```json
"update_url": "https://raw.githubusercontent.com/falkeai/falkeai-browser-security-releases/main/updates.xml"
```

Keep using the same private `.pem` key when packing every release. It preserves the extension ID. Never commit or publish the `.pem` file.

The update manifest is [updates.xml](updates.xml). For each release, update its `version` to the exact `version` in the packaged `manifest.json`, and point `codebase` at the downloadable CRX. The current committed CRX is named `falkeai-browser-agent-v2.2.18.crx`, while its embedded manifest reports version `2.2.21`; the update manifest currently reflects the embedded version. Keep the tag, asset filename, and packaged version aligned in future releases.

Chrome on Windows and macOS only allows self-hosted extensions through enterprise policies. Linux has a manual self-hosting path. See [Chrome's distribution guide](https://developer.chrome.com/docs/extensions/how-to/distribute) and [self-hosting guide](https://developer.chrome.com/docs/extensions/how-to/distribute/host-on-linux).

The current CRX does not contain an `update_url`, so publishing `updates.xml` alone will not enable automatic updates for copies already installed from that CRX. Repack with the field included, then distribute that package through the supported installation path.
