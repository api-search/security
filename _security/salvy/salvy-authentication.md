---
anonymous_access: false
api_key_in: []
api_specs:
- filename: salvy-outgoing-webhooks-api-openapi.yml
  format: yaml
  label: Salvy Outgoing Webhooks API
  slug: salvy-outgoing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-outgoing-webhooks-api-openapi.yml
- filename: salvy-public-api-api-openapi.yml
  format: yaml
  label: Salvy Public API
  slug: salvy-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-public-api-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Salvy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Salvy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Salvy
provider_slug: salvy
scheme_count: 2
schemes:
- bearerFormat: key
  description: Every request carries an API key as a Bearer token. Missing or invalid token returns HTTP 401 Unauthorized.
  environment_selection: The key prefix selects sandbox vs production; both share https://api.salvy.com.br.
  header: 'Authorization: Bearer <seu_token>'
  id: bearerAuth
  key_types:
  - created_at: https://app.salvy.com.br/settings/api
    name: Chave de empresa (company key)
    prefixes:
      production: salvy_prod_
      sandbox: salvy_test_
    scope: one company
  - created_at: https://app.salvy.com.br/organization/settings/api
    name: Chave de organização (organization key)
    note: Created by organization administrators, who select the scopes the key may use.
    prefixes:
      production: salvy_org_prod_
    scope: all companies in the organization; read-only; production only; v3 only
  revocation: Keys can be revoked in the dashboard; revoked keys remain listed with status Revogada for audit.
  scheme: bearer
  type: http
- applies_to: Salvy MCP server only
  description: MCP connections made on behalf of a user go through a Salvy authorization page (OAuth); permissions follow the user's existing roles. MCP can alternatively use a company API key whose scopes bound the operations.
  id: mcp-oauth
  source: https://docs.salvy.com.br/mcp-guide/getting-started.md
  type: oauth2
slug: salvy-authentication
source_filename: salvy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.salvy.com.br/api-reference/v3/introduction.md\ndocs: https://docs.salvy.com.br/api-reference/v3/introduction.md\nname: Salvy authentication\nschemes:\n- id: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: key\n  header: 'Authorization: Bearer <seu_token>'\n  description: Every request carries an API key as a Bearer token. Missing or invalid token returns HTTP 401 Unauthorized.\n  key_types:\n  - name: Chave de empresa (company key)\n    scope: one company\n    prefixes:\n      production: salvy_prod_\n      sandbox: salvy_test_\n    created_at: https://app.salvy.com.br/settings/api\n  - name: Chave de organização (organization key)\n    scope: all companies in the organization; read-only; production only; v3 only\n    prefixes:\n      production: salvy_org_prod_\n    created_at: https://app.salvy.com.br/organization/settings/api\n    note: Created by organization administrators, who select the scopes\
  \ the key may use.\n  environment_selection: The key prefix selects sandbox vs production; both share https://api.salvy.com.br.\n  revocation: Keys can be revoked in the dashboard; revoked keys remain listed with status Revogada for audit.\n- id: mcp-oauth\n  type: oauth2\n  applies_to: Salvy MCP server only\n  description: MCP connections made on behalf of a user go through a Salvy authorization page (OAuth); permissions follow the user's existing roles. MCP can alternatively use a company API key whose scopes\n    bound the operations.\n  source: https://docs.salvy.com.br/mcp-guide/getting-started.md\ncredential_acquisition: dashboard (self-serve, no token endpoint documented for the REST API)\ndocs_related:\n- https://docs.salvy.com.br/api-reference/v3/api-keys.md\n- https://docs.salvy.com.br/api-reference/v3/environments.md\n- https://docs.salvy.com.br/mcp-guide/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/salvy/authentication/salvy-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Telecommunications
- Mobile
- eSIM
- Virtual Numbers
- SMS
- Webhooks
- Brazil
---
