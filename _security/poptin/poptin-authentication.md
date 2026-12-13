---
anonymous_access: false
api_key_in: []
api_specs:
- filename: poptin-api-openapi.yml
  format: yaml
  label: Poptin REST API v1
  slug: poptin-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poptin/openapi/poptin-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Poptin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Poptin declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Poptin
provider_slug: poptin
scheme_count: 4
schemes:
- api: poptin:poptin-rest-api
  format: Bearer pk_live_…
  header: Authorization
  id: rest-bearer
  name: Poptin REST API key
  note: Each key is scoped to the account or subaccount it was created in. Generated in the Poptin app (Settings / API keys), shown once, starts with pk_live_.
  scheme: bearer
  source: https://developers.poptin.com/docs/authentication
  type: http
- api: poptin:poptin-mcp
  authorization_server: https://app.popt.in/mcp-oauth
  id: mcp-oauth
  name: Poptin MCP OAuth
  protected_resource: https://mcp.popt.in/.well-known/oauth-protected-resource/mcp
  scopes:
  - mcp:use
  source: https://developers.poptin.com/docs/mcp
  type: oauth2
- documented_reference: false
  expiry: not documented
  header_name: not documented
  id: make-zapier-api-key
  issued_from: Poptin dashboard > Settings > Profile
  name: Make/Zapier API key
  note: 'Poptin''s help center tells a user where to COPY this key, and nothing else. No base URL, no endpoint, no header name, no example request is published alongside it. (2026-12-03: superseded for REST use by the documented pk_live_ bearer key at developers.poptin.com.)'
  rotation: not documented
  scopes: none published
  transport: not documented
  type: apiKey
  used_by:
  - Make (make.com) connector
  - Zapier connector
- id: session-login
  name: Application session login
  note: Human sign-in to the Poptin application. Registration at https://app.popt.in/register. Not an API credential.
  type: http
  url: https://app.popt.in/login
slug: poptin-authentication
source_filename: poptin-authentication.yml
source_heading: Authentication Profile
source_url: https://help.poptin.com/en/article/how-to-integrate-your-poptin-to-make-etfiwq/
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://developers.poptin.com/docs/authentication\nsources:\n- https://help.poptin.com/en/article/how-to-integrate-your-poptin-to-make-etfiwq/\n- https://help.poptin.com/en/article/how-to-integrate-your-poptin-to-zapier-9exnpm/\n- https://app.popt.in/login\nnote: 'Derived-from-OpenAPI was not possible: Poptin publishes no OpenAPI, no Swagger, no GraphQL SDL\n  and no API reference of any kind (see well-known/poptin-well-known.yml and the x-coverage block in apis.yml).\n  This profile is what the provider actually documents plus one anonymous live probe. Nothing about token\n  format, header name, expiry, scopes or refresh is published by Poptin, so nothing about them is asserted\n  here.'\nopenapi_security_schemes: []\nschemes:\n- id: rest-bearer\n  type: http\n  scheme: bearer\n  name: Poptin REST API key\n  header: Authorization\n  format: Bearer pk_live_…\n  api: poptin:poptin-rest-api\n  note: Each key is scoped to the\
  \ account or subaccount it was created in. Generated in the Poptin app\n    (Settings / API keys), shown once, starts with pk_live_.\n  source: https://developers.poptin.com/docs/authentication\n- id: mcp-oauth\n  type: oauth2\n  name: Poptin MCP OAuth\n  api: poptin:poptin-mcp\n  authorization_server: https://app.popt.in/mcp-oauth\n  protected_resource: https://mcp.popt.in/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - mcp:use\n  source: https://developers.poptin.com/docs/mcp\n- id: make-zapier-api-key\n  type: apiKey\n  name: Make/Zapier API key\n  issued_from: Poptin dashboard > Settings > Profile\n  used_by:\n  - Make (make.com) connector\n  - Zapier connector\n  transport: not documented\n  header_name: not documented\n  rotation: not documented\n  expiry: not documented\n  scopes: none published\n  documented_reference: false\n  note: 'Poptin''s help center tells a user where to COPY this key, and nothing else. No base URL, no\n    endpoint, no header name, no example request\
  \ is published alongside it. (2026-12-03: superseded for\n    REST use by the documented pk_live_ bearer key at developers.poptin.com.)'\n- id: session-login\n  type: http\n  name: Application session login\n  url: https://app.popt.in/login\n  note: Human sign-in to the Poptin application. Registration at https://app.popt.in/register. Not an\n    API credential.\noauth2:\n  supported: true\n  scope: MCP server only\n  note: The hosted MCP server at https://mcp.popt.in/mcp uses OAuth; its protected-resource metadata names\n    authorization server https://app.popt.in/mcp-oauth and scope mcp:use. The REST API uses bearer API\n    keys, not OAuth.\nscopes_artifact: not applicable — no OAuth surface\nlive_probe:\n  url: https://app.popt.in/api/display/limitLogs/\n  method: GET\n  status: 401\n  content_type: application/json\n  fetched: '2026-08-12'\n  interpretation: The application host does enforce authentication on its internal /api/ surface and answers\n    with JSON, which confirms a\
  \ real authenticated API exists. What it does not do is document it.\ndocs: https://developers.poptin.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/poptin/authentication/poptin-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Marketing
- Email Marketing
- Marketing Automation
- Lead Generation
- Conversion Optimization
- Forms
- Popups
- Contact Management
- Webhook
- E-Commerce
- Software-as-a-Service
---
