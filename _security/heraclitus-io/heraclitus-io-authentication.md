---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Heraclitus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Heraclitus declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Heraclitus
provider_slug: heraclitus-io
scheme_count: 2
schemes:
- authorization_url: https://app.heraclitus.io/api/auth/mcp/authorize
  discovery:
  - https://mcp.heraclitus.io/.well-known/oauth-protected-resource
  - https://app.heraclitus.io/.well-known/oauth-authorization-server
  evidence: https://docs.heraclitus.io/setup/other-mcp-clients.md
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  registration_url: https://app.heraclitus.io/api/auth/mcp/register
  scopes:
  - posts:draft
  - posts:publish
  token_url: https://app.heraclitus.io/api/auth/mcp/token
  type: oauth2
- alt_header: X-Api-Key
  evidence: https://docs.heraclitus.io/setup/api-keys.md
  key_prefix: hk_live_
  name: personal-api-key
  note: A key belongs to you and can do everything you can through MCP, including publishing posts. Shown only once; Heraclitus keeps only a fingerprint.
  scheme: bearer
  type: http
slug: heraclitus-io-authentication
source_filename: heraclitus-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.heraclitus.io/setup/other-mcp-clients.md\n- https://docs.heraclitus.io/setup/api-keys.md\n- https://mcp.heraclitus.io/.well-known/oauth-protected-resource\n- https://app.heraclitus.io/.well-known/oauth-authorization-server\ndocs: https://docs.heraclitus.io/setup/api-keys.md\nsummary: The Heraclitus MCP server accepts OAuth 2.0 sign-in (authorization code with dynamic client registration, discovered via RFC 9728 protected-resource metadata) or a personal API key sent as a Bearer token or X-Api-Key header.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.heraclitus.io/api/auth/mcp/authorize\n  token_url: https://app.heraclitus.io/api/auth/mcp/token\n  registration_url: https://app.heraclitus.io/api/auth/mcp/register\n  scopes:\n  - posts:draft\n  - posts:publish\n  discovery:\n  - https://mcp.heraclitus.io/.well-known/oauth-protected-resource\n\
  \  - https://app.heraclitus.io/.well-known/oauth-authorization-server\n  evidence: https://docs.heraclitus.io/setup/other-mcp-clients.md\n- name: personal-api-key\n  type: http\n  scheme: bearer\n  key_prefix: hk_live_\n  alt_header: X-Api-Key\n  note: A key belongs to you and can do everything you can through MCP, including publishing posts. Shown only once; Heraclitus keeps only a fingerprint.\n  evidence: https://docs.heraclitus.io/setup/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/heraclitus-io/authentication/heraclitus-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Developer Tools
- MCP
- Release Announcements
- AI Agents
- Marketing Automation
---
