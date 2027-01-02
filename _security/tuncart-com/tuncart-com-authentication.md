---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tuncart-com-files-api-openapi.yml
  format: yaml
  label: Tunc Art Files API
  slug: tuncart-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-files-api-openapi.yml
- filename: tuncart-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Art Storage API
  slug: tuncart-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-storage-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tunc Art Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- deviceAuthorization
overview: Tunc Art secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and deviceAuthorization flow(s).
provider_name: Tunc Art
provider_slug: tuncart-com
scheme_count: 2
schemes:
- description: A Tunc API key, made by a person at https://tunchub.com/account/keys/new?product=art.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/tuncart-com-openapi.yml
  type: http
- description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).
  flows:
  - authorizationUrl: https://core.tunc.ai/oauth/authorize
    flow: authorizationCode
    scopes: 5
    tokenUrl: https://core.tunc.ai/oauth/token
  - flow: deviceAuthorization
    scopes: 5
    tokenUrl: https://core.tunc.ai/oauth/token
  name: oauth
  sources:
  - openapi/tuncart-com-openapi.yml
  type: oauth2
slug: tuncart-com-authentication
source_filename: tuncart-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tuncart.com/docs\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - deviceAuthorization\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A Tunc API key, made by a person at https://tunchub.com/account/keys/new?product=art.\n  sources:\n  - openapi/tuncart-com-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://core.tunc.ai/oauth/authorize\n    tokenUrl: https://core.tunc.ai/oauth/token\n    scopes: 5\n  - flow: deviceAuthorization\n    tokenUrl: https://core.tunc.ai/oauth/token\n    scopes: 5\n  description: Sign in with Tunc (OAuth 2.1 with PKCE, or the device flow).\n  sources:\n  - openapi/tuncart-com-openapi.yml\ndocs: https://tuncart.com/auth.md\nkey_prefix: tunc_sk_\nnotes:\n- Keys start with `tunc_sk_`; keep them out of prompts. (https://tuncart.com/llms-full.txt)\n- 'One key works on both\
  \ APIs: https://api.tuncorb.com for Tunc Orb and https://api.tuncart.com for Tunc Art. Send it as Authorization: Bearer <key>. (https://tuncart.com/docs)'\n- Agents without a browser use the OAuth device grant (RFC 8628) against https://core.tunc.ai, after dynamic client registration at https://core.tunc.ai/oauth/register. (https://tuncart.com/docs)\n- 'Each refresh returns a new refresh token: keep only the newest one, because sending a used one again disconnects the agent. (https://tuncart.com/docs)'\n- A disconnected key gets 401; a key without the access a tool needs gets a tool error naming it in missing_scope. (https://tuncart.com/docs)\nprotected_resource_metadata:\n  url: https://tuncart.com/.well-known/oauth-protected-resource\n  http_status: 200\n  authorization_servers:\n  - https://core.tunc.ai\n  mcp: https://mcp.tuncart.com/.well-known/oauth-protected-resource/mcp\ndocs_also:\n- https://tuncart.com/docs\n"
source_yaml_url: https://artifacts.apis.io/tuncart-com/authentication/tuncart-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- File Sharing
- File Storage
- AI Agents
- MCP
- A2A
- Artificial Intelligence
---
