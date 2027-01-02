---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: getagentvoice-com-account-api-openapi.yml
  format: yaml
  label: agent-voice Account API
  slug: getagentvoice-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-account-api-openapi.yml
- filename: getagentvoice-com-auth-api-openapi.yml
  format: yaml
  label: agent-voice Auth API
  slug: getagentvoice-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-auth-api-openapi.yml
- filename: getagentvoice-com-billing-api-openapi.yml
  format: yaml
  label: agent-voice Billing API
  slug: getagentvoice-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-billing-api-openapi.yml
- filename: getagentvoice-com-console-api-openapi.yml
  format: yaml
  label: agent-voice Console API
  slug: getagentvoice-com-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-console-api-openapi.yml
- filename: getagentvoice-com-healthz-api-openapi.yml
  format: yaml
  label: agent-voice Healthz API
  slug: getagentvoice-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-healthz-api-openapi.yml
- filename: getagentvoice-com-jobs-api-openapi.yml
  format: yaml
  label: agent-voice Jobs API
  slug: getagentvoice-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-jobs-api-openapi.yml
- filename: getagentvoice-com-public-api-openapi.yml
  format: yaml
  label: agent-voice Public API
  slug: getagentvoice-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-public-api-openapi.yml
- filename: getagentvoice-com-speech-api-openapi.yml
  format: yaml
  label: agent-voice Speech API
  slug: getagentvoice-com-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-speech-api-openapi.yml
- filename: getagentvoice-com-usage-api-openapi.yml
  format: yaml
  label: agent-voice Usage API
  slug: getagentvoice-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-usage-api-openapi.yml
- filename: getagentvoice-com-voices-api-openapi.yml
  format: yaml
  label: agent-voice Voices API
  slug: getagentvoice-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-voices-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: agent-voice Authentication
name_suffix: Authentication
oauth_flows: []
overview: agent-voice secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: agent-voice
provider_slug: getagentvoice-com
scheme_count: 3
schemes:
- description: Your API key, e.g. `av_live_...`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/getagentvoice-com-openapi.yml
  type: http
- description: 'The same API key as Authorization: Bearer, for clients that cannot set that header. Authorization wins when both are sent. A 401 says why in error.code: auth_missing, auth_empty, key_placeholder, key_not_recognised, key_revoked, key_expired.'
  evidence: 'If your client cannot set an Authorization header, send the same key as X-API-Key: <YOUR_API_KEY> instead (on /mcp and on /v1 ; Authorization wins when both are sent).'
  header: X-API-Key
  how_to_obtain: Create an API key in the dashboard and use it as the X-API-Key header.
  in: header
  location: header
  name: apiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/getagentvoice-com-openapi.yml
  - https://getagentvoice.com/docs/quickstart/
  type: apiKey
- applies_to: MCP server (https://api.getagentvoice.com/mcp)
  authorization_url: https://api.getagentvoice.com/oauth/authorize
  description: 'One-click MCP authorization: access tokens last 1 hour, refresh tokens 30 days, a connection 90 days at most (privacy policy).'
  dynamic_client_registration: true
  flow: authorization_code
  name: mcpOAuth
  pkce: S256
  scopes:
  - speech
  - voices
  - jobs
  sources:
  - https://api.getagentvoice.com/.well-known/oauth-authorization-server
  - https://api.getagentvoice.com/.well-known/oauth-protected-resource
  - https://getagentvoice.com/privacy/
  token_url: https://api.getagentvoice.com/oauth/token
  type: oauth2
slug: getagentvoice-com-authentication
source_filename: getagentvoice-com-authentication.yml
source_heading: Authentication Profile
source_url: https://getagentvoice.com/docs/quickstart/
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://getagentvoice.com/docs/quickstart/\nsources:\n- https://getagentvoice.com/docs/quickstart/\n- https://getagentvoice.com/docs/mcp/\n- openapi/getagentvoice-com-openapi.yml\n- https://api.getagentvoice.com/.well-known/oauth-authorization-server\n- https://api.getagentvoice.com/.well-known/oauth-protected-resource\ndocs: https://getagentvoice.com/docs/quickstart/\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nkey_format: 'API keys start with av_live_ (errors docs: key_not_recognised)'\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Your API key, e.g. `av_live_...`.\n  sources:\n  - openapi/getagentvoice-com-openapi.yml\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  header: X-API-Key\n  location: header\n  description: 'The same API key as Authorization: Bearer, for clients that cannot set that header. Authorization wins when\
  \ both are sent. A 401 says why in error.code: auth_missing, auth_empty, key_placeholder, key_not_recognised, key_revoked, key_expired.'\n  evidence: 'If your client cannot set an Authorization header, send the same key as X-API-Key: <YOUR_API_KEY> instead (on /mcp and on /v1 ; Authorization wins when both are sent).'\n  how_to_obtain: Create an API key in the dashboard and use it as the X-API-Key header.\n  sources:\n  - openapi/getagentvoice-com-openapi.yml\n  - https://getagentvoice.com/docs/quickstart/\n- name: mcpOAuth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_url: https://api.getagentvoice.com/oauth/authorize\n  token_url: https://api.getagentvoice.com/oauth/token\n  scopes:\n  - speech\n  - voices\n  - jobs\n  applies_to: MCP server (https://api.getagentvoice.com/mcp)\n  description: 'One-click MCP authorization: access tokens last 1 hour, refresh tokens 30 days, a connection 90 days at most (privacy policy).'\n\
  \  sources:\n  - https://api.getagentvoice.com/.well-known/oauth-authorization-server\n  - https://api.getagentvoice.com/.well-known/oauth-protected-resource\n  - https://getagentvoice.com/privacy/\n"
source_yaml_url: https://artifacts.apis.io/getagentvoice-com/authentication/getagentvoice-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Text-to-Speech
- Voice
- AI Agents
- MCP
- A2A
- Audio
- Vietnamese
---
