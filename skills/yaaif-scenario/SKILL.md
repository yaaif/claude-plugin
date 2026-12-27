---
name: yaaif-scenario
description: >-
  Create or maintain a YAA\F Scenario (Agent Spec): segments, architecture
  slots, bindings, workflow_design, managed objects (run graders, triggers,
  sandbox environments), coverage, and bidirectional catalog sync.
  Use when the user asks to create a spec/scenario, keep it in sync with live
  objects, sync objects from the spec, or Admin UI Open in Claude Code selected a
  spec_id.
---

# Create and maintain a YAA\F scenario

A **Scenario** is the Admin UI name for a platform **Agent Spec**. APIs and
tools stay `yaaif_agent_spec_*` / `/api/agent-specs`. The spec is the system of
record for spec-driven development. Claude Code plugin creates/updates bind with
`spec_id` + `slot_key` and the platform records those object changes back into
the spec (`catalog_objects`, slot names, `workflow_design`). Use explicit sync
when you need to pull or push the whole inventory.

```
Task Progress:
- [ ] 1. Auth + tenant
- [ ] 2. Select or create the scenario
- [ ] 3. Load spec + coverage
- [ ] 4. Apply create or maintain work through the spec
- [ ] 5. Sync spec ↔ objects, then coverage / optional adopt + publish
```

## Prerequisites

Run `yaaif-auth` first (`yaaif_ensure_session`, `login_if_needed: true`).
Confirm tenant with `yaaif_whoami`.

## Mode A — selected spec (Admin UI / Open in Claude Code)

When the prompt includes `spec_id` (and usually `slug` / `name`):

