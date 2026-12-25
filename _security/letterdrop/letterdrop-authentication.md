---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: letterdrop-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Accounts API
  slug: letterdrop-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-accounts-api-openapi.yml
- filename: letterdrop-analytics-api-openapi.yml
  format: yaml
  label: Letterdrop Analytics API
  slug: letterdrop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-analytics-api-openapi.yml
- filename: letterdrop-buyer-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Buyer filters API
  slug: letterdrop-buyer-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-buyer-filters-api-openapi.yml
- filename: letterdrop-company-context-api-openapi.yml
  format: yaml
  label: Letterdrop Company context API
  slug: letterdrop-company-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-company-context-api-openapi.yml
- filename: letterdrop-contacts-api-openapi.yml
  format: yaml
  label: Letterdrop Contacts API
  slug: letterdrop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-contacts-api-openapi.yml
- filename: letterdrop-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Filters API
  slug: letterdrop-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-filters-api-openapi.yml
- filename: letterdrop-public-profiles-api-openapi.yml
  format: yaml
  label: Letterdrop Public profiles API
  slug: letterdrop-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-public-profiles-api-openapi.yml
- filename: letterdrop-target-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Target accounts API
  slug: letterdrop-target-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-target-accounts-api-openapi.yml
- filename: letterdrop-vendors-api-openapi.yml
  format: yaml
  label: Letterdrop Vendors API
  slug: letterdrop-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-vendors-api-openapi.yml
- filename: letterdrop-workflows-api-openapi.yml
  format: yaml
  label: Letterdrop Workflows API
  slug: letterdrop-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workflows-api-openapi.yml
- filename: letterdrop-workspaces-api-openapi.yml
  format: yaml
  label: Letterdrop Workspaces API
  slug: letterdrop-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workspaces-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Letterdrop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Letterdrop secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Letterdrop
provider_slug: letterdrop
scheme_count: 2
schemes:
- description: Workspace API key. Find it in Letterdrop under Settings → Integrations → API Key. Full access to the workspace.
  in: header
  name: WorkspaceKey
  parameter: api-key
  scope: An API key belongs to one workspace and only ever reaches its own workspace.
  sources:
  - openapi/letterdrop-openapi.yml
  - https://docs.letterdrop.com/authentication.md
  type: apiKey
- description: 'MCP OAuth token sent as Authorization: Bearer <token>. Access is the scopes granted when the token was issued (mcp.read, mcp.write).'
  name: BearerAuth
  note: The OpenAPI declares this as http bearer, not as an oauth2 scheme with flows; scopes are documented in prose (see scopes/letterdrop-scopes.yml).
  oauth_documented: true
  oauth_flows_in_spec: false
  scheme: bearer
  scope: A user token only reaches workspaces its user belongs to; GET /workspaces lists them and PUT /workspaces/active switches the active one.
  sources:
  - openapi/letterdrop-openapi.yml
  - https://docs.letterdrop.com/authentication.md
  type: http
slug: letterdrop-authentication
source_filename: letterdrop-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.letterdrop.com/authentication.md\ndocs: https://docs.letterdrop.com/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  note: \"Every endpoint takes one of: a workspace API key (api-key header) or an MCP OAuth token (Authorization: Bearer). A credential in the query string is rejected.\"\nschemes:\n- name: WorkspaceKey\n  type: apiKey\n  in: header\n  parameter: api-key\n  description: \"Workspace API key. Find it in Letterdrop under Settings → Integrations → API Key. Full access to the workspace.\"\n  scope: An API key belongs to one workspace and only ever reaches its own workspace.\n  sources:\n  - openapi/letterdrop-openapi.yml\n  - https://docs.letterdrop.com/authentication.md\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: \"MCP OAuth token sent as Authorization: Bearer <token>. Access is the scopes granted when the token was issued (mcp.read, mcp.write).\"\
  \n  scope: A user token only reaches workspaces its user belongs to; GET /workspaces lists them and PUT /workspaces/active switches the active one.\n  oauth_documented: true\n  oauth_flows_in_spec: false\n  note: The OpenAPI declares this as http bearer, not as an oauth2 scheme with flows; scopes are documented in prose (see scopes/letterdrop-scopes.yml).\n  sources:\n  - openapi/letterdrop-openapi.yml\n  - https://docs.letterdrop.com/authentication.md\nwebhook_authentication:\n  description: \"Every request carries your workspace's api-key header; compare it with your key.\"\n  source: https://docs.letterdrop.com/webhooks.md\n"
source_yaml_url: https://artifacts.apis.io/letterdrop/authentication/letterdrop-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Sales Intelligence
- Competitive Intelligence
- Buyer Intent
- B2B Sales
- Account Based Marketing
- Webhooks
- REST API
---
