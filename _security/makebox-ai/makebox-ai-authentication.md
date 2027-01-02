---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: MakeBox for GoHighLevel Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakeBox for GoHighLevel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MakeBox for GoHighLevel
provider_slug: makebox-ai
scheme_count: 1
schemes:
- applies_to: https://mcp.makebox.ai/ghl/mcp
  authorization_server: https://app.makebox.ai
  bearer_methods:
  - header
  evidence: protected-resource metadata (HTTP 200) and authorization-server metadata (HTTP 200) read with GET on 2026-12-24
  grant_types:
  - authorization_code
  metadata: https://app.makebox.ai/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  response_types:
  - code
  scopes:
  - mcp:read
  - mcp:write
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: makebox-ai-authentication
source_filename: makebox-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MakeBox for GoHighLevel authentication\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.makebox.ai/.well-known/oauth-protected-resource\ndocs: https://mcp.makebox.ai/account/support-ghl.html\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://mcp.makebox.ai/ghl/mcp\n  bearer_methods: [header]\n  authorization_server: https://app.makebox.ai\n  metadata: https://app.makebox.ai/.well-known/oauth-authorization-server\n  grant_types: [authorization_code]\n  response_types: [code]\n  pkce: S256\n  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  scopes: ['mcp:read', 'mcp:write']\n  evidence: protected-resource metadata (HTTP 200) and authorization-server metadata (HTTP 200) read with GET on 2026-12-24\nupstream_credentials:\n  description: 'The MakeBox account holds the customer''s HighLevel credentials, not the MCP client: \"Paste the Location ID and token into the MakeBox account.\" The token is a HighLevel Private\
  \ Integration token created under Settings → Private Integrations with the permissions the user selects.'\n  source: https://mcp.makebox.ai/account/support-ghl.html\n  storage: 'Product page: \"Stored encrypted and used only for your location. You can revoke it in HighLevel at any time.\"'\nteam_access: 'Product page: \"Each person signs in on their own and never sees your token. You choose access in 14 areas.\"'\n"
source_yaml_url: https://artifacts.apis.io/makebox-ai/authentication/makebox-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Go High Level
- CRM
- AI Agents
- Marketing Automation
- Appointments
---
