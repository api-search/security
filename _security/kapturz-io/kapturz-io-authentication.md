---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: kapturz Authentication
name_suffix: Authentication
oauth_flows: []
overview: kapturz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: kapturz
provider_slug: kapturz-io
scheme_count: 1
schemes:
- applies_to: https://api.kapturz.io/mcp
  authorization_servers:
  - https://api.kapturz.io
  bearer_methods_supported:
  - header
  description: 'Docs: "You approve the connection from your Kapturz account (OAuth 2.1, no key to copy) and can revoke it anytime."'
  evidence: protected-resource metadata fetched 2026-12-25 (HTTP 200, application/json)
  jwks_uri: https://api.kapturz.io/api/auth/mcp/jwks
  name: kapturz-oauth
  protected_resource_metadata: https://api.kapturz.io/.well-known/oauth-protected-resource
  resource_signing_alg_values_supported:
  - RS256
  type: oauth2
slug: kapturz-io-authentication
source_filename: kapturz-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://kapturz.io/en/mcp\ndocs: https://kapturz.io/en/mcp\nsummary: The only published programmatic surface is the remote MCP connector at https://api.kapturz.io/mcp. Access is authorized with OAuth 2.1 from the user's kapturz account (no API key); bearer tokens are sent in the Authorization header per the protected-resource metadata. MCP access requires a paid Starter, Pro or Ultra plan.\nschemes:\n- name: kapturz-oauth\n  type: oauth2\n  description: 'Docs: \"You approve the connection from your Kapturz account (OAuth 2.1, no key to copy) and can revoke it anytime.\"'\n  applies_to: https://api.kapturz.io/mcp\n  authorization_servers:\n  - https://api.kapturz.io\n  protected_resource_metadata: https://api.kapturz.io/.well-known/oauth-protected-resource\n  jwks_uri: https://api.kapturz.io/api/auth/mcp/jwks\n  bearer_methods_supported:\n  - header\n  resource_signing_alg_values_supported:\n  - RS256\n  evidence: protected-resource\
  \ metadata fetched 2026-12-25 (HTTP 200, application/json)\n"
source_yaml_url: https://artifacts.apis.io/kapturz-io/authentication/kapturz-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Instagram
- Social Media
- Content Creation
- Artificial Intelligence
- MCP
- Marketing
- Video
---
