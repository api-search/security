---
anonymous_access: false
api_key_in: []
api_specs:
- filename: saka-run-account-api-openapi.yml
  format: yaml
  label: saka-run Account API
  slug: saka-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-account-api-openapi.yml
- filename: saka-run-data-api-openapi.yml
  format: yaml
  label: saka-run Data API
  slug: saka-run-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-data-api-openapi.yml
- filename: saka-run-sandbox-api-openapi.yml
  format: yaml
  label: saka-run Sandbox API
  slug: saka-run-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-sandbox-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: saka-run Authentication
name_suffix: Authentication
oauth_flows: []
overview: saka-run declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: saka-run
provider_slug: saka-run
scheme_count: 1
schemes:
- description: OAuth 2.0 Authorization Code flow with PKCE as described in the authentication guide.
  flow: authorizationCode
  pkce: true
  scopes: []
  type: oauth2
slug: saka-run-authentication
source_filename: saka-run-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: searched\nsource: https://saka.run/docs/auth.md\nschemes:\n  - type: oauth2\n    flow: authorizationCode\n    pkce: true\n    description: \"OAuth 2.0 Authorization Code flow with PKCE as described in the authentication guide.\"\n    scopes: []\n"
source_yaml_url: https://artifacts.apis.io/saka-run/authentication/saka-run-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data
- Prospecting
- Marketing
- Software-as-a-Service
---
