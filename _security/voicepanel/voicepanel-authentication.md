---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voicepanel-account-api-openapi.yml
  format: yaml
  label: Voicepanel Account API
  slug: voicepanel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-account-api-openapi.yml
- filename: voicepanel-distributions-api-openapi.yml
  format: yaml
  label: Voicepanel Distributions API
  slug: voicepanel-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-distributions-api-openapi.yml
- filename: voicepanel-responses-api-openapi.yml
  format: yaml
  label: Voicepanel Responses API
  slug: voicepanel-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-responses-api-openapi.yml
- filename: voicepanel-stimuli-api-openapi.yml
  format: yaml
  label: Voicepanel Stimuli API
  slug: voicepanel-stimuli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-stimuli-api-openapi.yml
- filename: voicepanel-studies-api-openapi.yml
  format: yaml
  label: Voicepanel Studies API
  slug: voicepanel-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-studies-api-openapi.yml
- filename: voicepanel-webhooks-api-openapi.yml
  format: yaml
  label: Voicepanel Webhooks API
  slug: voicepanel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voicepanel/openapi/voicepanel-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Voicepanel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voicepanel secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Voicepanel
provider_slug: voicepanel
scheme_count: 2
schemes:
- description: API token from the Voicepanel dashboard (Settings → API Tokens)
  failure: If the token is missing or invalid, the API returns a `401 Unauthorized` response.
  name: bearerAuth
  obtain: Sign in to the Voicepanel dashboard, Settings → API Tokens, create a named token; it is only shown once.
  scheme: bearer
  sources:
  - openapi/voicepanel-openapi.yml
  surface: REST API
  token_scoping: Full access unless limited at creation; `stimuli:check_access` and `stimuli:claim` scopes restrict a token to those endpoints (others return 403). A token belongs to one account.
  type: http
- dynamic_client_registration: https://app.voicepanel.co/api/v1/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://app.voicepanel.co/api/v1/oauth/authorize
      refreshable: true
      tokenUrl: https://app.voicepanel.co/api/v1/oauth/token
  name: mcpOAuth
  pkce: S256
  revocation_endpoint: https://app.voicepanel.co/api/v1/oauth/revoke
  scopes:
  - read:account
  - read:studies
  - write:studies
  - read:responses
  sources:
  - https://app.voicepanel.co/.well-known/oauth-authorization-server
  - https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp
  - https://www.voicepanel.com/docs/mcp
  surface: MCP server https://app.voicepanel.co/api/v1/mcp
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: voicepanel-authentication
source_filename: voicepanel-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.voicepanel.co/openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API token from the Voicepanel dashboard (Settings → API Tokens)\n  sources:\n  - openapi/voicepanel-openapi.yml\n  surface: REST API\n  obtain: Sign in to the Voicepanel dashboard, Settings → API Tokens, create a named token; it is only shown once.\n  failure: If the token is missing or invalid, the API returns a `401 Unauthorized` response.\n  token_scoping: Full access unless limited at creation; `stimuli:check_access` and `stimuli:claim` scopes restrict a token to those endpoints (others return 403). A token belongs to one account.\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://app.voicepanel.co/api/v1/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.voicepanel.co/api/v1/oauth/authorize\n      tokenUrl: https://app.voicepanel.co/api/v1/oauth/token\n\
  \      refreshable: true\n  pkce: S256\n  dynamic_client_registration: https://app.voicepanel.co/api/v1/oauth/register\n  revocation_endpoint: https://app.voicepanel.co/api/v1/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - read:account\n  - read:studies\n  - write:studies\n  - read:responses\n  sources:\n  - https://app.voicepanel.co/.well-known/oauth-authorization-server\n  - https://app.voicepanel.co/.well-known/oauth-protected-resource/api/v1/mcp\n  - https://www.voicepanel.com/docs/mcp\ndocs: https://app.voicepanel.co/api/docs\n"
source_yaml_url: https://artifacts.apis.io/voicepanel/authentication/voicepanel-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- User Research
- Market Research
- Surveys
- Voice
- Artificial Intelligence
- MCP
- Webhook
---
