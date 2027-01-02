---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: otobiz-ai-openapi-generated.yml
  format: yaml
  label: Otobiz API
  slug: otobiz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/otobiz-ai/openapi/_ae-authored/otobiz-ai-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Otobiz Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- deviceCode
overview: Otobiz secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and deviceCode flow(s).
provider_name: Otobiz
provider_slug: otobiz-ai
scheme_count: 2
schemes:
- access_token_lifetime: 1 hour
  client_registration:
  - client id metadata document
  - dynamic registration
  flows:
    authorizationCode:
      authorizationUrl: https://app.otobiz.ai/oauth/authorize
      refresh: true
      tokenUrl: https://app.otobiz.ai/api/v1/oauth/token
    deviceCode:
      deviceAuthorizationUrl: https://app.otobiz.ai/api/v1/oauth/device_authorization
      tokenUrl: https://app.otobiz.ai/api/v1/oauth/token
  issuer: https://app.otobiz.ai
  name: OAuth 2.1
  pkce: S256
  registration_endpoint: https://app.otobiz.ai/api/v1/oauth/register
  revocation_endpoint: https://app.otobiz.ai/api/v1/oauth/revoke
  scopes: scopes/otobiz-ai-scopes.yml
  type: oauth2
  used_by: AI apps over MCP
- header: Authorization
  key_prefix: otbz_
  location: header
  name: API key
  permissions: An API key has the permissions of its assigned role.
  scheme: bearer
  type: http
  used_by: an agent with no browser, or your own code
slug: otobiz-ai-authentication
source_filename: otobiz-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://otobiz.ai/docs/developers/sign-in\n- https://otobiz.ai/auth.md\n- https://otobiz.ai/docs/mcp/permissions\ndocs: https://otobiz.ai/docs/developers/sign-in\nsummary:\n  types:\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - deviceCode\nschemes:\n- name: OAuth 2.1\n  type: oauth2\n  used_by: AI apps over MCP\n  issuer: https://app.otobiz.ai\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.otobiz.ai/oauth/authorize\n      tokenUrl: https://app.otobiz.ai/api/v1/oauth/token\n      refresh: true\n    deviceCode:\n      deviceAuthorizationUrl: https://app.otobiz.ai/api/v1/oauth/device_authorization\n      tokenUrl: https://app.otobiz.ai/api/v1/oauth/token\n  pkce: S256\n  client_registration:\n  - client id metadata document\n  - dynamic registration\n  registration_endpoint: https://app.otobiz.ai/api/v1/oauth/register\n  revocation_endpoint: https://app.otobiz.ai/api/v1/oauth/revoke\n\
  \  access_token_lifetime: 1 hour\n  scopes: scopes/otobiz-ai-scopes.yml\n- name: API key\n  type: http\n  scheme: bearer\n  location: header\n  header: Authorization\n  key_prefix: otbz_\n  used_by: an agent with no browser, or your own code\n  permissions: An API key has the permissions of its assigned role.\nagentic_registration: false\nnote: 'The docs disagree on new API keys: the sign-in page says \"You cannot create a new API key in Otobiz\", while the Zapier and Make page says\n  to make one. Sign-in needs no key.'\n"
source_yaml_url: https://artifacts.apis.io/otobiz-ai/authentication/otobiz-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Social Media Automation
- Unified Inbox
- Creator Tools
- Business Messaging
- AI Agents
- Scheduler
- MCP
- Instagram
- Automation
- Webhook
---
