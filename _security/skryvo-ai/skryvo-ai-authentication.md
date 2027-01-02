---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skryvo-ai-openapi.yml
  format: yaml
  label: Skryvo API
  slug: skryvo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skryvo-ai/openapi/skryvo-ai-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Skryvo Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Skryvo secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Skryvo
provider_slug: skryvo-ai
scheme_count: 2
schemes:
- bearerFormat: sk_skryvo_…
  description: A personal API key from Settings › API & agents, shown once.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/skryvo-ai-openapi.yml
  type: http
- description: 'Sign-in for apps: register at /oauth/register, then authorization code with PKCE (S256). Access tokens (sko_…) last an hour; refresh tokens rotate.'
  flows:
  - authorizationUrl: https://api.skryvo.ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.skryvo.ai/oauth/token
  name: oauth
  sources:
  - openapi/skryvo-ai-openapi.yml
  type: oauth2
slug: skryvo-ai-authentication
source_filename: skryvo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://skryvo.ai/docs/api/overview/\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sk_skryvo_…\n  description: A personal API key from Settings › API & agents, shown once.\n  sources:\n  - openapi/skryvo-ai-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.skryvo.ai/oauth/authorize\n    tokenUrl: https://api.skryvo.ai/oauth/token\n    scopes: 1\n  description: 'Sign-in for apps: register at /oauth/register, then authorization code with PKCE (S256). Access tokens (sko_…) last an hour; refresh\n    tokens rotate.'\n  sources:\n  - openapi/skryvo-ai-openapi.yml\ndocs: https://skryvo.ai/docs/api/overview/\nderived_from: openapi/skryvo-ai-openapi.yml\nheader: 'Authorization: Bearer <key or token>'\nkey_prefixes:\n  api_key: sk_skryvo_\n  oauth_access_token:\
  \ sko_\n  oauth_refresh_token: skr_\n  webhook_secret: whsec_\noauth:\n  version: OAuth 2.1\n  dynamic_client_registration: https://api.skryvo.ai/oauth/register\n  pkce: S256\n  discovery:\n  - https://api.skryvo.ai/.well-known/oauth-protected-resource\n  - https://api.skryvo.ai/.well-known/oauth-authorization-server\n  access_token_lifetime: 1 hour\n  refresh_token_lifetime: 90 days, rotates each time it is used\n  authorization_code_lifetime: ten minutes, single-use\n  scope: skryvo\nnotes:\n- A person can keep up to 10 API keys; a key is shown once and stored only as a hash.\n- A key opens the agent API and nothing else in the account, and acts in the workspace it was made in, with that member's role and brands.\n"
source_yaml_url: https://artifacts.apis.io/skryvo-ai/authentication/skryvo-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Content Creation
- Social Media
- Publishing
- Marketing
- MCP
- AI Agents
---
