---
anonymous_access: false
api_key_in: []
api_specs:
- filename: koywe-openapi.json
  format: json
  label: Koywe Financial API
  slug: koywe-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/koywe/openapi/koywe-openapi.json
auth_types: []
description: Koywe uses a token‑based authentication flow. Clients obtain a JWT by POSTing their apiKey and secret to the sign‑in endpoint and then send the token in the Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Koywe Authentication
name_suffix: Authentication
oauth_flows: []
overview: Koywe declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Koywe
provider_slug: koywe
scheme_count: 1
schemes:
- evidence: 'Once you have received the token, include it in the Authorization header of all subsequent API requests:'
  header: Authorization
  how_to_obtain: POST to the authentication endpoint with JSON body containing "apiKey" and "secret".
  location: header
  name: Bearer
  token_url: https://api-sandbox.koywe.com/api/v1/auth/sign-in
  type: http-bearer
slug: koywe-authentication
source_filename: koywe-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.koywe.com/en/getting-started/credentials
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.koywe.com/en/getting-started/credentials\nsources:\n- https://docs.koywe.com/en/getting-started/credentials\n- https://docs.koywe.com/en/getting-started/onboarding-kyb\n- https://docs.koywe.com/en/getting-started/organization-setup\n- https://docs.koywe.com/en/getting-started/quickstart\ndescription: Koywe uses a token‑based authentication flow. Clients obtain a JWT by POSTing their apiKey and secret to the sign‑in endpoint and\n  then send the token in the Authorization header as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Once you have received the token, include it in the Authorization header of all subsequent API requests:'\n  location: header\n  header: Authorization\n  token_url: https://api-sandbox.koywe.com/api/v1/auth/sign-in\n  how_to_obtain: POST to the authentication endpoint with JSON body containing \"apiKey\" and \"secret\"\
  .\ndocs: https://docs.koywe.com/en/getting-started/credentials\n"
source_yaml_url: https://artifacts.apis.io/koywe/authentication/koywe-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Payments
- Treasury
---
