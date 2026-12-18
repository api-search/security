---
anonymous_access: false
api_key_in: []
api_specs:
- filename: duckie-agents-api-openapi.yml
  format: yaml
  label: Duckie Agents API
  slug: duckie-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-agents-api-openapi.yml
- filename: duckie-guardrails-api-openapi.yml
  format: yaml
  label: Duckie Guardrails API
  slug: duckie-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guardrails-api-openapi.yml
- filename: duckie-guidelines-api-openapi.yml
  format: yaml
  label: Duckie Guidelines API
  slug: duckie-guidelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-guidelines-api-openapi.yml
- filename: duckie-runbooks-api-openapi.yml
  format: yaml
  label: Duckie Runbooks API
  slug: duckie-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runbooks-api-openapi.yml
- filename: duckie-runs-api-openapi.yml
  format: yaml
  label: Duckie Runs API
  slug: duckie-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-runs-api-openapi.yml
- filename: duckie-tools-api-openapi.yml
  format: yaml
  label: Duckie Tools API
  slug: duckie-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duckie/openapi/duckie-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Duckie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Duckie secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Duckie
provider_slug: duckie
scheme_count: 2
schemes:
- description: 'API key created in Duckie Settings -> API & MCP, sent as "Authorization: Bearer dk_live_your_api_key". Keys start with dk_live_; the full key is shown once and Duckie stores only a hash and a display preview.'
  expiration_options:
  - No expiration
  - 90 days
  - 1 year
  key_prefix: dk_live_
  name: DuckieApiKey
  revocation: Revoking a key in Settings stops new requests with that key immediately.
  scheme: bearer
  scopes_ref: scopes/duckie-scopes.yml
  sources:
  - openapi/duckie-openapi.yml
  - https://docs.duckie.ai/api/authentication
  type: http
- applies_to: https://app.useduckie.ai/api/mcp
  description: The MCP endpoint https://app.useduckie.ai/api/mcp also supports OAuth for Claude custom connectors. Claude discovers Duckie's OAuth configuration from the MCP endpoint, registers itself as a public OAuth client, and Duckie issues an access token tied to the user, organization and approved scopes. Not declared in the OpenAPI.
  name: MCP OAuth (Claude custom connectors)
  sources:
  - https://docs.duckie.ai/api/mcp
  type: oauth2
slug: duckie-authentication
source_filename: duckie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.duckie.ai/api/authentication\ndocs: https://docs.duckie.ai/api/authentication\ndocs_pages:\n- https://docs.duckie.ai/api/authentication\n- https://docs.duckie.ai/api/api-key-management\n- https://docs.duckie.ai/api/mcp\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: DuckieApiKey\n  type: http\n  scheme: bearer\n  description: 'API key created in Duckie Settings -> API & MCP, sent as \"Authorization: Bearer dk_live_your_api_key\". Keys start with dk_live_; the full key is shown once and Duckie stores only a hash and a display preview.'\n  key_prefix: dk_live_\n  expiration_options: [No expiration, 90 days, 1 year]\n  revocation: Revoking a key in Settings stops new requests with that key immediately.\n  scopes_ref: scopes/duckie-scopes.yml\n  sources:\n  - openapi/duckie-openapi.yml\n  - https://docs.duckie.ai/api/authentication\n- name: MCP OAuth (Claude custom connectors)\n  type: oauth2\n  description:\
  \ The MCP endpoint https://app.useduckie.ai/api/mcp also supports OAuth for Claude custom connectors. Claude discovers Duckie's OAuth configuration from the MCP endpoint, registers itself as a public OAuth client, and Duckie issues an access token tied to the user, organization and approved scopes. Not declared in the OpenAPI.\n  applies_to: https://app.useduckie.ai/api/mcp\n  sources:\n  - https://docs.duckie.ai/api/mcp\nerrors:\n  missing_or_invalid: 401 unauthenticated\n  insufficient_scope: 403 permission_denied\n"
source_yaml_url: https://artifacts.apis.io/duckie/authentication/duckie-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Customer Support
- Help Desk
- MCP
- Automation
---
