---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swifai-openapi-generated.yml
  format: yaml
  label: Swif.ai Public API
  slug: swif-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swifai/openapi/_ae-authored/swifai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Swif.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swif.ai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Swif.ai
provider_slug: swifai
scheme_count: 3
schemes:
- applies_to: Public REST API
  description: One writable organization API key with full access; generated in Settings > API Keys, shown only once, with expiration (7/30/90 days, 1 year, Never, Custom) and optional IP allowlist.
  format: Bearer <API_KEY>
  header: Authorization
  in: header
  name: writable-api-key
  scheme: bearer
  type: http
- applies_to: Public REST API (read endpoints)
  description: Up to 20 active read-only keys; any write or unlisted GET returns 403 READ_ONLY_TOKEN.
  docs: https://help.swif.ai/en/articles/18991453-public-apis-read-only-api-key-expiration-and-ip-allowlist
  header: Authorization
  in: header
  key_prefix: swif_ro_
  name: read-only-api-key
  scheme: bearer
  type: http
- applies_to: Swif MCP server
  authorization_url: https://mcp.swifteam.com/api/auth/oauth2/authorize
  docs: https://help.swif.ai/en/articles/17683909-swif-mcp-server
  evidence: https://mcp.swifteam.com/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: mcp-oauth
  pkce: S256
  registration_url: https://mcp.swifteam.com/api/auth/oauth2/register
  scopes:
  - swif:read
  - offline_access
  token_url: https://mcp.swifteam.com/api/auth/oauth2/token
  type: oauth2
slug: swifai-authentication
source_filename: swifai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.swif.ai/en/articles/9222136-public-apis-your-api-key-token-for-swif-ai\nname: Swif.ai authentication\ndocs: https://help.swif.ai/en/articles/9222136-public-apis-your-api-key-token-for-swif-ai\nschemes:\n- name: writable-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer <API_KEY>\n  applies_to: Public REST API\n  description: One writable organization API key with full access; generated in Settings > API Keys, shown only once, with expiration (7/30/90 days, 1 year, Never, Custom) and optional\n    IP allowlist.\n- name: read-only-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: swif_ro_\n  applies_to: Public REST API (read endpoints)\n  description: Up to 20 active read-only keys; any write or unlisted GET returns 403 READ_ONLY_TOKEN.\n  docs: https://help.swif.ai/en/articles/18991453-public-apis-read-only-api-key-expiration-and-ip-allowlist\n\
  - name: mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to: Swif MCP server\n  authorization_url: https://mcp.swifteam.com/api/auth/oauth2/authorize\n  token_url: https://mcp.swifteam.com/api/auth/oauth2/token\n  registration_url: https://mcp.swifteam.com/api/auth/oauth2/register\n  scopes:\n  - swif:read\n  - offline_access\n  evidence: https://mcp.swifteam.com/.well-known/oauth-authorization-server\n  docs: https://help.swif.ai/en/articles/17683909-swif-mcp-server\nkey_lifecycle:\n  expired: 401 API_KEY_EXPIRED\n  ip_blocked: 403 API_KEY_IP_NOT_ALLOWED\n  invalid: 401 INVALID_TOKEN\n"
source_yaml_url: https://artifacts.apis.io/swifai/authentication/swifai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Device Management
- Mobile Device Management
- Unified Endpoint Management
- Compliance
- Security
- MCP
- Identity and Access Management
---
