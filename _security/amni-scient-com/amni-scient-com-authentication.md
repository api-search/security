---
anonymous_access: false
api_key_in: []
api_specs:
- filename: amni-scient-com-openapi-generated.yml
  format: yaml
  label: Amni-CAD Headless API
  slug: amni-cad-headless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amni-scient-com/openapi/_ae-authored/amni-scient-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AMNI-SCIENT Authentication
name_suffix: Authentication
oauth_flows: []
overview: AMNI-SCIENT declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AMNI-SCIENT
provider_slug: amni-scient-com
scheme_count: 2
schemes:
- description: 'A separate local token protects the HTTP API from other programs and web pages. It is created on first use, stored next to the key, and printed by node amnicad.mjs token. Send it as Authorization: Bearer <token>.'
  exempt:
  - GET /v1/health
  name: local token
  scheme: bearer
  type: http
- description: The Pro or Enterprise key is a license signed by the Amni-CAD license server, checked on the computer by `activate`, and renewed automatically against the license server.
  name: Amni-CAD license key
  type: license-key
slug: amni-scient-com-authentication
source_filename: amni-scient-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Amni-CAD Headless API authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://amni-scient.com/amni-cad-api\ndocs: https://amni-scient.com/amni-cad-api\nschemes:\n- type: http\n  scheme: bearer\n  name: local token\n  description: 'A separate local token protects the HTTP API from other programs and web pages. It is created on first use, stored next to the key, and printed by node amnicad.mjs token. Send it as Authorization:\n    Bearer <token>.'\n  exempt:\n  - GET /v1/health\n- type: license-key\n  name: Amni-CAD license key\n  description: The Pro or Enterprise key is a license signed by the Amni-CAD license server, checked on the computer by `activate`, and renewed automatically against the license server.\nmcp:\n  auth: none\n  note: The remote MCP relay uses a secret link key in the URL path, per the MCP registry entry.\n"
source_yaml_url: https://artifacts.apis.io/amni-scient-com/authentication/amni-scient-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CAD
- Engineering
- Simulation
- Manufacturing
- MCP
- CAM
- Finite Element Analysis
---
