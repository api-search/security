---
anonymous_access: false
api_key_in: []
api_specs:
- filename: machfive-io-campaigns-openapi-generated.yml
  format: yaml
  label: MachFive Campaigns API
  slug: campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-campaigns-openapi-generated.yml
- filename: machfive-io-core-openapi-generated.yml
  format: yaml
  label: MachFive core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-core-openapi-generated.yml
- filename: machfive-io-generation-openapi-generated.yml
  format: yaml
  label: MachFive generation API
  slug: generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-generation-openapi-generated.yml
- filename: machfive-io-lists-openapi-generated.yml
  format: yaml
  label: MachFive lists API
  slug: lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-lists-openapi-generated.yml
- filename: machfive-io-workspace-openapi-generated.yml
  format: yaml
  label: MachFive Workspace API
  slug: workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machfive-io/openapi/_ae-authored/machfive-io-workspace-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MachFive Authentication
name_suffix: Authentication
oauth_flows: []
overview: MachFive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MachFive
provider_slug: machfive-io
scheme_count: 2
schemes:
- format: 'Authorization: Bearer <your_api_key>'
  header: Authorization
  in: header
  name: bearer
  recommended: true
  scheme: bearer
  type: http
- format: 'X-API-Key: <your_api_key>'
  header: X-API-Key
  in: header
  name: apiKeyHeader
  type: apiKey
slug: machfive-io-authentication
source_filename: machfive-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.machfive.co/guides/authentication\ndocs: https://developer.machfive.co/guides/authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <your_api_key>'\n  recommended: true\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  format: 'X-API-Key: <your_api_key>'\ncredentials:\n  issued_in: 'MachFive app: Settings → Integrations → API Keys → Create API key'\n  key_format: mf_live_ followed by 32 hexadecimal characters\n  shown_once: true\n  workspace_scoped: true\n  revocable: true\n  multiple_keys: true\n  scoped: true\n  scopes_ref: scopes/machfive-io-scopes.yml\n  default_access: Keys created without explicit scopes have full access (backward compatibility).\nerrors:\n- status: 401\n  error: UNAUTHORIZED\n  message: 'Missing API key. Use Authorization: Bearer <key> or X-API-Key.'\n- status: 401\n\
  \  error: UNAUTHORIZED\n  message: Invalid API key.\n- status: 403\n  error: FORBIDDEN\n  message: Key lacks a required scope; detail lists the required and present scopes.\nunauthenticated_operations:\n- GET /api/v1/health\nmcp:\n  note: The MCP server at https://mcp.machfive.co/mcp also accepts the API key in the URL path (https://mcp.machfive.co/mcp/YOUR_API_KEY) for clients without header support, per mcp/machfive-io-mcp.yml.\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/machfive-io/authentication/machfive-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cold Email
- Sales Outreach
- Lead Generation
- Email Marketing
- Artificial Intelligence
- MCP
---
