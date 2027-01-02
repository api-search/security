---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fincatch-io-account-api-openapi.yml
  format: yaml
  label: FinCatch Account API
  slug: fincatch-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-account-api-openapi.yml
- filename: fincatch-io-companies-api-openapi.yml
  format: yaml
  label: FinCatch Companies API
  slug: fincatch-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-companies-api-openapi.yml
- filename: fincatch-io-corpus-api-openapi.yml
  format: yaml
  label: FinCatch Corpus API
  slug: fincatch-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-corpus-api-openapi.yml
- filename: fincatch-io-events-api-openapi.yml
  format: yaml
  label: FinCatch Events API
  slug: fincatch-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-events-api-openapi.yml
- filename: fincatch-io-graph-api-openapi.yml
  format: yaml
  label: FinCatch Graph API
  slug: fincatch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-graph-api-openapi.yml
- filename: fincatch-io-meta-api-openapi.yml
  format: yaml
  label: FinCatch Meta API
  slug: fincatch-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-meta-api-openapi.yml
- filename: fincatch-io-resolve-api-openapi.yml
  format: yaml
  label: FinCatch Resolve API
  slug: fincatch-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-resolve-api-openapi.yml
- filename: fincatch-io-scenarios-api-openapi.yml
  format: yaml
  label: FinCatch Scenarios API
  slug: fincatch-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-scenarios-api-openapi.yml
- filename: fincatch-io-search-api-openapi.yml
  format: yaml
  label: FinCatch Search API
  slug: fincatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-search-api-openapi.yml
- filename: fincatch-io-signals-api-openapi.yml
  format: yaml
  label: FinCatch Signals API
  slug: fincatch-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-signals-api-openapi.yml
- filename: fincatch-io-themes-api-openapi.yml
  format: yaml
  label: FinCatch Themes API
  slug: fincatch-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-themes-api-openapi.yml
- filename: fincatch-io-validation-api-openapi.yml
  format: yaml
  label: FinCatch Validation API
  slug: fincatch-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-validation-api-openapi.yml
- filename: fincatch-io-watchlist-api-openapi.yml
  format: yaml
  label: FinCatch Watchlist API
  slug: fincatch-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-watchlist-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: FinCatch Authentication
name_suffix: Authentication
oauth_flows: []
overview: FinCatch secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FinCatch
provider_slug: fincatch-io
scheme_count: 3
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/fincatch-io-openapi.yml
  type: apiKey
- description: OAuth bearer token or FinCatch API key.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/fincatch-io-openapi.yml
  type: http
- authorizationUrl: https://api.fincatch.io/oauth/authorize
  flows:
  - authorization_code
  name: OAuth2 (MCP)
  pkce: S256
  registrationUrl: https://api.fincatch.io/oauth/register
  revocationUrl: https://api.fincatch.io/oauth/revoke
  scopes:
  - research:read
  - usage:read
  sources:
  - https://api.fincatch.io/.well-known/oauth-authorization-server
  - https://api.fincatch.io/.well-known/oauth-protected-resource
  tokenUrl: https://api.fincatch.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: fincatch-io-authentication
source_filename: fincatch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/fincatch-io-openapi.yml; https://console.fincatch.io/docs; https://api.fincatch.io/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/fincatch-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: OAuth bearer token or FinCatch API key.\n  sources:\n  - openapi/fincatch-io-openapi.yml\n- name: OAuth2 (MCP)\n  type: oauth2\n  flows:\n  - authorization_code\n  authorizationUrl: https://api.fincatch.io/oauth/authorize\n  tokenUrl: https://api.fincatch.io/oauth/token\n  revocationUrl: https://api.fincatch.io/oauth/revoke\n  registrationUrl: https://api.fincatch.io/oauth/register\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - research:read\n  - usage:read\n  sources:\n  - https://api.fincatch.io/.well-known/oauth-authorization-server\n\
  \  - https://api.fincatch.io/.well-known/oauth-protected-resource\ndocs: https://console.fincatch.io/docs#authentication\nnotes:\n- 'Docs: create a key in the console, set it as FINCATCH_API_KEY server-side, send it as the X-API-Key header; keep the key in your application\n  backend.'\n- 'Docs: 401 means supply an active API key and check that its live/test mode matches the API environment.'\n"
source_yaml_url: https://artifacts.apis.io/fincatch-io/authentication/fincatch-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Financial Data
- Investment Research
- Knowledge Graph
- Market Intelligence
- MCP
- SEC Filings
- AI Agents
---
