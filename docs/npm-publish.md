# Publishing `@yaaif/platform-mcp` (Claude / Codex prerequisite)

The Claude Code plugin does **not** bundle MCP source. Marketplace and
`npx` installs start:

```text
npx -y @yaaif/platform-mcp@1.3.7 --client claude
npx -y @yaaif/platform-mcp@1.3.7 --install --client claude
```

That package is built from
[`yaaif/platform-mcp`](https://github.com/yaaif/platform-mcp).
The marketplace launcher uses the published bridge recorded in
`launcherPackages.claude` in the shared plugin contract.

## Publish checklist (npm org access required)

1. Authenticate to npm with publish rights on the `yaaif` scope:

   ```bash
   npm login
   npm whoami
   ```

2. From a platform-mcp checkout:

   ```bash
   npm test
   npm run build
   npm publish --access public
   ```

   Confirm:

   ```bash
   npm view @yaaif/platform-mcp version
   ```

   Confirm that the returned version matches the release you just published.

3. Update `.mcp.json` and the canonical `platform-mcp/plugin-contract.json` together.
   When Claude uses the default `mcpPackage`, remove the `launcherPackages.claude`
   override. Run `scripts/integrations/sync-plugin-content.py` from the platform monorepo.

4. Smoke-test:

   ```bash
   claude --plugin-dir /path/to/claude-plugin
   ```

   Then `/yaaif-platform:yaaif-doctor`.

Full publish notes:
[`platform-mcp`](https://github.com/yaaif/platform-mcp).

## Local development before npm publish

Point `.mcp.json` (or a local override) at the monorepo build instead of npx:

```json
{
  "mcpServers": {
    "yaaif": {
      "command": "node",
      "args": [
        "/path/to/yaaif-platform/integrations/platform-mcp/dist/cli.js",
        "--client",
        "claude"
      ]
    }
  }
}
```

Build first: `cd integrations/platform-mcp && npm install && npm run build`.
Do not commit a machine-local path to this repository.
