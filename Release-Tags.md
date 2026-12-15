# Release tags

[Kosha v1.18.3](https://github.com/sriinnu/kosha-discovery/releases/tag/v1.18.3) was published on December 15, 2026. Its [source commit](https://github.com/sriinnu/kosha-discovery/commit/d78ce8ddad78bb9c43eb8be1a749560fc089a08f) and [npm package](https://www.npmjs.com/package/@sriinnu/kosha-discovery/v/1.18.3) identify the same release. The MCP server now finishes writing pending responses when the client closes its input. See the [Changelog](Changelog) for details.

## Pin a workflow

Use the versioned tag to stay on this release. For an immutable source reference, use the full commit SHA.

```yaml
- uses: sriinnu/kosha-discovery@v1.18.3
```

The [v1 tag](https://github.com/sriinnu/kosha-discovery/tree/v1) moves with stable 1.x releases. Check the [latest release](https://github.com/sriinnu/kosha-discovery/releases/latest) before choosing a new version.

## Install the same CLI

```sh
npm install --global @sriinnu/kosha-discovery@1.18.3
kosha --version
```

The [Homebrew formula](https://github.com/sriinnu/homebrew-tap/blob/main/Formula/kosha.rb) follows the current release. For setup instructions see the [Kosha site](https://kosha.srinivas.dev/) and [MCP guide](MCP-Server).
