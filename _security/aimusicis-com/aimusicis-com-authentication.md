---
anonymous_access: false
api_key_in:
- header
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Aimusicis Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: Aimusicis secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: Aimusicis
provider_slug: aimusicis-com
scheme_count: 3
schemes:
- description: Your `sk-` API key (`sk-[A-Za-z0-9]{38}`, checksummed) presented as a Bearer token. API access is a plan right (see pricing); a plan that does not include it answers 403 `plan_required`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/aimusicis-com-openapi.json
  type: http
- description: Your `sk-` API key in the `x-api-key` header.
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/aimusicis-com-openapi.json
  type: apiKey
- description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code flow with PKCE (S256), or client credentials for a client registered from the dashboard. Send the RFC 8707 `resource` parameter `https://aimusicis.com/v1` on the authorization and token requests: a token minted for another resource, the MCP server included, is refused here. Authorization server metadata: `https://aimusic'
  flows:
  - authorizationUrl: https://aimusicis.com/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://aimusicis.com/api/auth/oauth2/token
  - flow: clientCredentials
    scopes: 2
    tokenUrl: https://aimusicis.com/api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/aimusicis-com-openapi.json
  type: oauth2
slug: aimusicis-com-authentication
source_filename: aimusicis-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/aimusicis-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your `sk-` API key (`sk-[A-Za-z0-9]{38}`, checksummed) presented as a Bearer\n    token. API access is a plan right (see pricing); a plan that does not include it answers\n    403 `plan_required`.\n  sources:\n  - openapi/aimusicis-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your `sk-` API key in the `x-api-key` header.\n  sources:\n  - openapi/aimusicis-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://aimusicis.com/api/auth/oauth2/authorize\n    tokenUrl: https://aimusicis.com/api/auth/oauth2/token\n    scopes: 2\n  - flow: clientCredentials\n\
  \    tokenUrl: https://aimusicis.com/api/auth/oauth2/token\n    scopes: 2\n  description: 'OAuth 2.1 for an agent acting for a signed-in account: the authorization code\n    flow with PKCE (S256), or client credentials for a client registered from the dashboard.\n    Send the RFC 8707 `resource` parameter `https://aimusicis.com/v1` on the authorization and\n    token requests: a token minted for another resource, the MCP server included, is refused\n    here. Authorization server metadata: `https://aimusic'\n  sources:\n  - openapi/aimusicis-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/aimusicis-com/authentication/aimusicis-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- AI Music
- Music Generation
- Lyrics Generator
- Stem Separation
- Audio Mastering
- Music Video
- Creator Tools
---
