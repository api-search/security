---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finwiseapp-io-openapi-generated.yml
  format: yaml
  label: FinWise API
  slug: finwiseapp-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finwiseapp-io/openapi/_ae-authored/finwiseapp-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FinWise Authentication
name_suffix: Authentication
oauth_flows: []
overview: FinWise declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FinWise
provider_slug: finwiseapp-io
scheme_count: 2
schemes:
- header: Authorization
  in: header
  key_prefix: fw_
  name: apiKey (bearer)
  notes:
  - Create, roll, and revoke keys in Settings → API Keys.
  - A new key is read-only unless Full access is chosen at creation; a read-only key gets 403 on writes.
  - 'Prefer Authorization: Bearer fw_…; a raw key with no scheme is also accepted.'
  - HTTPS is required; unauthenticated requests fail with 401.
  scheme: bearer
  surface: REST API https://api.finwiseapp.io
  type: http
- flows:
    authorizationCode:
      authorizationUrl: https://api.finwiseapp.io/oauth/authorize
      registrationUrl: https://api.finwiseapp.io/oauth/register
      revocationUrl: https://api.finwiseapp.io/oauth/revoke
      tokenUrl: https://api.finwiseapp.io/oauth/token
  metadata: https://api.finwiseapp.io/.well-known/oauth-authorization-server
  name: oauth2
  protected_resource: https://api.finwiseapp.io/.well-known/oauth-protected-resource
  scopes: scopes/finwiseapp-io-scopes.yml
  surface: MCP server https://api.finwiseapp.io/mcp
  type: oauth2
slug: finwiseapp-io-authentication
source_filename: finwiseapp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://finwiseapp.io/docs/api/authentication\n- https://api.finwiseapp.io/.well-known/oauth-authorization-server\ndocs: https://finwiseapp.io/docs/api/authentication\nschemes:\n- name: apiKey (bearer)\n  type: http\n  scheme: bearer\n  surface: REST API https://api.finwiseapp.io\n  in: header\n  header: Authorization\n  key_prefix: fw_\n  notes:\n  - Create, roll, and revoke keys in Settings → API Keys.\n  - A new key is read-only unless Full access is chosen at creation; a read-only key gets 403 on writes.\n  - 'Prefer Authorization: Bearer fw_…; a raw key with no scheme is also accepted.'\n  - HTTPS is required; unauthenticated requests fail with 401.\n- name: oauth2\n  type: oauth2\n  surface: MCP server https://api.finwiseapp.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.finwiseapp.io/oauth/authorize\n      tokenUrl: https://api.finwiseapp.io/oauth/token\n      revocationUrl: https://api.finwiseapp.io/oauth/revoke\n\
  \      registrationUrl: https://api.finwiseapp.io/oauth/register\n  metadata: https://api.finwiseapp.io/.well-known/oauth-authorization-server\n  protected_resource: https://api.finwiseapp.io/.well-known/oauth-protected-resource\n  scopes: scopes/finwiseapp-io-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/finwiseapp-io/authentication/finwiseapp-io-authentication.yml
summary_line: 2 schemes
tags:
- Personal Finance
- Budgeting
- Net Worth
- Banking
- Open Banking
- MCP
- South Africa
- Fintech
---