1. Stay in Claude Code. Do **not** open Admin UI or browser URLs for the scenario.
2. `yaaif_agent_spec_get` with that `spec_id` (id or slug).
3. `yaaif_agent_spec_readiness`, `yaaif_agent_spec_coverage` and, if useful, `yaaif_agent_spec_processing`.
4. Summarize: name, version, status, revision, mapped/drifted slots, readiness blockers, and `workflow_design`.
5. Ask what to change only if the request is vague. Otherwise apply the asked
   maintenance:
   - Every write includes the loaded `expected_version`. On `409`, reload and
     explicitly merge/reapply; never silently overwrite a concurrent edit.
   - Identity / story: `yaaif_agent_spec_update`, with every changed section in
     one `segments` list. Each save raises the version, so parallel saves conflict
   - `yaaif_agent_spec_get` returns an outline. Name the sections you will rewrite
     in `segments` to read their full text first
   - Requirements / architecture: `yaaif_agent_spec_upsert_requirement` and
     `yaaif_agent_spec_upsert_slot` (bulk replacement requires `replace_all`)
   - Bind reuse: `yaaif_agent_spec_bind` (`source` defaults to `agent_spec`)
   - New catalog objects: create via existing skills/tools **with** `spec_id` +
     `slot_key` so they bind automatically
   - Graphs: edit `workflow_design` (or create workflow with `spec_id` and omit
     `workflow_graph` to seed), then preview/apply a to-objects sync
   - Run graders, triggers, sandbox environments: edit the `managed_objects`
     segment (see [Managed objects](#managed-objects)), then preview/apply a
     to-objects sync
   - After object-side edits, preview first with `yaaif_agent_spec_sync_preview`
     then explicitly apply with `yaaif_agent_spec_sync_apply`
   - Make this spec the inventory only through `yaaif_agent_spec_adoption_preview`
     then `yaaif_agent_spec_adopt`
   - Record passed evidence for every `must` requirement; refresh readiness,
     publish, then transition to `active`
6. Finish with `yaaif_agent_spec_readiness` + coverage. Do not create a second spec for the
   same slug.

## Mode B — create a new scenario

If there is no `spec_id`:

1. `yaaif_agent_spec_list` (`q` from the use-case name). Reuse if a match exists.
2. For a multi-capability use case, prefer `yaaif-plan-usecase` / `/yaaif-plan`
   and create the spec immediately after plan approval.
3. Otherwise create now with `yaaif_agent_spec_create`:
   - `slug` kebab-case, unique in the tenant
   - `name`, `description`
   - `segments` from the use-case story (identity, problem_outcome, architecture, benefits_value; include
     `workflow_design` when ambient graphs are planned)
   - `slots` from the intended catalog objects (`kind` + `expected_name` +
     `slot_key`)
4. Store `spec_id`. Every later create (`yaaif_agent_create`,
   `yaaif_ambient_workflow_create`, `yaaif_skill_create`, MCP deploy, approval
   strategy) must pass `spec_id` + `slot_key`.
5. After creates, preview/apply catalog sync, attach verification evidence, and
   check readiness before publishing or activation.

## Mode C — apply spec → objects (or adopt live drift)

`/yaaif-sync-scenario` or when the user asks to keep the scenario in sync:

1. Resolve `spec_id` (prompt, list, or last selected scenario).
2. `yaaif_agent_spec_get` + readiness + coverage.
3. Direction (always preview before applying):
   - **Apply** (default): spec → live catalog
     (`yaaif_agent_spec_sync_preview` `to_objects`, then `yaaif_agent_spec_sync_apply`).
     Use after editing `workflow_design`, slot `expected_name` or
     `managed_objects`. Skill pack files are not overwritten.
   - **Adopt** (explicit): live catalog → spec
     (`yaaif_agent_spec_sync_preview` `from_objects`, then `yaaif_agent_spec_sync_apply`).
     Overwrites Scenario-owned names, graphs and `managed_objects` entries with
     their live state. Use only to take live drift, not as the default finish
     step after create/bind.
4. Report updated slots, applied objects, `managed_objects` changes, `errors`,
   skipped items, and remaining drift.

## Managed objects

Slot objects (agents, skills, workflows, MCP servers, ...) are created outside
the Scenario and *bound* to a slot. The `managed_objects` segment is different:
the Scenario declares run graders, triggers and sandbox environments, and a
to-objects sync creates, updates and deletes them. Set it with
`yaaif_agent_spec_update_segment` (`segment_key: "managed_objects"`, JSON in
`payload`):

```json
{
  "version": 1,
  "graders": [
    {"key": "accuracy", "workflow_slot_key": "wf.intake", "name": "Accuracy",
     "description": "Did the run file the request correctly?", "enabled": true,
     "spec": {
       "questions": [{"id": "correct", "type": "boolean",
                      "question": "Was the request filed under the right category?"}],
       "min_pass_rate": 0.9, "eval_candidates": true}}
  ],
  "triggers": [
    {"key": "on-failure", "workflow_slot_key": "wf.intake", "kind": "platform_event",
     "name": "On failure", "config": {"event_types": ["ambient.run.failed.v1"]}}
  ],
  "sandbox_environments": [
    {"name": "intake-etl", "description": "ETL sandbox",
     "image": "ghcr.io/acme/etl@sha256:<64 hex>",
     "cpu_millis": 2000, "memory_bytes": 2147483648,
     "allowed_hosts": ["api.example.com"],
     "connections": [{"connection": "sap", "actions": ["read"]}]}
  ]
}
```

- **Graders** score finished runs of a workflow with an LLM judge. `spec`:
  `questions` (`id`, `type` `boolean` | `choice` | `scale`, `question`, plus
  `expect` / `options` / `accept` / `skip_on`), optional `applies_when`,
  `pass_threshold` / `fail_threshold` (default 0.7 / 0.3), `min_pass_rate`
  (0..1), `model_config_id` (empty = tenant default), `eval_candidates` (failing
  runs become candidate eval cases for review). `sample_rate` applies to chat
  graders only; workflow graders grade every run. A new grader version starts
  only when `spec` changes, so a re-sync never regrades runs.
- **Triggers**: `kind` `cron` (`config.cron_expr`, `timezone`), `kafka`
  (`kafka_topic`, optional `jsonpath_filter`), `webhook`, `platform_event`
  (`event_types`: exact types such as `ambient.run.failed.v1`,
  `ambient.run.grade_failed.v1`, `ambient.grader.standing_changed.v1`,
  `chat.turn.grade_failed.v1`, or a prefix like `ambient.run.*`; optional
  `jsonpath_filter` on the event envelope). Changing `kind` recreates the
  trigger.
- **Webhook secrets never go in a Scenario**: `config.webhook_secret` is
  rejected. A secret is generated on create and kept on update; read or rotate
  it through the trigger API.
- **Sandbox environments** belong to the tenant, not a workflow (no
  `workflow_slot_key`). `name` is lower-case letters, digits and dashes;
  `image` must be pinned by digest (`@sha256:`). Applied through
  code-execution-service, which checks size limits and egress on apply;
  `connections` must already exist. Skipped when code execution is not
  configured.

Rules:

- **Keys**: every entry is identified by `key`, or by `name` when `key` is
  omitted, unique within its kind (and workflow). Renaming an entry keyed by
  its name is a delete plus a create; give graders and triggers an explicit
  `key` to rename them in place.
- **Workflow binding**: graders and triggers name their workflow with
  `workflow_slot_key`, the `slot_key` of a `workflow` slot of this Scenario,
  and that slot must be bound before preview/apply. Rebinding the slot to
  another workflow moves them (`replace`: old object deleted, new one created).
- **Preview → apply**: saving the segment only validates shape (unknown fields
  are a `400`). `yaaif_agent_spec_sync_preview` (`to_objects`) lists
  `create` / `update` / `replace` / `delete`; apply it with
  `yaaif_agent_spec_sync_apply` passing the `preview_id` (single use, 15
  minutes) and the current `expected_version`. A failure on one object is
  reported in `errors` and the rest still apply.
- **Idempotent**: unchanged objects are not written; re-syncing an unchanged
  Scenario previews and applies nothing.
- **Removing an entry deletes the object** the Scenario created on the next
  apply. Only objects the Scenario created are ever updated or deleted; an
  object made outside it, even with the same name, is never touched (a grader
  name already taken on the workflow fails with a conflict).
- **Drift / adopt**: live edits to owned objects show as sync conflicts
  (`slot_key` like `grader:wf.intake/accuracy`). Resolve them with
  preview/apply: `to_objects` to restore the Scenario, or `from_objects`
  (adopt) to copy the live state into the segment and forget objects deleted
  live. After adopt, apply previews nothing.

## Ground rules

- Prefer **reuse** of existing agents / skills / workflows / MCP tools; bind them.
- Never invent MCP or local tool names. Discover via catalog / local-tools first.
- Chat→ambient skills still need `list_ambient_workflows` and
  `trigger_ambient_workflow`.
- Do not hardcode tenant business copy into YAA\F core services; keep it in
  skills / MCP tools / this spec’s segments.
- Credentials stay on MCP server profiles, not skill-pack `credentials.yaml`; use `yaaif_credential_*` and `yaaif_mcp_credential_*` as described in [the credential guide](../yaaif-create-mcp/references/credentials.md). Reserve `yaaif_api_key_*` for MCP → YAA\F platform APIs.
- To copy between servers, use `yaaif_scenario_copy` with source/destination profile ids. Review the dry-run, then confirm. It creates a draft without bindings/history/provenance or secrets; never use release import to force another tenant's snapshot into place.
- Live update/delete of bound agents, ambient agents, workflows, and MCP
  servers is observe-by-default (drift only). Do not ask to flip a tenant to
  `require` until Apply/Adopt is in regular use; `require` 409s those writes.
