---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Litak Authentication
name_suffix: Authentication
oauth_flows: []
overview: Litak declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Litak
provider_slug: litak-io
scheme_count: 2
schemes:
- authorization_url: https://litak.io/oauth/authorize
  bearer_methods:
  - header
  evidence: https://litak.io/.well-known/oauth-authorization-server
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://litak.io
  name: oauth2
  note: Endpoints are recorded from the published metadata; none of them were called.
  pkce: S256
  registration_url: https://litak.io/oauth/register
  revocation_url: https://litak.io/oauth/revoke
  scopes:
  - goals:read
  - habits:read
  - wheel:read
  - planner:read
  - habits:write
  - planner:write
  - sleep:read
  - sleep:write
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  token_url: https://litak.io/oauth/token
  type: oauth2
- description: Create a key in Settings -> AI connections. Use the same server URL with the Authorization Bearer header. Keep the key out of conversations.
  evidence: https://litak.io/mcp-guide
  name: bearer-key
  scheme: bearer
  type: http
slug: litak-io-authentication
source_filename: litak-io-authentication.yml
source_heading: Authentication Profile
source_url: https://litak.io/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://litak.io/mcp-guide\nsources:\n- https://litak.io/.well-known/oauth-authorization-server\n- https://litak.io/.well-known/oauth-protected-resource/mcp\n- https://github.com/Givi-hub/litak-mcp/blob/codex/mcp-listing/README.md\ndocs: https://litak.io/mcp-guide\nsummary: The Litak MCP server (https://litak.io/mcp) accepts OAuth 2.1 authorization-code tokens with PKCE, or a dedicated Bearer key the user creates in Settings -> AI connections. Both are sent in the Authorization header. An account and explicit user consent are required; access is scoped and revocable in Settings.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://litak.io\n  authorization_url: https://litak.io/oauth/authorize\n  token_url: https://litak.io/oauth/token\n  registration_url: https://litak.io/oauth/register\n  revocation_url: https://litak.io/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n\
  \  token_endpoint_auth_methods: [none, client_secret_post, client_secret_basic]\n  bearer_methods: [header]\n  scopes: [goals:read, habits:read, wheel:read, planner:read, habits:write, planner:write, sleep:read, sleep:write]\n  evidence: https://litak.io/.well-known/oauth-authorization-server\n  note: Endpoints are recorded from the published metadata; none of them were called.\n- name: bearer-key\n  type: http\n  scheme: bearer\n  description: Create a key in Settings -> AI connections. Use the same server URL with the Authorization Bearer header. Keep the key out of conversations.\n  evidence: https://litak.io/mcp-guide\n"
source_yaml_url: https://artifacts.apis.io/litak-io/authentication/litak-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Productivity
- Habit Tracking
- Goal-Setting
- Personal Planning
- Wellness
- AI Coaching
- MCP
---
