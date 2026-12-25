---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mailrig-io-openapi-generated.yml
  format: yaml
  label: MailRig API
  slug: mailrig-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailrig-io/openapi/_ae-authored/mailrig-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MailRig Authentication
name_suffix: Authentication
oauth_flows: []
overview: MailRig declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MailRig
provider_slug: mailrig-io
scheme_count: 2
schemes:
- description: 'API key sent as a Bearer token. The page''s example is `-H "Authorization: Bearer $MAILRIG_API_KEY"` and states "Bearer authentication Secure API-key based access."'
  evidence: https://mailrig.io/features/api
  name: bearerApiKey
  scheme: bearer
  surface: REST API (https://api.mailrig.io/v1)
  type: http
- authorization_servers:
  - https://api.mailrig.io
  bearer_methods_supported:
  - header
  description: The MCP server is OAuth-protected. Docs say "sign in with your MailRig account and press Allow. No API key to paste." and "You choose Read only or Read and act, and which client brands your agent can see."
  evidence: https://mailrig.io/ai-agents
  name: mcpOAuth
  note: The protected-resource document (probed 2026-12-25, HTTP 200) lists no scopes_supported. The two consent choices (Read only / Read and act) are documented in prose; their scope strings are not published.
  protected_resource_metadata: https://api.mailrig.io/.well-known/oauth-protected-resource
  protected_resource_metadata_status: 200
  scopes_supported: null
  surface: MCP server (https://mcp.mailrig.io/mcp)
  type: oauth2
slug: mailrig-io-authentication
source_filename: mailrig-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mailrig.io/features/api\ndocs: https://mailrig.io/features/api\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  surface: REST API (https://api.mailrig.io/v1)\n  description: 'API key sent as a Bearer token. The page''s example is `-H \"Authorization: Bearer $MAILRIG_API_KEY\"` and states \"Bearer authentication Secure API-key based access.\"'\n  evidence: https://mailrig.io/features/api\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server (https://mcp.mailrig.io/mcp)\n  description: 'The MCP server is OAuth-protected. Docs say \"sign in with your MailRig account and press Allow. No API key to paste.\" and \"You choose Read only or Read and act, and which client brands your agent can see.\"'\n  evidence: https://mailrig.io/ai-agents\n  protected_resource_metadata: https://api.mailrig.io/.well-known/oauth-protected-resource\n  protected_resource_metadata_status: 200\n  authorization_servers:\n  -\
  \ https://api.mailrig.io\n  bearer_methods_supported:\n  - header\n  scopes_supported: null\n  note: The protected-resource document (probed 2026-12-25, HTTP 200) lists no scopes_supported. The two consent choices (Read only / Read and act) are documented in prose; their scope strings are not published.\n"
source_yaml_url: https://artifacts.apis.io/mailrig-io/authentication/mailrig-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Email
- Cold Email
- Email Deliverability
- Email Infrastructure
- Sales Engagement
- Outbound
---
