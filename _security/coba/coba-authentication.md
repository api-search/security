---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'All requests to the Coba API must be authenticated using two credentials: an API Client Key and an Access Token.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Coba Authentication
name_suffix: Authentication
oauth_flows: []
overview: Coba declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Coba
provider_slug: coba
scheme_count: 2
schemes:
- evidence: 'Authorization : This is where you pass your Access Token .'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'X-Coba-Metal-API-Key : This is where you include your API Client Key .'
  header: X-Coba-Metal-API-Key
  location: header
  name: X-Coba-Metal-API-Key
  type: apiKey
slug: coba-authentication
source_filename: coba-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.coba.ai/authentication
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.coba.ai/authentication\nsources:\n- https://docs.coba.ai/authentication\n- https://docs.coba.ai/quickstart\ndescription: 'All requests to the Coba API must be authenticated using two credentials: an API Client Key and an Access Token.'\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization : This is where you pass your Access Token .'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-Coba-Metal-API-Key\n  evidence: 'X-Coba-Metal-API-Key : This is where you include your API Client Key .'\n  location: header\n  header: X-Coba-Metal-API-Key\nnote: OAuth2 is not required — Coba uses a streamlined token-based system designed for fast and safe integrations.\ndocs: https://docs.coba.ai/authentication\n"
source_yaml_url: https://artifacts.apis.io/coba/authentication/coba-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Payments
- Fintech
- Cross-Border
---
