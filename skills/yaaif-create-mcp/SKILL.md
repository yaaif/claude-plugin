---
name: yaaif-create-mcp
description: >-
  Scaffold a YAA\F MCP server. HTTP servers deploy as Kubernetes MCPServer resources.
  Command/stdio servers publish to the
  desktop Package Registry from a local codebase. Mint/bind scoped API keys when
  the MCP calls platform APIs. For customer/partner workspaces without monorepo access.
---

# Create MCP tools and deploy on YAA\F

```
Task Progress:
- [ ] 1. Auth + tenant
- [ ] 2. Choose HTTP deploy vs command/stdio package
- [ ] 3. Design tool contracts
- [ ] 4. Scaffold / implement
- [ ] 5a. HTTP: image + yaaif_mcp_deployment_*
- [ ] 5b. Command: yaaif_desktop_tool_package_publish
- [ ] 6. Register / install onto workers
- [ ] 7. External credentials / API key (as required)
- [ ] 8. Verify catalog
```

## Prerequisites

`yaaif-auth` completed.

## Develop a first-party server

1. Confirm the session and selected tenant. Call `yaaif_mcp_source_settings` to see the configured Git remote, target branch, and change policy. Admins connect the remote in **YAAIF Settings → MCP Source**.
2. List managed projects with `yaaif_mcp_source_list`. Create a project with `yaaif_mcp_source_create`, or set `adopt: true` with the existing relative directory. For a new HTTP server, use the Go or Python scaffold and include its source files in the first change.
3. Read files and the current head with `yaaif_mcp_source_read`. Use a new change UUID for a new change. Keep that UUID when updating an existing review branch.
4. Call `yaaif_mcp_source_preview` with the expected head, commit message, and file edits. A rename is a deletion and addition in the same commit. Review the diff and call `yaaif_mcp_source_publish` with the same inputs, `prepared_at`, `preview_hash`, and `confirm: true`. Use the configured provider review, or resolve a stale-head response by reloading the branch and preparing a new preview.
5. Call `yaaif_mcp_source_rebuild_test` with the pushed commit SHA and a new run UUID. Include the change UUID for a pull-request branch. For HTTP, supply the container port and MCP path. For stdio, choose the worker platform.
6. Poll `yaaif_mcp_source_build_status`. When the HTTP preview is ready, inspect its discovered tools and runtime logs. When a stdio build reports `artifact_ready`, use `yaaif_mcp_source_install_test` with an explicitly selected test worker and confirm installation from the worker status.
7. After merge, test the exact target-branch SHA if it differs from the tested branch SHA. Use `yaaif_mcp_source_deploy` for a ready HTTP build and an existing release deployment. Use the Package Registry install/upgrade operations for desktop targets.

OpenCode routes these operations through `yaaif_mcp` with `source_*` actions. Use `action: help` to inspect the operation schema.

## Choose transport

| Runtime | Path |
|---------|------|
| Streamable HTTP / SSE (container URL) | Deployment-service below |
| Local command / stdio on a desktop worker (`.exe`, `node`, `python`) | [references/desktop-packages.md](references/desktop-packages.md) |

Command MCP (SAP GUI, Node stdio): **do not** `yaaif_mcp_deployment_create`. Inspect then publish:

1. `yaaif_desktop_tool_package_inspect` (`source_dir` absolute)
2. `yaaif_desktop_tool_package_publish` (`mode` `add` \| `update` \| `upsert`)
3. Worker lifecycle: `yaaif_desktop_tool_package_worker_status` → `yaaif_desktop_tool_package_install` / `_upgrade` / `_uninstall`
4. Registry delete: `yaaif_desktop_tool_package_delete` (does not uninstall from workers)

## Preflight (HTTP only)

Check `yaaif_deployment_settings_status` for Kubernetes, controller, and platform readiness. See [deployment workflow](references/deploy-methods.md).

## Design

Write short contracts (name, description, inputs). Names become catalog names — keep them stable snake_case. See [references/templates.md](references/templates.md).

