---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aerware-ai-openapi-generated.yml
  format: yaml
  label: Konstruct REST API
  slug: konstruct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aerware-ai/openapi/_ae-authored/aerware-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AerwareAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: AerwareAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AerwareAI
provider_slug: aerware-ai
scheme_count: 1
schemes:
- applies_to:
  - Konstruct REST API
  - Konstruct MCP Server
  header: Authorization
  in: header
  key_prefix: pk_live_
  name: bearer
  observed:
    body: '{"error":"Unauthorized — requires Bearer token"}'
    status: 401
    url: https://konstruct.aerware.ai/packs/catalog
  obtain: app.aerware.ai -> Settings -> API Keys
  rotation: Rotate compromised keys from the same page.
  scheme: bearer
  type: http
slug: aerware-ai-authentication
source_filename: aerware-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://konstruct.aerware.ai/docs\ndocs: https://konstruct.aerware.ai/docs\nsummary: All Konstruct REST and MCP requests require an API key passed as a Bearer token in the Authorization\n  header. Keys follow the format pk_live_... and are generated from the AerwareAI account (app.aerware.ai ->\n  Settings -> API Keys); compromised keys are rotated from the same page.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: pk_live_\n  applies_to: [Konstruct REST API, Konstruct MCP Server]\n  obtain: app.aerware.ai -> Settings -> API Keys\n  rotation: Rotate compromised keys from the same page.\n  observed:\n    url: https://konstruct.aerware.ai/packs/catalog\n    status: 401\n    body: '{\"error\":\"Unauthorized — requires Bearer token\"}'\n"
source_yaml_url: https://artifacts.apis.io/aerware-ai/authentication/aerware-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Knowledge Graph
- Artificial Intelligence
- MCP
- AI Agents
- Knowledge Management
- Reasoning
---
