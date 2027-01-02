---
anonymous_access: false
api_key_in: []
api_specs:
- filename: echoia-io-openapi-generated.yml
  format: yaml
  label: Echoia Public API
  slug: echoia-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoia-io/openapi/_ae-authored/echoia-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Echoia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Echoia declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Echoia
provider_slug: echoia-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  - CLI
  - agent skill
  format: eko_ followed by 48 hex characters
  header: 'Authorization: Bearer eko_…'
  name: API token
  scheme: bearer
  token_prefix: eko_
  type: http
- access_token_lifetime: one hour
  applies_to:
  - MCP server
  - CLI (loopback PKCE, RFC 8252)
  authorization_endpoint: https://app.echoia.io/oauth/authorize
  dynamic_client_registration: true
  flow: authorizationCode
  pkce: S256
  refresh_tokens: rotate on every use, expire after 90 days without use
  scopes:
  - read
  - write
  - publish
  - engage
  token_endpoint: https://app.echoia.io/api/oauth/token
  type: oauth2
slug: echoia-io-authentication
source_filename: echoia-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Echoia authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.echoia.io/docs/authentication\ndocs: https://www.echoia.io/docs/authentication\nschemes:\n- type: http\n  scheme: bearer\n  name: API token\n  token_prefix: eko_\n  format: eko_ followed by 48 hex characters\n  header: 'Authorization: Bearer eko_…'\n  applies_to:\n  - REST API\n  - MCP server\n  - CLI\n  - agent skill\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to:\n  - MCP server\n  - CLI (loopback PKCE, RFC 8252)\n  authorization_endpoint: https://app.echoia.io/oauth/authorize\n  token_endpoint: https://app.echoia.io/api/oauth/token\n  dynamic_client_registration: true\n  access_token_lifetime: one hour\n  refresh_tokens: rotate on every use, expire after 90 days without use\n  scopes:\n  - read\n  - write\n  - publish\n  - engage\ntoken_management:\n  shown_once: true\n  storage: SHA-256 hash only\n  revocation: Settings → Developers; applies to the very next\
  \ request\n  max_active_tokens_per_workspace: 10\n  who_can_create: Owner and admin only\nworkspace_isolation: A token reaches only the workspaces ticked when it was created; no API parameter names a workspace.\n"
source_yaml_url: https://artifacts.apis.io/echoia-io/authentication/echoia-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- Publishing
- Comments
- Analytics
- MCP
- Agents
---
