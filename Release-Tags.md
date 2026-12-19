# Release tags

[Kosha v1.19.0](https://github.com/sriinnu/kosha-discovery/releases/tag/v1.19.0) was published on December 18, 2026. Its [source commit](https://github.com/sriinnu/kosha-discovery/commit/d1aa12f70da2624dcde6c338d9bc988cc2c44848) and [npm package](https://www.npmjs.com/package/@sriinnu/kosha-discovery/v/1.19.0) identify the same release. This release adds OpenCode Zen and Go discovery. Kosha now uses the context thresholds and cache prices published by models.dev. See the [Changelog](Changelog) for details.

## Pin a workflow

Use the versioned tag to stay on this release. For an immutable source reference, use the full commit SHA.

```yaml
- uses: sriinnu/kosha-discovery@v1.19.0
```

The [v1 tag](https://github.com/sriinnu/kosha-discovery/tree/v1) moves with stable 1.x releases. Check the [latest release](https://github.com/sriinnu/kosha-discovery/releases/latest) before choosing a new version.

## Install the same CLI

```sh
npm install --global @sriinnu/kosha-discovery@1.19.0
kosha --version
```

The [Homebrew formula](https://github.com/sriinnu/homebrew-tap/blob/main/Formula/kosha.rb) follows the current release. For setup instructions see the [Kosha site](https://kosha.srinivas.dev/) and [MCP guide](MCP-Server).
