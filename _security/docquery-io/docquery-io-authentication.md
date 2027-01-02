---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: docquery-io-example-customers-api-openapi.yml
  format: yaml
  label: DocQuery Example Customers API
  slug: docquery-io-example-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-customers-api-openapi.yml
- filename: docquery-io-example-invoices-api-openapi.yml
  format: yaml
  label: DocQuery Example Invoices API
  slug: docquery-io-example-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-example-invoices-api-openapi.yml
- filename: docquery-io-schema-api-openapi.yml
  format: yaml
  label: DocQuery Schema API
  slug: docquery-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docquery-io/openapi/docquery-io-schema-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DocQuery Authentication
name_suffix: Authentication
oauth_flows: []
overview: DocQuery secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DocQuery
provider_slug: docquery-io
scheme_count: 3
schemes:
- bearerFormat: Token
  description: 'Workspace API key sent as "Authorization: Bearer YOUR_API_KEY". One key covers REST, GraphQL and MCP. The key is shown at the top of the signed-in API docs page.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/docquery-io-openapi.yml
  - https://docquery.io/docs
  type: http
- description: The same key is accepted as ?api_key=.
  in: query
  name: apiKeyQuery
  parameter: api_key
  sources:
  - openapi/docquery-io-openapi.yml
  - https://docquery.io/docs
  type: apiKey
- applies_to: https://docquery.io/api/v1/mcp
  description: Hosted MCP clients (Claude.ai, ChatGPT) sign in, pick a workspace and approve read-only access; revocable under Account -> Connected apps.
  dynamic_client_registration: https://docquery.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://docquery.io/oauth/authorize
      scopes:
        mcp:read: Read-only access to one approved workspace via MCP
      tokenUrl: https://docquery.io/oauth/token
  name: mcpOAuth
  pkce: S256
  sources:
  - https://docquery.io/.well-known/oauth-authorization-server
  - https://docquery.io/.well-known/oauth-protected-resource
  - https://docquery.io/mcp-server
  type: oauth2
slug: docquery-io-authentication
source_filename: docquery-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docquery.io/docs\ndocs: https://docquery.io/docs\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: Token\n  description: 'Workspace API key sent as \"Authorization: Bearer YOUR_API_KEY\". One key covers REST, GraphQL and MCP. The key is shown at the top of the signed-in API docs page.'\n  sources:\n  - openapi/docquery-io-openapi.yml\n  - https://docquery.io/docs\n- name: apiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: The same key is accepted as ?api_key=.\n  sources:\n  - openapi/docquery-io-openapi.yml\n  - https://docquery.io/docs\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://docquery.io/api/v1/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://docquery.io/oauth/authorize\n      tokenUrl: https://docquery.io/oauth/token\n      scopes:\n\
  \        mcp:read: Read-only access to one approved workspace via MCP\n  pkce: S256\n  dynamic_client_registration: https://docquery.io/oauth/register\n  description: Hosted MCP clients (Claude.ai, ChatGPT) sign in, pick a workspace and approve read-only access; revocable under Account -> Connected apps.\n  sources:\n  - https://docquery.io/.well-known/oauth-authorization-server\n  - https://docquery.io/.well-known/oauth-protected-resource\n  - https://docquery.io/mcp-server\ndemo_key:\n  value: dq_demo_readonly\n  scope: 'Read-only demo workspace: REST GET/HEAD and POST /api/v1/mcp; writes and GraphQL return 403 read_only_demo'\n  source: https://docquery.io/docs\n"
source_yaml_url: https://artifacts.apis.io/docquery-io/authentication/docquery-io-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Document Extraction
- Spreadsheets
- PDF
- REST
- GraphQL
- MCP
- Airtable
- Excel
- AI Agents
---
