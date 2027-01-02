---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gisdb-io-gisdb-api-openapi.yml
  format: yaml
  label: GISDB Gisdb API
  slug: gisdb-io-gisdb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-gisdb-api-openapi.yml
- filename: gisdb-io-mcp-api-openapi.yml
  format: yaml
  label: GISDB MCP API
  slug: gisdb-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-mcp-api-openapi.yml
- filename: gisdb-io-oauth-api-openapi.yml
  format: yaml
  label: GISDB OAuth API
  slug: gisdb-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-oauth-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GISDB Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: GISDB secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: GISDB
provider_slug: gisdb-io
scheme_count: 2
schemes:
- description: A product-specific signed access token bound to a live account grant, audience and permissions.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/gisdb-io-openapi.yml
  type: http
- description: Explicit account consent with an exact product audience and supported permissions.
  flows:
  - authorizationUrl: https://gisdb.io/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://gisdb.io/oauth/token
  name: oauth2
  sources:
  - openapi/gisdb-io-openapi.yml
  type: oauth2
slug: gisdb-io-authentication
source_filename: gisdb-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/gisdb-io-openapi.yml; https://gisdb.io/llms.txt; https://gisdb.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A product-specific signed access token bound to a live account grant, audience and permissions.\n  sources:\n  - openapi/gisdb-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gisdb.io/oauth/authorize\n    tokenUrl: https://gisdb.io/oauth/token\n    scopes: 4\n  description: Explicit account consent with an exact product audience and supported permissions.\n  sources:\n  - openapi/gisdb-io-openapi.yml\ndocs: https://gisdb.io/llms.txt\nnotes:\n- 'Public MCP tools and public previews need no sign-in (llms.txt: \"Public previews do not require sign-in\").'\n- Private MCP tools require GISDB account\
  \ consent via OAuth 2.0 authorization code with PKCE S256 (code_challenge_methods_supported [S256] in the authorization-server metadata); bearer token in the Authorization header (bearer_methods_supported [header]).\n- Untax account and VA permissions do not grant GISDB access (llms.txt).\ndocs_related:\n- https://gisdb.io/.well-known/oauth-authorization-server\n- https://gisdb.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/gisdb-io/authentication/gisdb-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Property Records
- Real Estate
- GIS
- Leads
- County Data
- MCP
---
