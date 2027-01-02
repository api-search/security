---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Jober (자버) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jober (자버) declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Jober (자버)
provider_slug: jober-io
scheme_count: 3
schemes:
- applies_to:
  - jober-io:send-api
  description: The Send API (OpenAPI v1) takes a company API key in the x-jober-openapi header. The key also selects the space, so no space-ID header is needed. Keys need the openapi:document scope.
  header: x-jober-openapi
  in: header
  key_prefix: jbr_co_
  name: company-api-key-header
  type: apiKey
- applies_to:
  - jober-io:agent-api
  - jober-io:contacts-api
  - jober-io:kakaotalk-alimtalk-mcp
  description: 'Send `Authorization: Bearer <key>`. Company keys (jbr_co_, up to 5 active per space) work on the Free-form Send API only when issued with AI-agent scopes, and on the Contacts API only with contacts:read. Company keys cannot be used for MCP. Personal keys (jbr_live_, 20 per person per space) work on the local and remote MCP and on the Free-form Send API, but not on the Send API.'
  key_prefixes:
    company: jbr_co_
    personal: jbr_live_
  name: bearer-api-key
  scheme: bearer
  type: http
- applies_to:
  - jober-io:kakaotalk-alimtalk-mcp
  - jober-io:agent-api
  description: The same authorization server serves the remote MCP and the Free-form Send API. Each token is bound to one resource. If `resource` is left out, the token is for MCP (https://api.jober.io/mcp), and sending it to the agent API returns 401 J_41_25_3_6 with reason RESOURCE_MISMATCH. The other direction also returns 401.
  endpoints:
    authorize: /oauth/authorize
    token: /oauth/token
  name: oauth2
  protected_resource_metadata: https://api.jober.io/.well-known/oauth-protected-resource/openApi/v2/agent
  resource_indicator: https://api.jober.io/openApi/v2/agent
  token_prefix: jbr_at_
  type: oauth2
  version: OAuth 2.1
slug: jober-io-authentication
source_filename: jober-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://jober.io/developers\n- https://jober.io/developers/send-api\n- https://jober.io/developers/agent-api\n- https://jober.io/developers/contacts-api\n- https://jober.io/llms-full.txt\ndocs: https://jober.io/developers\nschemes:\n- name: company-api-key-header\n  type: apiKey\n  in: header\n  header: x-jober-openapi\n  key_prefix: jbr_co_\n  applies_to: [jober-io:send-api]\n  description: The Send API (OpenAPI v1) takes a company API key in the x-jober-openapi header. The key also selects the space, so no space-ID header is needed. Keys need the openapi:document scope.\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  key_prefixes: {company: jbr_co_, personal: jbr_live_}\n  applies_to: [jober-io:agent-api, jober-io:contacts-api, jober-io:kakaotalk-alimtalk-mcp]\n  description: 'Send `Authorization: Bearer <key>`. Company keys (jbr_co_, up to 5 active per space) work on the Free-form Send API only when issued\
  \ with AI-agent scopes, and on the Contacts API only with contacts:read. Company keys cannot be used for MCP. Personal keys (jbr_live_, 20 per person per space) work on the local and remote MCP and on the Free-form Send API, but not on the Send API.'\n- name: oauth2\n  type: oauth2\n  version: OAuth 2.1\n  token_prefix: jbr_at_\n  endpoints: {authorize: /oauth/authorize, token: /oauth/token}\n  resource_indicator: https://api.jober.io/openApi/v2/agent\n  protected_resource_metadata: https://api.jober.io/.well-known/oauth-protected-resource/openApi/v2/agent\n  applies_to: [jober-io:kakaotalk-alimtalk-mcp, jober-io:agent-api]\n  description: The same authorization server serves the remote MCP and the Free-form Send API. Each token is bound to one resource. If `resource` is left out, the token is for MCP (https://api.jober.io/mcp), and sending it to the agent API returns 401 J_41_25_3_6 with reason RESOURCE_MISMATCH. The other direction also returns 401.\nkey_management: Keys are issued,\
  \ reissued and revoked only in the web app (Settings > AI tool integrations) by a space manager, and are shown once. Keys cannot be managed with an API key or an OAuth token. Every request rechecks that the key owner is still a manager of the space.\n"
source_yaml_url: https://artifacts.apis.io/jober-io/authentication/jober-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Kakao Talk
- Alim Talk
- Messaging
- Email
- Electronic Contracts
- HR Management
- CRM
- MCP
- South Korea
---
