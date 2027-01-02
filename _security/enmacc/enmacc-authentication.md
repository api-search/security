---
anonymous_access: false
api_key_in: []
api_specs:
- filename: enmacc-openapi-generated.yml
  format: yaml
  label: Enmacc API
  slug: enmacc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enmacc/openapi/_ae-authored/enmacc-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Enmacc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Enmacc declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Enmacc
provider_slug: enmacc
scheme_count: 2
schemes:
- evidence: A two-legged OAuth2 approach (using client credentials) is implemented for authentication and results in a JWT access token.
  flows:
  - client_credentials
  how_to_obtain: Use the POST /authenticate endpoint with your client_id, client_secret as JSON body parameters and include the x-api-key header.
  name: OAuth2 Client Credentials
  token_url: /v2.3/authenticate
  type: oauth2
- evidence: Every API request has to have a valid x-api-key HTTP request header.
  header: x-api-key
  how_to_obtain: Provided by enmacc admin via the API‑Settings page.
  location: header
  name: API Key
  type: apiKey
slug: enmacc-authentication
source_filename: enmacc-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.enmacc.com/#usagePlans
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.enmacc.com/#usagePlans\nsources:\n- https://developer.enmacc.com/#usagePlans\n- https://developer.enmacc.com/#authentication\n- https://developer.enmacc.com/docs/trading/v23\ndescription: Authentication\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: A two-legged OAuth2 approach (using client credentials) is implemented for authentication and results in a JWT access token.\n  flows:\n  - client_credentials\n  token_url: /v2.3/authenticate\n  how_to_obtain: Use the POST /authenticate endpoint with your client_id, client_secret as JSON body parameters and include the x-api-key header.\n- type: apiKey\n  name: API Key\n  evidence: Every API request has to have a valid x-api-key HTTP request header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Provided by enmacc admin via the API‑Settings page.\ndocs: https://developer.enmacc.com/#usagePlans\n"
source_yaml_url: https://artifacts.apis.io/enmacc/authentication/enmacc-authentication.yml
summary_line: 2 schemes
tags:
- Energy
- Trading
- OTC
- Platform
- Energy Trading
---
