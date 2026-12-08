---
name: yaaif-sync-scenario
description: Apply a YAA\F Scenario onto catalog objects, or explicitly adopt live catalog drift
---

Use the `yaaif-scenario` skill in **sync** mode. Authenticate first if needed
(`yaaif-login` / `yaaif-auth`).

Resolve `spec_id` from the prompt, or `yaaif_agent_spec_list` / the last
selected scenario.

- **Apply** (default; after editing `workflow_design`, slot names or
  `managed_objects` on the spec): `yaaif_agent_spec_sync_preview` `to_objects`,
  then `yaaif_agent_spec_sync_apply`. Creates, updates or deletes the declared
  run graders, triggers and sandbox environments; an entry removed from
  `managed_objects` deletes the object the Scenario created.
- **Adopt** (explicit; overwrites Scenario-owned names/graphs and
  `managed_objects` entries from live objects): `yaaif_agent_spec_sync_preview`
  `from_objects`, then `yaaif_agent_spec_sync_apply`.

Preview, then apply with the preview's `preview_id` (single use, 15 minutes)
and the current `expected_version`. A preview lists only real changes; an
unchanged Scenario previews and applies nothing. Report `managed_objects`
changes and any per-object `errors`. Finish with `yaaif_agent_spec_readiness` and
`yaaif_agent_spec_coverage`. Stay in Claude Code; do not open Admin UI URLs.
