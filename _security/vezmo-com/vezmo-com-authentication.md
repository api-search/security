---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vezmo-com-openapi-generated.yml
  format: yaml
  label: Vezmo API
  slug: vezmo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vezmo-com/openapi/_ae-authored/vezmo-com-openapi-generated.yml
auth_types: []
description: Authentication methods as described in Vezmo API documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Vezmo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vezmo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Vezmo
provider_slug: vezmo-com
scheme_count: 3
schemes:
- evidence: Send them only to Create token, in the x-api-key and x-api-secret headers.
  header: x-api-key
  location: header
  name: API Key
  type: apiKey
- evidence: Send them only to Create token, in the x-api-key and x-api-secret headers.
  header: x-api-secret
  location: header
  name: API Secret
  type: apiKey
- evidence: 'Every API call carries a short-lived access token. Get one by sending your key ID and secret to Create token, then send it as Authorization: Bearer <token> .'
  header: Authorization
  location: header
  name: Bearer Token
  type: http-bearer
slug: vezmo-com-authentication
source_filename: vezmo-com-authentication.yml
source_heading: Authentication Profile
source_url: https://user.vezmo.com/docs/v1/authentication
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://user.vezmo.com/docs/v1/authentication\nsources:\n- https://user.vezmo.com/docs/v1/authentication\n- https://user.vezmo.com/docs/v1/authentication/create-token\n- https://user.vezmo.com/docs/v1/authentication/refresh-token\n- https://vezmo.com/docs/developers/api-keys\ndescription: Authentication methods as described in Vezmo API documentation.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send them only to Create token, in the x-api-key and x-api-secret headers.\n  location: header\n  header: x-api-key\n- type: apiKey\n  name: API Secret\n  evidence: Send them only to Create token, in the x-api-key and x-api-secret headers.\n  location: header\n  header: x-api-secret\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Every API call carries a short-lived access token. Get one by sending your key ID and secret to Create token, then send it as Authorization:\n\
  \    Bearer <token> .'\n  location: header\n  header: Authorization\nnote: OAuth2 flows are not used; token is obtained via the Create token endpoint.\ndocs: https://user.vezmo.com/docs/v1/authentication\n"
source_yaml_url: https://artifacts.apis.io/vezmo-com/authentication/vezmo-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Payments
- Banking
- Cards
---
