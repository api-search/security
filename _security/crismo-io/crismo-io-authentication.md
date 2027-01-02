---
anonymous_access: false
api_key_in: []
api_specs:
- filename: crismo-io-openapi-generated.yml
  format: yaml
  label: crismo REST API
  slug: crismo-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crismo-io/openapi/_ae-authored/crismo-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: crismo Authentication
name_suffix: Authentication
oauth_flows: []
overview: crismo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: crismo
provider_slug: crismo-io
scheme_count: 2
schemes:
- applies_to:
  - https://api.crismo.io
  - '@crismo-io/mcp (CRISMO_API_KEY)'
  - crismo CLI
  description: Send your API key as a bearer token. Keys are scoped to a single workspace; requests without a valid key return 401. Generated from workspace settings once API access is enabled (AI or Enterprise plan).
  key_format: crismo_XXXX_...
  name: bearer-api-key
  scheme: bearer
  scope: single workspace (tenant-scoped)
  type: http
- applies_to:
  - https://mcp.crismo.io/mcp
  authorization_url: https://mcp.crismo.io/authorize
  description: OAuth 2.1 with PKCE per the MCP authorization specification, per-person consent; access tokens last one hour and are renewed in the background; refresh-token reuse revokes the whole connection.
  flows:
  - authorization_code
  name: mcp-oauth
  pkce: S256
  registration_url: https://mcp.crismo.io/register
  revocation_url: https://mcp.crismo.io/revoke
  scopes:
  - mcp
  token_url: https://mcp.crismo.io/token
  type: oauth2
slug: crismo-io-authentication
source_filename: crismo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: crismo authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.crismo.io/docs/api; https://www.crismo.io/docs/mcp; https://www.crismo.io/docs/claude; https://mcp.crismo.io/.well-known/oauth-authorization-server\ndocs: https://www.crismo.io/docs/api\nschemes:\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  applies_to:\n  - https://api.crismo.io\n  - '@crismo-io/mcp (CRISMO_API_KEY)'\n  - crismo CLI\n  key_format: crismo_XXXX_...\n  scope: single workspace (tenant-scoped)\n  description: Send your API key as a bearer token. Keys are scoped to a single workspace; requests without a valid key return 401. Generated from workspace settings once API access is enabled (AI or Enterprise\n    plan).\n- name: mcp-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  applies_to:\n  - https://mcp.crismo.io/mcp\n  authorization_url: https://mcp.crismo.io/authorize\n  token_url: https://mcp.crismo.io/token\n  revocation_url: https://mcp.crismo.io/revoke\n\
  \  registration_url: https://mcp.crismo.io/register\n  scopes:\n  - mcp\n  description: OAuth 2.1 with PKCE per the MCP authorization specification, per-person consent; access tokens last one hour and are renewed in the background; refresh-token reuse revokes the whole connection.\n"
source_yaml_url: https://artifacts.apis.io/crismo-io/authentication/crismo-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- BPMN
- Process Modeling
- Process Mining
- MCP
- AI Agents
- Business Process Management
---
