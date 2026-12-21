# Deploy an HTTP MCP server

YAAIF deployment-service reconciles HTTP servers as Kubernetes `MCPServer` resources. Check `yaaif_deployment_settings_status` before rollout.

For first-party projects, submit and test a pushed commit with `yaaif_mcp_source_rebuild_test`. Check `yaaif_mcp_source_build_status` for the commit, image digest, preview deployment ID, build log, and discovered tools. Promote with `yaaif_mcp_source_deploy` after building the target-branch revision.

For an already published image, create a draft with `yaaif_mcp_deployment_create`, call `yaaif_mcp_deployment_deploy`, then inspect `yaaif_mcp_deployment_status`. Use `yaaif_mcp_deployment_k8s_status` for pods and `yaaif_mcp_deployment_logs` for runtime output. Register the server if automatic registration is disabled.

Registry credentials authorize image pulls. Runtime secrets use `secret_env` and client secret headers. Use a scoped platform API key for MCP servers that call YAAIF APIs.
