---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pincushion-io-openapi-generated.yml
  format: yaml
  label: Pincushion Sync Annotations REST API
  slug: pincushion-sync-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pincushion-io/openapi/_ae-authored/pincushion-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Pincushion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pincushion declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Pincushion
provider_slug: pincushion-io
scheme_count: 4
schemes:
- applies_to: hosted MCP endpoint
  authorization_url: https://www.pincushion.io/api/mcp-oauth/authorize
  flows:
  - authorization_code (PKCE S256)
  - refresh_token
  name: mcpOAuth
  registration: dynamic client registration and client ID metadata documents supported
  token_endpoint_auth: none (public clients)
  token_url: https://www.pincushion.io/api/mcp-oauth/token
  type: oauth2
- applies_to: hosted MCP endpoint
  description: 'Authorization: Bearer <PINCUSHION_LICENSE_KEY> on the hosted MCP endpoint (the provider prefers the header).'
  name: licenseKeyBearer
  scheme: bearer
  type: http
- applies_to: hosted MCP endpoint and REST sync-annotations endpoint
  header: x-license-key
  in: header
  name: licenseKeyHeader
  type: apiKey
- applies_to: hosted MCP endpoint
  description: For clients that accept only a URL; the provider warns query-string keys end up in logs.
  in: query
  name: licenseKeyQuery
  param: token
  type: apiKey
slug: pincushion-io-authentication
source_filename: pincushion-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.pincushion.io/api\n- https://www.pincushion.io/mcp\n- https://www.pincushion.io/guides/automate-pincushion\n- https://www.pincushion.io/.well-known/oauth-authorization-server\ndocs: https://www.pincushion.io/mcp\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code (PKCE S256)\n  - refresh_token\n  authorization_url: https://www.pincushion.io/api/mcp-oauth/authorize\n  token_url: https://www.pincushion.io/api/mcp-oauth/token\n  registration: dynamic client registration and client ID metadata documents supported\n  token_endpoint_auth: none (public clients)\n  applies_to: hosted MCP endpoint\n- name: licenseKeyBearer\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <PINCUSHION_LICENSE_KEY> on the hosted MCP endpoint (the provider prefers the header).'\n  applies_to: hosted MCP endpoint\n- name: licenseKeyHeader\n  type: apiKey\n  in: header\n  header: x-license-key\n\
  \  applies_to: hosted MCP endpoint and REST sync-annotations endpoint\n- name: licenseKeyQuery\n  type: apiKey\n  in: query\n  param: token\n  description: For clients that accept only a URL; the provider warns query-string keys end up in logs.\n  applies_to: hosted MCP endpoint\n"
source_yaml_url: https://artifacts.apis.io/pincushion-io/authentication/pincushion-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Visual Feedback
- MCP
- AI Coding Agents
- Website Feedback
- Design QA
- Developer Tools
- Bug Reporting
---
