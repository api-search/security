---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Trustifi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trustifi declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Trustifi
provider_slug: trustifi
scheme_count: 4
schemes:
- applies_to:
  - https://be.trustifi.com/api/i/v1
  - https://attachments.trustifi.com/api/i/v1
  - https://file-scan.trustifi.com/api/i/v1
  - https://url-scan.trustifi.com/api/i/v1
  description: 'Send both headers with every request: x-trustifi-key: <your API key>, x-trustifi-secret: <your API secret>. Issued on the API tab of Account Settings (app.trustifi.com/accountDetails/myAccount/API).'
  headers:
  - x-trustifi-key
  - x-trustifi-secret
  in: header
  name: trustifiKeySecret
  revocation: Turning off the Active toggle rejects all API requests made with that key and secret until access is enabled again.
  rotation: Regenerate the secret on the API tab. The previous secret stops working and the API key stays the same.
  scope_model: Scope follows the user. The API can do exactly what the user can do in the Trustifi web app.
  type: apiKey
- description: POST /api/i/v1/user/token takes the user's key and secret and returns an authentication token valid for 12 hours. The reference says it is for quick access to the Trustifi web portal. GET /api/i/v1/user/token/{token} validates it.
  name: portalToken
  source: https://docs.trustifi.com/api
  type: apiKey
- applies_to:
  - https://be.trustifi.com/api/i/v1/mcp
  description: The MCP server uses OAuth 2.0 sign-in with the Trustifi account. Clients leave the client ID and secret empty because the assistant registers itself automatically. Scopes are mcp:read and mcp:write.
  name: mcpOAuth
  source: https://docs.trustifi.com/docs/mcp
  type: oauth2
- applies_to:
  - https://be.trustifi.com/api/i/v1/mcp
  description: 'For scripts and headless setups the MCP server accepts the two x-trustifi-key / x-trustifi-secret headers, or one header: Authorization: Bearer <base64 of key:secret>, over HTTPS only.'
  name: mcpHeaderOrBearer
  scheme: bearer
  source: https://docs.trustifi.com/docs/mcp
  type: http
slug: trustifi-authentication
source_filename: trustifi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.trustifi.com/docs/api-key-and-secret\ndocs: https://docs.trustifi.com/docs/api-key-and-secret\nsummary: Every REST request carries a per-user API key and secret in two headers. Credentials carry the same permissions as the user who owns them, and every action is logged in that user's name.\nschemes:\n- name: trustifiKeySecret\n  type: apiKey\n  in: header\n  headers:\n  - x-trustifi-key\n  - x-trustifi-secret\n  description: \"Send both headers with every request: x-trustifi-key: <your API key>, x-trustifi-secret: <your API secret>. Issued on the API tab of Account Settings (app.trustifi.com/accountDetails/myAccount/API).\"\n  applies_to:\n  - https://be.trustifi.com/api/i/v1\n  - https://attachments.trustifi.com/api/i/v1\n  - https://file-scan.trustifi.com/api/i/v1\n  - https://url-scan.trustifi.com/api/i/v1\n  rotation: Regenerate the secret on the API tab. The previous secret stops working and the API key stays\
  \ the same.\n  revocation: Turning off the Active toggle rejects all API requests made with that key and secret until access is enabled again.\n  scope_model: Scope follows the user. The API can do exactly what the user can do in the Trustifi web app.\n- name: portalToken\n  type: apiKey\n  description: POST /api/i/v1/user/token takes the user's key and secret and returns an authentication token valid for 12 hours. The reference says it is for quick access to the Trustifi web portal. GET /api/i/v1/user/token/{token} validates it.\n  source: https://docs.trustifi.com/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to:\n  - https://be.trustifi.com/api/i/v1/mcp\n  description: The MCP server uses OAuth 2.0 sign-in with the Trustifi account. Clients leave the client ID and secret empty because the assistant registers itself automatically. Scopes are mcp:read and mcp:write.\n  source: https://docs.trustifi.com/docs/mcp\n- name: mcpHeaderOrBearer\n  type: http\n  scheme: bearer\n  applies_to:\n\
  \  - https://be.trustifi.com/api/i/v1/mcp\n  description: \"For scripts and headless setups the MCP server accepts the two x-trustifi-key / x-trustifi-secret headers, or one header: Authorization: Bearer <base64 of key:secret>, over HTTPS only.\"\n  source: https://docs.trustifi.com/docs/mcp\nnon_interactive: true\n"
source_yaml_url: https://artifacts.apis.io/trustifi/authentication/trustifi-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Email Security
- Email Encryption
- Phishing Protection
- Data Loss Prevention
- Compliance
- Cybersecurity
---
