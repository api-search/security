---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Papaya Authentication
name_suffix: Authentication
oauth_flows: []
overview: Papaya declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Papaya
provider_slug: papaya-fyi
scheme_count: 4
schemes:
- applies_to: https://papaya.fyi/api/v2/mcp
  env_var: PAPAYA_MCP_CREDENTIAL
  errors:
  - 401 invalid_mcp_credential
  - 401 ingest_credential_not_allowed (an SDK key was used)
  - 403 app_scope_denied (credential created for a different agent)
  expiry: set at creation, default 90 days; revocable
  header: 'Authorization: Bearer <credential>'
  issued_from: Workspace -> MCP Access in the Papaya app (workspace owners and admins only)
  name: Papaya MCP credential
  prefix: ppy_mcp_
  scheme: bearer
  scope: one workspace and one agent; optional "Allow data source management"
  type: http
- applies_to: https://papaya.fyi/api/v2/mcp
  evidence: The unauthenticated 401 says "Send a Papaya MCP credential or OAuth access token in the Authorization header."; protected-resource metadata at https://papaya.fyi/api/v2/.well-known/oauth-protected-resource names authorization server https://dvczimtokktsbyowtxic.supabase.co/auth/v1 with scopes openid, email, profile.
  name: OAuth access token (MCP)
  type: oauth2
- applies_to: https://papaya.fyi/api/v1/ingest/otel and the Papaya SDKs
  header: 'Authorization: Bearer <PAPAYA_KEY>'
  issued_from: SDK Keys in the Papaya app; one key per agent
  name: Papaya SDK key
  prefix: ppy_live_
  scheme: bearer
  source: https://papaya.fyi/docs/claude-managed-agents
  type: http
- applies_to: https://papaya.fyi/app/ask/mcp
  name: None (public website MCP)
  source: https://papaya.fyi/agents.md
  type: none
slug: papaya-fyi-authentication
source_filename: papaya-fyi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://papaya.fyi/docs/mcp\ndocs: https://papaya.fyi/docs/mcp\nname: Papaya authentication\nschemes:\n- name: Papaya MCP credential\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <credential>'\n  prefix: ppy_mcp_\n  applies_to: https://papaya.fyi/api/v2/mcp\n  issued_from: Workspace -> MCP Access in the Papaya app (workspace owners and admins only)\n  expiry: set at creation, default 90 days; revocable\n  scope: one workspace and one agent; optional \"Allow data source management\"\n  env_var: PAPAYA_MCP_CREDENTIAL\n  errors:\n  - 401 invalid_mcp_credential\n  - 401 ingest_credential_not_allowed (an SDK key was used)\n  - 403 app_scope_denied (credential created for a different agent)\n- name: OAuth access token (MCP)\n  type: oauth2\n  applies_to: https://papaya.fyi/api/v2/mcp\n  evidence: The unauthenticated 401 says \"Send a Papaya MCP credential or OAuth access token in the Authorization header.\"; protected-resource\
  \ metadata at https://papaya.fyi/api/v2/.well-known/oauth-protected-resource names authorization server https://dvczimtokktsbyowtxic.supabase.co/auth/v1 with scopes openid, email, profile.\n- name: Papaya SDK key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <PAPAYA_KEY>'\n  prefix: ppy_live_\n  applies_to: https://papaya.fyi/api/v1/ingest/otel and the Papaya SDKs\n  issued_from: SDK Keys in the Papaya app; one key per agent\n  source: https://papaya.fyi/docs/claude-managed-agents\n- name: None (public website MCP)\n  type: none\n  applies_to: https://papaya.fyi/app/ask/mcp\n  source: https://papaya.fyi/agents.md\n"
source_yaml_url: https://artifacts.apis.io/papaya-fyi/authentication/papaya-fyi-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Agents
- Observability
- LLM Evaluation
- MCP
- OpenTelemetry
- Developer Tools
- Artificial Intelligence
---
