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
description: Authentication methods for Frill API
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
  how_to_obtain: You can find your API key in the Frill Dashboard.
  location: header
  name: Bearer
  type: http-bearer
- evidence: Include the API key as part of the request path in the format `?api_key=API_KEY`.
  how_to_obtain: You can request an API Key from the Frill Dashboard.
  location: query
  name: api_key
  type: apiKey
- evidence: Provide your API key as the basic auth **username** value.
  header: Authorization
  how_to_obtain: You can find your API key in the Frill Dashboard.
  location: header
  name: Basic
  type: http-basic
slug: aspora-authentication
source_filename: aspora-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.frill.co/api/authentication.md
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.frill.co/api/authentication.md\nsources:\n- https://developers.frill.co/api/authentication.md\n- https://developers.frill.co/api/quick-start.md\n- https://developers.frill.co/frill-script/quick-start.md\n- https://developers.frill.co/single-sign-on/quick-start.md\ndescription: Authentication methods for Frill API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Include the API Key in the `Authorization` header where the value is prefixed with `Bearer` in the format:'\n  location: header\n  header: Authorization\n  how_to_obtain: You can find your API key in the Frill Dashboard.\n- type: apiKey\n  name: api_key\n  evidence: Include the API key as part of the request path in the format `?api_key=API_KEY`.\n  location: query\n  how_to_obtain: You can request an API Key from the Frill Dashboard.\n- type: http-basic\n  name: Basic\n  evidence: Provide your\
  \ API key as the basic auth **username** value.\n  location: header\n  header: Authorization\n  how_to_obtain: You can find your API key in the Frill Dashboard.\nnote: No OAuth2 flows or JWT/HMAC/MTLS schemes are documented.\ndocs: https://developers.frill.co/api/authentication.md\n"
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
