---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: effectsize Authentication
name_suffix: Authentication
oauth_flows: []
overview: effectsize declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: effectsize
provider_slug: effectsize-io
scheme_count: 2
schemes:
- applies_to:
  - https://mcp.effectsize.io/mcp
  authorization_server: https://firm-compass-71.authkit.app
  bearer_methods:
  - header
  evidence: server card authentication.type oauth2, required true; anonymous tools/list returned 401 invalid_token
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://mcp.effectsize.io/.well-known/oauth-protected-resource/mcp
  type: oauth2
- applies_to:
  - https://mcp.effectsize.io/mcp/public
  - https://mcp.effectsize.io/search
  evidence: server card publicDiscovery.authentication.type none; httpSearch "No sign-in."
  name: none
  type: none
slug: effectsize-io-authentication
source_filename: effectsize-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.effectsize.io/.well-known/mcp/server-card.json\ndocs: https://effectsize.io/mcp/\nsummary: The full MCP endpoint uses OAuth 2.0 (free sign-in with Google or an email code, run by WorkOS AuthKit);\n  the public MCP endpoint and the HTTP search endpoint need no authentication.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - https://mcp.effectsize.io/mcp\n  authorization_server: https://firm-compass-71.authkit.app\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  bearer_methods:\n  - header\n  protected_resource_metadata: https://mcp.effectsize.io/.well-known/oauth-protected-resource/mcp\n  evidence: server card authentication.type oauth2, required true; anonymous tools/list returned 401 invalid_token\n- name: none\n  type: none\n  applies_to:\n  - https://mcp.effectsize.io/mcp/public\n  - https://mcp.effectsize.io/search\n  evidence: server card publicDiscovery.authentication.type\
  \ none; httpSearch \"No sign-in.\"\n"
source_yaml_url: https://artifacts.apis.io/effectsize-io/authentication/effectsize-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Product Analytics
- Machine Learning
- A/B Testing
- Causal Inference
- Case Studies
- MCP
- Data Science
---
