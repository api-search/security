---
anonymous_access: true
api_key_in: []
api_specs:
- filename: callerrating-com-feed-api-openapi.yml
  format: yaml
  label: CallerRating Feed API
  slug: callerrating-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-feed-api-openapi.yml
- filename: callerrating-com-numbers-api-openapi.yml
  format: yaml
  label: CallerRating Numbers API
  slug: callerrating-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-numbers-api-openapi.yml
- filename: callerrating-com-places-api-openapi.yml
  format: yaml
  label: CallerRating Places API
  slug: callerrating-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-places-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: CallerRating Authentication
name_suffix: Authentication
oauth_flows: []
overview: CallerRating declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CallerRating
provider_slug: callerrating-com
scheme_count: 1
schemes:
- applies_to:
  - https://callerrating.com/api/v1
  - https://callerrating.com/mcp
  - https://callerrating.com/a2a
  evidence: 'Base URL: `https://callerrating.com/api/v1`. Read-only JSON over HTTPS, CORS open to every origin, no key.'
  type: none
slug: callerrating-com-authentication
source_filename: callerrating-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: CallerRating authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://callerrating.com/developers/api\ndocs: https://callerrating.com/developers/api\nschemes:\n- type: none\n  applies_to: [https://callerrating.com/api/v1, https://callerrating.com/mcp, https://callerrating.com/a2a]\n  evidence: 'Base URL: `https://callerrating.com/api/v1`. Read-only JSON over HTTPS, CORS open to every origin, no key.'\nsummary: 'The public API, the MCP server (docs \"Authentication: none\"; server card authentication.required false) and the A2A agent (card securitySchemes empty) are anonymous; access is metered per client IP address.'\n"
source_yaml_url: https://artifacts.apis.io/callerrating-com/authentication/callerrating-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- MCP
- A2A
- Open Data
---
