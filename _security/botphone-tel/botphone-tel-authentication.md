---
anonymous_access: false
api_key_in: []
api_specs:
- filename: botphone-tel-account-api-openapi.yml
  format: yaml
  label: BotPhone Account API
  slug: botphone-tel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-account-api-openapi.yml
- filename: botphone-tel-admin-api-openapi.yml
  format: yaml
  label: BotPhone Admin API
  slug: botphone-tel-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-admin-api-openapi.yml
- filename: botphone-tel-auth-api-openapi.yml
  format: yaml
  label: BotPhone Auth API
  slug: botphone-tel-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-auth-api-openapi.yml
- filename: botphone-tel-console-api-openapi.yml
  format: yaml
  label: BotPhone Console API
  slug: botphone-tel-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-console-api-openapi.yml
- filename: botphone-tel-discovery-api-openapi.yml
  format: yaml
  label: BotPhone Discovery API
  slug: botphone-tel-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-discovery-api-openapi.yml
- filename: botphone-tel-health-api-openapi.yml
  format: yaml
  label: BotPhone Health API
  slug: botphone-tel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-health-api-openapi.yml
- filename: botphone-tel-metrics-api-openapi.yml
  format: yaml
  label: BotPhone Metrics API
  slug: botphone-tel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-metrics-api-openapi.yml
- filename: botphone-tel-numbers-api-openapi.yml
  format: yaml
  label: BotPhone Numbers API
  slug: botphone-tel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-numbers-api-openapi.yml
- filename: botphone-tel-ready-api-openapi.yml
  format: yaml
  label: BotPhone Ready API
  slug: botphone-tel-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-ready-api-openapi.yml
- filename: botphone-tel-texts-api-openapi.yml
  format: yaml
  label: BotPhone Texts API
  slug: botphone-tel-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-texts-api-openapi.yml
- filename: botphone-tel-webhooks-api-openapi.yml
  format: yaml
  label: BotPhone Webhooks API
  slug: botphone-tel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-webhooks-api-openapi.yml
auth_types:
- oauth2
- apiKey
- http
description: The MCP server takes OAuth 2.0 (authorization code with PKCE) or a dashboard API key. The REST contract declares HTTP bearer.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BotPhone Authentication
name_suffix: Authentication
oauth_flows: []
overview: BotPhone secures its APIs with oauth2, apiKey, and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BotPhone
provider_slug: botphone-tel
scheme_count: 3
schemes:
- applies_to: MCP
  authorization_url: https://auth.botphone.tel/oauth/authorize
  evidence: Sign-in uses the OAuth 2.0 authorization code flow with PKCE (S256).
  flows:
  - authorization_code
  name: BotPhone OAuth
  pkce: S256
  registration: dynamic client registration
  scopes:
  - openid
  - email
  - profile
  - offline_access
  token_url: https://auth.botphone.tel/oauth/token
  type: oauth2
- alternate: 'Authorization: Bearer <key>'
  applies_to: MCP
  evidence: 'Clients that use API keys send a dashboard key as Authorization: Bearer <key> or X-API-Key: <key>.'
  header: X-API-Key
  how_to_obtain: Create a key in the BotPhone dashboard. It is shown once and can be revoked any time.
  location: header
  name: BotPhone API key
  type: apiKey
- applies_to: REST
  name: HTTPBearer
  scheme: bearer
  source: openapi securitySchemes
  type: http
slug: botphone-tel-authentication
source_filename: botphone-tel-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://auth.botphone.tel/docs\n- https://auth.botphone.tel/openapi.json\n- https://auth.botphone.tel/.well-known/oauth-authorization-server\ndocs: https://auth.botphone.tel/docs/security\ndescription: The MCP server takes OAuth 2.0 (authorization code with PKCE) or a dashboard API key. The REST contract declares HTTP bearer.\nschemes:\n- type: oauth2\n  name: BotPhone OAuth\n  applies_to: MCP\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_url: https://auth.botphone.tel/oauth/authorize\n  token_url: https://auth.botphone.tel/oauth/token\n  registration: dynamic client registration\n  scopes:\n  - openid\n  - email\n  - profile\n  - offline_access\n  evidence: Sign-in uses the OAuth 2.0 authorization code flow with PKCE (S256).\n- type: apiKey\n  name: BotPhone API key\n  applies_to: MCP\n  location: header\n  header: X-API-Key\n  alternate: 'Authorization: Bearer <key>'\n  evidence: 'Clients that use API\
  \ keys send a dashboard key as Authorization: Bearer <key> or X-API-Key: <key>.'\n  how_to_obtain: Create a key in the BotPhone dashboard. It is shown once and can be revoked any time.\n- type: http\n  scheme: bearer\n  name: HTTPBearer\n  applies_to: REST\n  source: openapi securitySchemes\n"
source_yaml_url: https://artifacts.apis.io/botphone-tel/authentication/botphone-tel-authentication.yml
summary_line: oauth2/apiKey/http · 3 schemes
tags:
- Artificial Intelligence
- Telephony
- MCP
- Voice Agents
- Phone Calls
---