Decide whether tools call external systems, **YAA\F platform APIs**, or both. External secrets use [references/credentials.md](references/credentials.md). Platform calls use a scoped **API key** (not platform S2S) from [references/api-keys.md](references/api-keys.md).

## External credentials

Call `yaaif_features` first. If `credentials` is `unavailable`, upgrade api-server; if `permission_denied`, request `api.credentials.read` for inspection and `api.credentials.write` for changes.

For external HTTP authentication, create write-only values with `yaaif_credential_create`, register with `yaaif_mcp_server_create` + `header_mappings`, then refresh. For tool-argument secrets, configure `yaaif_mcp_credential_profile_upsert` (`field_map` + `arg_injection`) and `yaaif_mcp_credential_mapping_upsert` at tenant, skill, or personal scope. Follow [references/credentials.md](references/credentials.md); skills only reference profile names and never contain `credentials.yaml` or secret values.

## Scaffold

`yaaif_mcp_scaffold` with kebab `name` (no `-mcp-service` suffix), `language` `go`|`python`, and absolute `workspace_root`.

Implement tools, build/push an image the customer's deployment-service can pull.

## Full deploy

1. `yaaif_mcp_deployment_create` (`auto_register` + `auto_import_tools` true)
   - `transport_type`: `STREAMABLE_HTTP` (default) or `SSE` — never raw `HTTP`
2. `yaaif_mcp_deployment_deploy`
3. Poll `yaaif_mcp_deployment_status` (`phase`, `status.conditions`, `generated_endpoint`, `resource.namespace`)
4. Logs: `yaaif_mcp_deployment_logs`
5. Kubernetes runtime: `yaaif_mcp_deployment_k8s_status` (pod + Deployment)
6. `yaaif_mcp_deployment_register` if needed

## Day-2 lifecycle

- `yaaif_mcp_deployment_update` then `yaaif_mcp_deployment_redeploy`
- `yaaif_mcp_deployment_stop`
- `yaaif_mcp_deployment_delete` (`cascade_agent` default true)

## API key (when MCP calls platform APIs)

Ambient/desktop tool calls often have **no user JWT**, so MCP pods must carry their own scoped credential:

1. `yaaif_api_key_create` with least scopes (typically `context_store:read` + `context_store:write`; add `approvals:read` only if needed)
2. Prefer allowlist `allowed_mcp_server_ids` when the server id is known
3. `yaaif_api_key_bind_deployment` with `credential_id` from create `binding_hints` + `deployment_id` (`redeploy: true` when safe) — or `yaaif_mcp_deployment_redeploy`
4. Do **not** put `YAAIF_PLATFORM_S2S_*` / desktop connection keys / AI-gateway keys into MCP env
5. Alternate binding: skill/tool field_map `api_key` → `headers.X-YAAIF-Platform-Key`

Plaintext from create/rotate is shown **once** — bind immediately; do not paste into skill files.

Skip this section when the MCP only talks to external systems and never calls YAA\F APIs (and email outbound already uses `yeo-` keys, not these API keys).

## Cross-server copy

Use `yaaif_mcp_server_copy` with source/destination profile ids. Preview first, then confirm. It copies endpoint metadata and non-secret header mappings only, never credential ids, profiles, mappings, literal headers, or tool refresh calls. Rebind destination credentials explicitly after review.

## Fallback

`yaaif_mcp_link_or_create` against an already-running endpoint; optional `yaaif_mcp_server_refresh`. Still mint/bind an API key if that endpoint calls platform APIs. Use when deployment-service is unavailable or the MCP runs outside YAA\F-managed Kubernetes.

## Verify

`yaaif_mcp_tools_list` — confirm exact tool names before wiring skills/workflows.
`yaaif_desktop_tool_packages_list` — confirm command MCP packages in the Package Registry.
`yaaif_credential_list`, `yaaif_mcp_credential_profiles_list`, and `yaaif_mcp_credential_mappings_list` — confirm external secret metadata and bindings without reading values.
`yaaif_api_key_list` — confirm credential linked when platform calls are in scope.
