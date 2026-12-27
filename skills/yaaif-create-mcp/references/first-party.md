# Develop a first-party MCP server

Take a project from source to production from the user's own editor. The user clones, commits and tests with their own tools. YAA\F pushes the review branch, builds, deploys and rolls back. YAA\F keeps its Git token; never ask for it.

If a tool named here is missing, the installed bridge is older than this guide. Say so, and use `yaaif_mcp_source_preview` and `yaaif_mcp_source_publish` for the push. The rest of the older flow works the same.

## 1. Check and create

1. `yaaif_mcp_source_settings` returns the repository, base branch, change policy and build readiness. If `builds.ready` is false, tell the user the reason and next step.
2. Find an existing project with `yaaif_mcp_source_list`.
3. For a new one, call `yaaif_mcp_source_create_check` with the same inputs you will create with. Fix what it reports, or tell the user what an administrator must do. Then call `yaaif_mcp_source_create` with a new `operation_id`. Use `runtime` `http` for a server and `stdio` for a desktop tool. Set `adopt: true` for a folder that already has files. A separate `repository` needs the source settings permission.

## 2. Write and commit

1. Clone the project's repository with the user's own Git access. If they have none, use `yaaif_mcp_source_read`, `yaaif_mcp_source_preview` and `yaaif_mcp_source_publish`, which need no clone.
2. For a new project, call `yaaif_mcp_scaffold` with `kind` `server` or `desktop` and the project's folder as `project_directory`. Keep the returned `checks`, `container_port` and `mcp_path`.
3. Edit, run the checks and commit. Keep secrets, `.env` and build output out of commits.

## 3. Push and review

1. `yaaif_mcp_source_push_preview` with the `source_id`, the clone's absolute `directory` and a `title`. It lists the commits and files and changes nothing. If the base branch is missing, run `git fetch origin`.
2. Show the user the summary, then make the exact `yaaif_mcp_source_push` call it returns. It opens or updates the review.

## 4. Build and test

- **Server:** `yaaif_mcp_source_rebuild_test` with a new `run_id`, the pushed `commit`, the `change_id`, `container_port` and `mcp_path`.
- **Desktop tool:** `yaaif_mcp_source_build_all` with the commit, `change_id`, a new `group_id` and the `platforms`. Then `yaaif_mcp_source_install_test` on a worker the user chose, and a safe call to one of its tools. Keep the `worker_receipt`.

Follow a build with `yaaif_mcp_source_build_status` and `wait_seconds: 50`. It returns as soon as the build finishes, so do not poll faster. If a build fails, read `yaaif_mcp_source_build_logs`, fix, commit, push and build the new commit.

## 5. Merge and release

1. `yaaif_mcp_source_merge` with the `review_number`, the tested commit and its `run_id`. A desktop tool also needs `worker_test`. For GitLab and Bitbucket, the user merges on that site.
2. Build the merge commit again, without `change_id`.
3. **Server:** `yaaif_mcp_source_deploy`, then the returned status call with `wait_seconds: 50` until `release_state` is `confirmed`.
4. **Desktop tool:** `yaaif_mcp_source_release_preview`, then the exact `yaaif_mcp_source_release_package` call it returns. Install with the desktop package tools after the user picks the workers.

## 6. Roll back a server

1. `yaaif_mcp_source_releases` with the `deployment_id` lists the builds the server ran.
2. Show them to the user. After they choose, make that release's exact `rollback_call`. Nothing is rebuilt; settings, credentials and data stay as they are.
3. Follow the returned status call until `release_state` is `confirmed`.

To undo a desktop release, install the earlier version with the desktop package tools.
