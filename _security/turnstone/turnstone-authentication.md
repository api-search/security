---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Turnstone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Turnstone declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Turnstone
provider_slug: turnstone
scheme_count: 1
schemes:
- applies_to: https://api.myturnstone.ai/mcp
  authorization_servers:
  - https://gaombadpcnngjfusdymv.supabase.co/auth/v1
  bearer_methods:
  - header
  evidence: OAuth 2.0 Protected Resource Metadata (RFC 9728) served by the provider; anonymous requests to the resource return 401.
  name: Turnstone MCP OAuth
  scopes:
  - email
  type: oauth2
slug: turnstone-authentication
source_filename: turnstone-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.myturnstone.ai/.well-known/oauth-protected-resource\nname: Turnstone authentication\nschemes:\n- name: Turnstone MCP OAuth\n  type: oauth2\n  applies_to: https://api.myturnstone.ai/mcp\n  authorization_servers:\n  - https://gaombadpcnngjfusdymv.supabase.co/auth/v1\n  scopes: [email]\n  bearer_methods: [header]\n  evidence: OAuth 2.0 Protected Resource Metadata (RFC 9728) served by the provider; anonymous requests to the resource return 401.\nnote: Turnstone publishes no REST API or API-key scheme for developers; the only callable surface found is the OAuth-protected MCP server. The docs MCP at docs.myturnstone.ai/mcp is unauthenticated.\n"
source_yaml_url: https://artifacts.apis.io/turnstone/authentication/turnstone-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Productivity
- MCP
- Automation
- Desktop Applications
---
