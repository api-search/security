---
anonymous_access: false
api_key_in: []
api_specs:
- filename: linkedapi-io-openapi-generated.yml
  format: yaml
  label: Linked API
  slug: linked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkedapi-io/openapi/_ae-authored/linkedapi-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Linked API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linked API declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Linked API
provider_slug: linkedapi-io
scheme_count: 3
schemes:
- applies_to:
  - account endpoints
  - admin endpoints
  header: linked-api-token
  in: header
  name: linkedApiToken
  type: apiKey
- applies_to:
  - account endpoints
  header: identification-token
  in: header
  name: identificationToken
  type: apiKey
- applies_to:
  - https://mcp.linkedapi.io
  in: query
  name: mcpQueryTokens
  parameters:
  - linked-api-token
  - identification-token
  type: apiKey
slug: linkedapi-io-authentication
source_filename: linkedapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://linkedapi.io/docs/making-requests\ndocs: https://linkedapi.io/docs/making-requests#authorization\nsummary: 'Every account endpoint takes two headers: linked-api-token (main account token) and identification-token (one per connected LinkedIn account). Admin API endpoints take only linked-api-token. Tokens\n  come from the dashboard at app.linkedapi.io. The MCP server takes the same tokens as URL query parameters.'\nschemes:\n- name: linkedApiToken\n  type: apiKey\n  in: header\n  header: linked-api-token\n  applies_to:\n  - account endpoints\n  - admin endpoints\n- name: identificationToken\n  type: apiKey\n  in: header\n  header: identification-token\n  applies_to:\n  - account endpoints\n- name: mcpQueryTokens\n  type: apiKey\n  in: query\n  parameters:\n  - linked-api-token\n  - identification-token\n  applies_to:\n  - https://mcp.linkedapi.io\n"
source_yaml_url: https://artifacts.apis.io/linkedapi-io/authentication/linkedapi-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- LinkedIn
- Automation
- Sales Engagement
- Lead Generation
- Recruiting
- Data Extraction
- MCP
- AI Agents
- Social Media
---
