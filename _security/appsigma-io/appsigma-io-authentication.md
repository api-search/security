---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: appsigma-io-applications-api-openapi.yml
  format: yaml
  label: AppSigma Applications API
  slug: appsigma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-applications-api-openapi.yml
- filename: appsigma-io-charts-api-openapi.yml
  format: yaml
  label: AppSigma Charts API
  slug: appsigma-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-charts-api-openapi.yml
- filename: appsigma-io-developers-api-openapi.yml
  format: yaml
  label: AppSigma Developers API
  slug: appsigma-io-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-developers-api-openapi.yml
- filename: appsigma-io-editorialitems-api-openapi.yml
  format: yaml
  label: AppSigma Editorial Items API
  slug: appsigma-io-editorialitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-editorialitems-api-openapi.yml
- filename: appsigma-io-events-api-openapi.yml
  format: yaml
  label: AppSigma Events API
  slug: appsigma-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-events-api-openapi.yml
- filename: appsigma-io-search-api-openapi.yml
  format: yaml
  label: AppSigma Search API
  slug: appsigma-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-search-api-openapi.yml
- filename: appsigma-io-usage-api-openapi.yml
  format: yaml
  label: AppSigma Usage API
  slug: appsigma-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsigma-io/openapi/appsigma-io-usage-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AppSigma Authentication
name_suffix: Authentication
oauth_flows: []
overview: AppSigma secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AppSigma
provider_slug: appsigma-io
scheme_count: 3
schemes:
- description: 'Your API key, issued from the AppSigma dashboard. Pass it on every

    request in the `X-API-Key` header, and keep it server-side — treat it

    as a secret. No key yet? Use `demo` to make free, unbilled requests

    against a curated slice of live data (see the API description for what

    the demo key can reach).'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/appsigma-io-openapi.yml
  type: apiKey
- description: 'The same API key, sent as `Authorization: Bearer <key>` instead of

    `X-API-Key`. Either header works on every endpoint — this one exists

    because MCP clients that connect through the AppSigma OAuth flow

    (`https://api.appsigma.io/mcp`) receive a key and send it as a bearer

    token. There is no second credential type and no separate balance.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/appsigma-io-openapi.yml
  type: http
- applies_to:
  - https://api.appsigma.io/mcp
  - https://appsigma.io/mcp
  authorization_url: https://appsigma.io/oauth/authorize
  description: 'MCP clients connect through AppSigma OAuth: "Both servers use OAuth: the client opens AppSigma, the user approves it, and the client gets its own key." The key issued is then sent as a bearer token.'
  flow: authorization_code
  name: MCP OAuth (authorization code + PKCE)
  pkce: S256
  registration_url: https://appsigma.io/oauth/register
  scopes:
  - mcp:use
  - mcp:account
  - openid
  - email
  sources:
  - https://appsigma.io/.well-known/oauth-authorization-server
  - https://docs.appsigma.io/llms.txt
  token_url: https://appsigma.io/oauth/token
  type: oauth2
slug: appsigma-io-authentication
source_filename: appsigma-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.appsigma.io/openapi.yaml (info.description Authentication section); https://appsigma.io/.well-known/oauth-authorization-server;\n  https://api.appsigma.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Your API key, issued from the AppSigma dashboard. Pass it on every\n\n    request in the `X-API-Key` header, and keep it server-side — treat it\n\n    as a secret. No key yet? Use `demo` to make free, unbilled requests\n\n    against a curated slice of live data (see the API description for what\n\n    the demo key can reach).'\n  sources:\n  - openapi/appsigma-io-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same API key, sent as `Authorization: Bearer <key>` instead of\n\n    `X-API-Key`. Either header works\
  \ on every endpoint — this one exists\n\n    because MCP clients that connect through the AppSigma OAuth flow\n\n    (`https://api.appsigma.io/mcp`) receive a key and send it as a bearer\n\n    token. There is no second credential type and no separate balance.'\n  sources:\n  - openapi/appsigma-io-openapi.yml\n- name: MCP OAuth (authorization code + PKCE)\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  authorization_url: https://appsigma.io/oauth/authorize\n  token_url: https://appsigma.io/oauth/token\n  registration_url: https://appsigma.io/oauth/register\n  scopes:\n  - mcp:use\n  - mcp:account\n  - openid\n  - email\n  applies_to:\n  - https://api.appsigma.io/mcp\n  - https://appsigma.io/mcp\n  description: 'MCP clients connect through AppSigma OAuth: \"Both servers use OAuth: the client opens AppSigma,\n    the user approves it, and the client gets its own key.\" The key issued is then sent as a bearer token.'\n  sources:\n  - https://appsigma.io/.well-known/oauth-authorization-server\n\
  \  - https://docs.appsigma.io/llms.txt\ndocs: https://docs.appsigma.io/\ndemo_key:\n  value: demo\n  note: Public demo key published in the docs; scoped to YouTube/Facebook apps, a few search terms, Google/Meta\n    developers and charts; unbilled and rate-limited.\n"
source_yaml_url: https://artifacts.apis.io/appsigma-io/authentication/appsigma-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- ASO
- App Store Analytics
- Keyword Tracking
- Review Insights
- Chart Tracking
- AI Agents
---
