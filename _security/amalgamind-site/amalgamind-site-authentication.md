---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Amalgamind Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amalgamind declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Amalgamind
provider_slug: amalgamind-site
scheme_count: 2
schemes:
- applies_to: https://app.amalgamind.site/mcp
  authorization_servers:
  - https://mljglmvyetilodgcbtng.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  evidence: https://app.amalgamind.site/.well-known/oauth-protected-resource
  http_status: 200
  name: oauth2
  type: oauth2
- applies_to: https://app.amalgamind.site/library/mcp
  evidence: https://app.amalgamind.site/library/mcp
  name: none
  note: initialize and tools/list answered 200 with no credentials; the provider documents it as "no sign-in".
  type: none
slug: amalgamind-site-authentication
source_filename: amalgamind-site-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.amalgamind.site/.well-known/oauth-protected-resource\nsummary: 'The Amalgamind portal MCP endpoint is an OAuth-protected resource: it publishes RFC 9728 protected-resource metadata naming a Supabase Auth authorization server and accepts bearer tokens in the\n  Authorization header. The connector acts as the signed-in user (\"it sees only what your seat sees\"). The open library MCP endpoint requires no authentication.'\ndocs: https://amalgamind.site/connector\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.amalgamind.site/mcp\n  authorization_servers:\n  - https://mljglmvyetilodgcbtng.supabase.co/auth/v1\n  bearer_methods_supported:\n  - header\n  evidence: https://app.amalgamind.site/.well-known/oauth-protected-resource\n  http_status: 200\n- name: none\n  type: none\n  applies_to: https://app.amalgamind.site/library/mcp\n  evidence: https://app.amalgamind.site/library/mcp\n  note: initialize\
  \ and tools/list answered 200 with no credentials; the provider documents it as \"no sign-in\".\n"
source_yaml_url: https://artifacts.apis.io/amalgamind-site/authentication/amalgamind-site-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Agents
- Construction
- Documents
- MCP
- Safety
- Subscription Service
- Voice AI
- Workflows
---
