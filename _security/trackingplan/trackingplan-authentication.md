---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trackingplan-export-api-openapi.yml
  format: yaml
  label: Trackingplan Export API
  slug: trackingplan-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-export-api-openapi.yml
- filename: trackingplan-status-by-day-and-provider-api-openapi.yml
  format: yaml
  label: Trackingplan Status By Day And Provider API
  slug: trackingplan-status-by-day-and-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackingplan/openapi/trackingplan-status-by-day-and-provider-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Trackingplan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trackingplan declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Trackingplan
provider_slug: trackingplan
scheme_count: 3
schemes:
- applies_to: Trackingplan Public API (Export API)
  description: The plan's sharing token goes in the sharing query parameter, alongside the plan ID in tp_id. The OpenAPI describes it as "Access token generated from the Share button in the plan dashboard (top right). Not available for plans in warmup phase." The contract declares no securitySchemes; the token is a required query parameter on each operation.
  in: query
  name: sharing
  parameter: sharing
  type: apiKey
- applies_to: Trackingplan MCP Endpoint (https://mcp.trackingplan.com/mcp)
  description: '"You don''t need an API key. Each person signs in with their own account." The first connection opens a browser sign-in. No scopes are documented.'
  name: mcp-oauth-sign-in
  type: oauth2
- applies_to: Trackingplan Exploration API
  description: Support sets this API up on request ("Ask support to set it up"). No authentication details are published.
  name: exploration-api
  type: unknown
slug: trackingplan-authentication
source_filename: trackingplan-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.trackingplan.com/docs/trackingplan-api\n- https://www.trackingplan.com/docs/trackingplan-export-api\n- https://www.trackingplan.com/docs/mcp-endpoint\ndocs: https://www.trackingplan.com/docs/trackingplan-api\nschemes:\n- name: sharing\n  type: apiKey\n  in: query\n  parameter: sharing\n  applies_to: Trackingplan Public API (Export API)\n  description: The plan's sharing token goes in the sharing query parameter, alongside the plan ID in tp_id. The OpenAPI describes it as \"Access token generated from the Share button in the plan dashboard (top right). Not available for plans in warmup phase.\" The contract declares no securitySchemes; the token is a required query parameter on each operation.\n- name: mcp-oauth-sign-in\n  type: oauth2\n  applies_to: Trackingplan MCP Endpoint (https://mcp.trackingplan.com/mcp)\n  description: '\"You don''t need an API key. Each person signs in with their own account.\" The first\
  \ connection opens a browser sign-in. No scopes are documented.'\n- name: exploration-api\n  type: unknown\n  applies_to: Trackingplan Exploration API\n  description: Support sets this API up on request (\"Ask support to set it up\"). No authentication details are published.\n"
source_yaml_url: https://artifacts.apis.io/trackingplan/authentication/trackingplan-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Analytics
- Data Quality
- Tracking
- Monitoring
- Marketing
- Privacy
- Consent Management
---
