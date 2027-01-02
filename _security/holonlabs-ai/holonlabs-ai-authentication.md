---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Holon Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Holon Labs declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Holon Labs
provider_slug: holonlabs-ai
scheme_count: 4
schemes:
- authorization_server: https://auth.holonlabs.ai/identity/realms/website
  bearer_methods:
  - header
  evidence: https://console.holonlabs.ai/.well-known/oauth-protected-resource
  name: Holon sign-in
  type: oauth2
- evidence: https://holonlabs.ai/docs/create-an-api-token/index.md
  header: 'Authorization: Bearer hpat_...'
  name: API token
  scheme: bearer
  token_prefix: hpat_
  type: http
- evidence: https://holonlabs.ai/docs/create-a-service-account/index.md
  name: Service account token
  note: 'service account tokens never carry system: permissions and do not work in development sessions'
  scheme: bearer
  type: http
- evidence: https://holonlabs.ai/docs/agents/index.md
  name: Public MCP servers
  type: none
slug: holonlabs-ai-authentication
source_filename: holonlabs-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://holonlabs.ai/docs/index.md (Identity and Authorization, API tokens, Service accounts); https://holonlabs.ai/.well-known/oauth-protected-resource; https://console.holonlabs.ai/.well-known/oauth-protected-resource\ndocs: https://holonlabs.ai/docs/identity-and-authorization/index.md\nsummary: Holon installations authenticate people through browser sign-in against an OAuth 2.0 authorization server (Keycloak realm at auth.holonlabs.ai advertised in RFC 9728 protected-resource metadata), and agents or scripts with bearer API tokens (hpat_ prefix) created in the console, either as the user or as a service account (subject prefixed sa:). Public Holon Labs MCP servers on holonlabs.ai need no sign-in.\nschemes:\n- type: oauth2\n  name: Holon sign-in\n  authorization_server: https://auth.holonlabs.ai/identity/realms/website\n  bearer_methods:\n  - header\n  evidence: https://console.holonlabs.ai/.well-known/oauth-protected-resource\n\
  - type: http\n  scheme: bearer\n  name: API token\n  token_prefix: hpat_\n  header: 'Authorization: Bearer hpat_...'\n  evidence: https://holonlabs.ai/docs/create-an-api-token/index.md\n- type: http\n  scheme: bearer\n  name: Service account token\n  note: 'service account tokens never carry system: permissions and do not work in development sessions'\n  evidence: https://holonlabs.ai/docs/create-a-service-account/index.md\n- type: none\n  name: Public MCP servers\n  evidence: https://holonlabs.ai/docs/agents/index.md\n"
source_yaml_url: https://artifacts.apis.io/holonlabs-ai/authentication/holonlabs-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- MCP
- AI Agents
- Agentic Apps
- Developer Tools
- Agent Readiness
- Open Source
- Platform
---
