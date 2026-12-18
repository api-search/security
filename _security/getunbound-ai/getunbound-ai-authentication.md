---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Unbound Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unbound declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Unbound
provider_slug: getunbound-ai
scheme_count: 4
schemes:
- docs: https://docs.getunbound.ai/llm-gateway/overview
  header: 'Authorization: Bearer <your-key>'
  name: gatewayBearer
  notes: Keys belong to one user, are created in the dashboard (LLM Gateway → Keys), are shown once, can be limited to specific models and a monthly budget, and expire after 30, 60 or 90 days or never. Revoke Key can't be undone.
  scheme: bearer
  surface: LLM Gateway (https://api.getunbound.ai/v1)
  type: http
- docs: https://docs.getunbound.ai/llm-gateway/overview
  in: header
  name: gatewayApiKey
  parameter: x-api-key
  surface: LLM Gateway (Anthropic-compatible root https://api.getunbound.ai)
  type: apiKey
- docs: https://docs.getunbound.ai/cli/authentication
  name: cliApiToken
  notes: Tokens are generated under Settings → API Tokens, shown once for 30 seconds, carry Full Access or per-area levels (analytics, logs, policies, configuration × none/view/edit), and are used with `unbound login --api-key <token>` or the UNBOUND_TOKEN environment variable. Browser `unbound login` creates a token named cli-login:<machine> valid for 90 days by default (7, 30, 60 or 90 days via --expires-in-days).
  surface: Unbound CLI backend
  type: apiKey
- docs: https://docs.getunbound.ai/mcp-server
  name: mcpOAuth
  notes: The connecting app opens Unbound in a browser for sign-in and an Allow consent screen; a sign-in lasts 30 days; apps can be revoked under Settings → API Tokens → Connected Apps. Only Admins and Analytics Viewers can connect. Read-only access. No scopes or OAuth endpoint URLs are documented.
  surface: Unbound MCP Server (https://mcp.getunbound.ai/mcp)
  type: oauth2
slug: getunbound-ai-authentication
source_filename: getunbound-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.getunbound.ai/llm-gateway/overview\ndocs: https://docs.getunbound.ai/llm-gateway/keys\nsummary: No OpenAPI is published, so this profile is read from the docs. The LLM Gateway takes a per-user LLM Gateway key as a Bearer token or an x-api-key header. The CLI backend uses API tokens (browser login mints a 90-day cli-login token; headless use passes a generated token). The remote MCP server uses an OAuth browser sign-in that lasts 30 days.\nschemes:\n- name: gatewayBearer\n  type: http\n  scheme: bearer\n  surface: LLM Gateway (https://api.getunbound.ai/v1)\n  header: 'Authorization: Bearer <your-key>'\n  docs: https://docs.getunbound.ai/llm-gateway/overview\n  notes: Keys belong to one user, are created in the dashboard (LLM Gateway → Keys), are shown once, can be limited to specific models and a monthly budget, and expire after 30, 60 or 90 days or never. Revoke Key can't be undone.\n- name: gatewayApiKey\n  type:\
  \ apiKey\n  in: header\n  parameter: x-api-key\n  surface: LLM Gateway (Anthropic-compatible root https://api.getunbound.ai)\n  docs: https://docs.getunbound.ai/llm-gateway/overview\n- name: cliApiToken\n  type: apiKey\n  surface: Unbound CLI backend\n  docs: https://docs.getunbound.ai/cli/authentication\n  notes: Tokens are generated under Settings → API Tokens, shown once for 30 seconds, carry Full Access or per-area levels (analytics, logs, policies, configuration × none/view/edit), and are used with `unbound login --api-key <token>` or the UNBOUND_TOKEN environment variable. Browser `unbound login` creates a token named cli-login:<machine> valid for 90 days by default (7, 30, 60 or 90 days via --expires-in-days).\n- name: mcpOAuth\n  type: oauth2\n  surface: Unbound MCP Server (https://mcp.getunbound.ai/mcp)\n  docs: https://docs.getunbound.ai/mcp-server\n  notes: The connecting app opens Unbound in a browser for sign-in and an Allow consent screen; a sign-in lasts 30 days; apps can\
  \ be revoked under Settings → API Tokens → Connected Apps. Only Admins and Analytics Viewers can connect. Read-only access. No scopes or OAuth endpoint URLs are documented.\n"
source_yaml_url: https://artifacts.apis.io/getunbound-ai/authentication/getunbound-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- AI Governance
- AI Security
- AI Coding Agents
- AI Gateway
- Policy Enforcement
- Observability
- CLI
---
