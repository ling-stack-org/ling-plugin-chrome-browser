# Ling for Chrome releases

GitHub Actions type-checks and tests the extension, tests the Rust Native Host, then creates platform archives from the same commit. Running the [Plugin candidates workflow](https://github.com/ling-stack-org/ling-plugin-chrome-browser/actions/workflows/release.yml) with no `release_tag` produces development artifacts.

Preserve the Chrome Web Store extension ID and the `ling.chrome.native.v1` protocol. Follow the [store submission guide](../extension/STORE_SUBMISSION.md) for browser publication. Verify end-to-end registration and connection on both platforms before publishing the Ling runtime package. The plugin package version is independent of the extension and Native Host protocol versions.

For an open-source release, select the source commit and run the workflow with `release_tag` set to the stable tag matching the plugin version. The workflow verifies the arm64 ad-hoc signed Host on macOS and unsigned x64 PE on Windows. Both builds check the extension ZIP and Host against their build metadata. The same checks are available locally on the corresponding platform:

```sh
LING_PLUGIN_RELEASE_PROFILE=open-source LING_PLUGIN_RELEASE_TAG=v0.1.2 corepack pnpm package:mac
```

For a release with a platform publisher certificate, sign the Native Host in `host/dist/native`, set `LING_PLUGIN_RELEASE_TAG` to the matching stable tag, and run `node scripts/stage-runtime.mjs darwin arm64` or `node scripts/stage-runtime.mjs win32 x64` on the corresponding target. The default `platform-signed` profile checks `LING_PLUGIN_DARWIN_TEAM_ID` on macOS or `LING_PLUGIN_WINDOWS_SIGNER_SHA256` on Windows.

Publish the two platform archives and SHA-256 sidecars under the tag pointing to the exact build commit. Record their platform signature status in the release notes. Submit the tag, source commit and platform archive digests to the [official Ling catalog](https://github.com/ling-stack-org/ling-stack/blob/main/docs/design/integrations/plugin-independent-packaging.md). Ling signs the catalog and verifies the packages separately from platform publisher signing.
