---
anonymous_access: true
api_key_in: []
api_specs:
- filename: paintcolorhq-com-colors-api-openapi.yml
  format: yaml
  label: Paint Color HQ Colors API
  slug: paintcolorhq-com-colors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paintcolorhq-com/openapi/paintcolorhq-com-colors-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Paint Color HQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paint Color HQ declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Paint Color HQ
provider_slug: paintcolorhq-com
scheme_count: 2
schemes:
- applies_to: free tier (www.paintcolorhq.com/api/*, /api/mcp)
  evidence: They run as written, with no key.
  type: none
- applies_to: paid tier (RapidAPI listing paint-color-match-api1)
  evidence: Authentication, rate limits, and billing are handled by RapidAPI.
  provider: RapidAPI
  type: apiKey
  url: https://rapidapi.com/support-weGRmXmTU/api/paint-color-match-api1
slug: paintcolorhq-com-authentication
source_filename: paintcolorhq-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.paintcolorhq.com/api\ndocs: https://www.paintcolorhq.com/api\nname: Paint Color HQ authentication\nschemes:\n- type: none\n  applies_to: free tier (www.paintcolorhq.com/api/*, /api/mcp)\n  evidence: \"They run as written, with no key.\"\n- type: apiKey\n  provider: RapidAPI\n  applies_to: paid tier (RapidAPI listing paint-color-match-api1)\n  evidence: \"Authentication, rate limits, and billing are handled by RapidAPI.\"\n  url: https://rapidapi.com/support-weGRmXmTU/api/paint-color-match-api1\nnote: The OpenAPI (openapi.json, 3.0.3) declares no securitySchemes; the free API and MCP server need no key. The paid tier is reached through RapidAPI, which issues and checks the key; the provider documents no key scheme of its own.\n"
source_yaml_url: https://artifacts.apis.io/paintcolorhq-com/authentication/paintcolorhq-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Paint Colors
- Color Matching
- Color Science
- Home Improvement
- Interior Design
- MCP
---
