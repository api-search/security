---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dialo-be-feed-api-openapi.yml
  format: yaml
  label: Dialo.be Feed API
  slug: dialo-be-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-feed-api-openapi.yml
- filename: dialo-be-numbers-api-openapi.yml
  format: yaml
  label: Dialo.be Numbers API
  slug: dialo-be-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-numbers-api-openapi.yml
- filename: dialo-be-places-api-openapi.yml
  format: yaml
  label: Dialo.be Places API
  slug: dialo-be-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dialo-be/openapi/dialo-be-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Dialo.be Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dialo.be declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Dialo.be
provider_slug: dialo-be
scheme_count: 1
schemes:
- applies_to:
  - https://fr.dialo.be/api/v1
  - https://nl.dialo.be/api/v1
  - https://fr.dialo.be/mcp
  - https://fr.dialo.be/a2a
  evidence: 'Base URL: `https://nl.dialo.be/api/v1`. Read-only JSON over HTTPS, CORS open to every origin, no key.'
  type: none
slug: dialo-be-authentication
source_filename: dialo-be-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Dialo.be authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://fr.dialo.be/developers/api\ndocs: https://fr.dialo.be/developers/api\nschemes:\n- type: none\n  applies_to: [https://fr.dialo.be/api/v1, https://nl.dialo.be/api/v1, https://fr.dialo.be/mcp, https://fr.dialo.be/a2a]\n  evidence: 'Base URL: `https://nl.dialo.be/api/v1`. Read-only JSON over HTTPS, CORS open to every origin, no key.'\nsummary: 'The public API (no securitySchemes in the OpenAPI), the MCP server (docs \"Authentication: none\") and the A2A agent (docs \"Authentication: none\") are anonymous; access is metered per client IP address.'\n"
source_yaml_url: https://artifacts.apis.io/dialo-be/authentication/dialo-be-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- Belgium
- MCP
- A2A
- Open Data
---
