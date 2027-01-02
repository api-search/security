---
anonymous_access: false
api_key_in: []
api_specs:
- filename: impulsewatch-io-openapi-generated.yml
  format: yaml
  label: ImpulseWatch REST API
  slug: impulsewatch-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/impulsewatch-io/openapi/_ae-authored/impulsewatch-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ImpulseWatch Authentication
name_suffix: Authentication
oauth_flows: []
overview: ImpulseWatch declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: ImpulseWatch
provider_slug: impulsewatch-io
scheme_count: 4
schemes:
- applies_to: REST API https://api.impulsewatch.io/v1
  header: 'Authorization: Bearer <key>'
  key_prefix: iw_live_
  name: API key bearer
  notes: Keys are created in app.impulsewatch.io Settings -> API Keys and bound to a single org_id; RBAC roles viewer / editor / admin gate reads, mutations and admin endpoints.
  scheme: bearer
  type: http
- applies_to: SCIM 2.0 API https://api.impulsewatch.io/scim/v2
  key_prefix: iw_scim_
  name: SCIM bearer token
  scheme: bearer
  type: http
- applies_to: Hosted MCP https://mcp.impulsewatch.io/mcp
  authorization_server: https://mcp.impulsewatch.io
  dynamic_client_registration: true
  flows:
  - authorizationCode (PKCE S256)
  name: MCP OAuth 2.1
  notes: An ImpulseWatch API key is also accepted as bearer on the MCP endpoint.
  scopes:
  - mcp:tools
  - mcp:read
  type: oauth2
- applies_to: agent telemetry ingestion
  key_prefix: iw_db_ (database agent push); host bearer token for Linux agents
  name: Agent tokens
  scheme: bearer
  type: http
slug: impulsewatch-io-authentication
source_filename: impulsewatch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.impulsewatch.io/developers/api\ndocs: https://docs.impulsewatch.io/developers/api\nschemes:\n- name: API key bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key>'\n  key_prefix: iw_live_\n  applies_to: REST API https://api.impulsewatch.io/v1\n  notes: Keys are created in app.impulsewatch.io Settings -> API Keys and bound to a single org_id; RBAC roles viewer\n    / editor / admin gate reads, mutations and admin endpoints.\n- name: SCIM bearer token\n  type: http\n  scheme: bearer\n  key_prefix: iw_scim_\n  applies_to: SCIM 2.0 API https://api.impulsewatch.io/scim/v2\n- name: MCP OAuth 2.1\n  type: oauth2\n  flows:\n  - authorizationCode (PKCE S256)\n  authorization_server: https://mcp.impulsewatch.io\n  dynamic_client_registration: true\n  scopes:\n  - mcp:tools\n  - mcp:read\n  applies_to: Hosted MCP https://mcp.impulsewatch.io/mcp\n  notes: An ImpulseWatch API key is also accepted as\
  \ bearer on the MCP endpoint.\n- name: Agent tokens\n  type: http\n  scheme: bearer\n  key_prefix: iw_db_ (database agent push); host bearer token for Linux agents\n  applies_to: agent telemetry ingestion\ndocs_also:\n- https://docs.impulsewatch.io/developers/scim\n- https://docs.impulsewatch.io/developers/terraform-mcp\n"
source_yaml_url: https://artifacts.apis.io/impulsewatch-io/authentication/impulsewatch-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Uptime Monitoring
- Observability
- Incident Management
- Status Pages
- Synthetic Monitoring
- Database Monitoring
- MCP
---
