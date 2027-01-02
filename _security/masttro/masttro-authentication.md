---
anonymous_access: false
api_key_in: []
api_specs:
- filename: masttro-openapi-generated.yml
  format: yaml
  label: Masttro API
  slug: masttro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/masttro/openapi/_ae-authored/masttro-openapi-generated.yml
auth_types: []
description: 'Clients obtain a bearer token by POSTing their API key and secret to /Auth/Token. The token is then sent as an Authorization: Bearer <token> header on subsequent requests.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Masttro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Masttro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Masttro
provider_slug: masttro
scheme_count: 1
schemes:
- evidence: 'Exchange your API key and secret for a bearer token. Send the token as Authorization: Bearer <token> on every other request.'
  how_to_obtain: POST https://openapi.masttro.com/Auth/Token with JSON body containing "apiKey" and "apiSecret".
  location: body
  name: API Key
  type: apiKey
slug: masttro-authentication
source_filename: masttro-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.masttro.com/reference/auth.html
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.masttro.com/reference/auth.html\nsources:\n- https://developer.masttro.com/reference/auth.html\ndescription: 'Clients obtain a bearer token by POSTing their API key and secret to /Auth/Token. The token is then sent as an Authorization: Bearer\n  <token> header on subsequent requests.'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Exchange your API key and secret for a bearer token. Send the token as Authorization: Bearer <token> on every other request.'\n  location: body\n  how_to_obtain: POST https://openapi.masttro.com/Auth/Token with JSON body containing \"apiKey\" and \"apiSecret\".\nnote: No OAuth2, http‑basic, http‑bearer, JWT, HMAC, or mTLS schemes are documented on the page.\ndocs: https://developer.masttro.com/reference/auth.html\n"
source_yaml_url: https://artifacts.apis.io/masttro/authentication/masttro-authentication.yml
summary_line: 1 scheme
tags:
- WealthTech
- Family Office
- Software
- Asset Management
- Financial Services
---
