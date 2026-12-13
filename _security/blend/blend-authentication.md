---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blend-openapi.yml
  format: yaml
  label: Blend API
  slug: blend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blend/openapi/blend-openapi.yml
auth_types: []
description: Blend API uses JWT bearer tokens obtained via a login endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Blend Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blend declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Blend
provider_slug: blend
scheme_count: 1
schemes:
- evidence: 'Send Authorization: Bearer {access_token} on every other request.'
  header: Authorization
  how_to_obtain: POST /api/v1/auth/login with your email and password returns an access_token (valid 60 minutes) and a refresh_token (valid 7 days).
  location: header
  name: Bearer
  type: http-bearer
slug: blend-authentication
source_filename: blend-authentication.yml
source_heading: Authentication Profile
source_url: https://byblend.com/auth
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://byblend.com/auth\nsources:\n- https://byblend.com/auth\n- https://docs.byblend.com/guides/authentication\ndescription: Blend API uses JWT bearer tokens obtained via a login endpoint.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send Authorization: Bearer {access_token} on every other request.'\n  location: header\n  header: Authorization\n  how_to_obtain: POST /api/v1/auth/login with your email and password returns an access_token (valid 60 minutes) and a refresh_token (valid 7\n    days).\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://byblend.com/auth\n"
source_yaml_url: https://artifacts.apis.io/blend/authentication/blend-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Pharmacy
- Healthcare
- Compounding
---
