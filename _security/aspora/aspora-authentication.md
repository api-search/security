---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aspora-openapi-generated.yml
  format: yaml
  label: Aspora API
  slug: aspora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspora/openapi/_ae-authored/aspora-openapi-generated.yml
auth_types: []
description: Authentication schemes for Aspora API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Aspora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aspora declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Aspora
provider_slug: aspora
scheme_count: 3
schemes:
- evidence: 'Include the API Key in the `Authorization` header where the value is prefixed with `Bearer` in the format:'
  header: Authorization
  location: header
  name: HTTP Header - Bearer auth
  type: http-bearer
- evidence: Include the API key as part of the request path in the format `?api_key=API_KEY`.
  location: query
  name: Query string
  type: apiKey
- evidence: Provide your API key as the basic auth **username** value. You do not need to provide a password.
  header: Authorization
  location: header
  name: HTTP Header - Basic auth
  type: http-basic
slug: aspora-authentication
source_filename: aspora-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.frill.co/api/authentication.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.frill.co/api/authentication.md\nsources:\n- https://developers.frill.co/api/authentication.md\n- https://developers.frill.co/api/authentication\n- https://developers.frill.co/api/quick-start#get-your-api-key\n- https://developers.frill.co/api/quick-start.md\ndescription: Authentication schemes for Aspora API\nschemes:\n- type: http-bearer\n  name: HTTP Header - Bearer auth\n  evidence: 'Include the API Key in the `Authorization` header where the value is prefixed with `Bearer` in the format:'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: Query string\n  evidence: Include the API key as part of the request path in the format `?api_key=API_KEY`.\n  location: query\n- type: http-basic\n  name: HTTP Header - Basic auth\n  evidence: Provide your API key as the basic auth **username** value. You do not need to provide a password.\n  location:\
  \ header\n  header: Authorization\nnote: No OAuth2 flows are documented for this provider.\ndocs: https://developers.frill.co/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/aspora/authentication/aspora-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Fintech
- Remittances
- Cross-Border Payments
- Money Transfer
- Banking
- Digital Gold
- Consumer Finance
- India
---
