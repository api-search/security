---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gtmworks-ai-change-api-openapi.yml
  format: yaml
  label: GTM Works Change API
  slug: gtmworks-ai-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-change-api-openapi.yml
- filename: gtmworks-ai-check-api-openapi.yml
  format: yaml
  label: GTM Works Check API
  slug: gtmworks-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-check-api-openapi.yml
- filename: gtmworks-ai-read-api-openapi.yml
  format: yaml
  label: GTM Works Read API
  slug: gtmworks-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gtmworks-ai/openapi/gtmworks-ai-read-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GTM Works Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: GTM Works secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: GTM Works
provider_slug: gtmworks-ai
scheme_count: 2
schemes:
- bearerFormat: gtmc_...
  description: An API key from app.gtmworks.ai/gtm-context/connections.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/gtmworks-ai-openapi.yml
  type: http
- description: 'Connect GTM Context: another company''s tool signs in for one workspace. Register with POST /gtm-context/oauth/register (RFC 7591, public client, PKCE S256). Metadata: /.well-known/oauth-authorization-server/api.'
  flows:
  - authorizationUrl: https://app.gtmworks.ai/gtm-context/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://app.gtmworks.ai/oauth/token
  name: connect
  sources:
  - openapi/gtmworks-ai-openapi.yml
  type: oauth2
slug: gtmworks-ai-authentication
source_filename: gtmworks-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.gtmworks.ai/developers\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: gtmc_...\n  description: An API key from app.gtmworks.ai/gtm-context/connections.\n  sources:\n  - openapi/gtmworks-ai-openapi.yml\n- name: connect\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.gtmworks.ai/gtm-context/oauth/authorize\n    tokenUrl: https://app.gtmworks.ai/oauth/token\n    scopes: 3\n  description: 'Connect GTM Context: another company''s tool signs in for one workspace. Register with POST /gtm-context/oauth/register (RFC 7591, public client, PKCE S256). Metadata: /.well-known/oauth-authorization-server/api.'\n  sources:\n  - openapi/gtmworks-ai-openapi.yml\ndocs: https://app.gtmworks.ai/developers\nnotes:\n- 'API keys are made on Connections in the app, shown once, and sent as\
  \ Authorization: Bearer gtmc_... (developers page).'\n- Connect GTM Context is OAuth 2.1 authorization code with PKCE (S256), public client, registered with POST https://app.gtmworks.ai/gtm-context/oauth/register; access tokens last an hour and refresh tokens rotate (developers page).\n- 'Authorization server metadata: https://app.gtmworks.ai/.well-known/oauth-authorization-server/api (HTTP 200).'\n- The MCP servers on app.gtmworks.ai answer 401 with WWW-Authenticate Bearer resource_metadata pointing at /.well-known/oauth-protected-resource/<path>; the audit server metadata advertises dynamic client registration at https://app.gtmworks.ai/oauth/register, PKCE S256, token_endpoint_auth_methods none and scope audit.\n"
source_yaml_url: https://artifacts.apis.io/gtmworks-ai/authentication/gtmworks-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Sales
- Go-To-Market
- Outbound
- Apollo.io
- MCP
- Sales Intelligence
---
