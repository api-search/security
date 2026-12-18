---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Drillbit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Drillbit declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Drillbit
provider_slug: drillbit
scheme_count: 1
schemes:
- applies_to:
  - Drillbit MCP Server
  authorization_servers:
  - https://chcsxldhbhpqgtbbirof.supabase.co/auth/v1
  evidence: '{"resource":"https://drillbit.ai/api/mcp","authorization_servers":["https://chcsxldhbhpqgtbbirof.supabase.co/auth/v1"]}'
  in: header
  name: mcp-oauth-bearer
  resource: https://drillbit.ai/api/mcp
  scheme: bearer
  type: oauth2
slug: drillbit-authentication
source_filename: drillbit-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://drillbit.ai/.well-known/oauth-protected-resource\nnote: >-\n  Drillbit publishes no REST API or auth documentation. Its only advertised programmatic surface is the MCP\n  server named by its RFC 9728 protected-resource metadata; anonymous MCP calls answer 401 invalid_token\n  \"A bearer token is required\" (recorded by the discovery module). Scopes are not published.\nschemes:\n- name: mcp-oauth-bearer\n  type: oauth2\n  in: header\n  scheme: bearer\n  resource: https://drillbit.ai/api/mcp\n  authorization_servers:\n  - https://chcsxldhbhpqgtbbirof.supabase.co/auth/v1\n  evidence: '{\"resource\":\"https://drillbit.ai/api/mcp\",\"authorization_servers\":[\"https://chcsxldhbhpqgtbbirof.supabase.co/auth/v1\"]}'\n  applies_to:\n  - Drillbit MCP Server\n"
source_yaml_url: https://artifacts.apis.io/drillbit/authentication/drillbit-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Home Services
- Contractors
- CRM
- Scheduling
- Dispatch
- Lead Generation
---
