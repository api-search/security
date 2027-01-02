---
anonymous_access: false
api_key_in: []
api_specs:
- filename: first-openapi-generated.yml
  format: yaml
  label: FIRST Delivery API
  slug: first-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/first/openapi/_ae-authored/first-openapi-generated.yml
auth_types: []
description: Authentication schemes for First Delivery API v3
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FIRST Delivery Authentication
name_suffix: Authentication
oauth_flows: []
overview: FIRST Delivery declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FIRST Delivery
provider_slug: first
scheme_count: 1
schemes:
- evidence: 'API v3 keys start with `f1rst_k1_`. Send the key in every request: Authorization: Bearer f1rst_k1_…'
  header: Authorization
  how_to_obtain: Create keys in Dispatch under Settings → Developers → API Access.
  location: header
  name: API Key
  type: apiKey
slug: first-authentication
source_filename: first-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.firstdelivery.com/llms-auth.txt
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.firstdelivery.com/llms-auth.txt\nsources:\n- https://developer.firstdelivery.com/llms-auth.txt\n- https://developer.firstdelivery.com/auth-errors/\n- https://developer.firstdelivery.com/reference/generated/driver-app/auth-login/post-send-verification-code/\n- https://developer.firstdelivery.com/reference/generated/driver-app/auth-login/post-login-phone-pin/\ndescription: Authentication schemes for First Delivery API v3\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'API v3 keys start with `f1rst_k1_`. Send the key in every request: Authorization: Bearer f1rst_k1_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in Dispatch under Settings → Developers → API Access.\ndocs: https://developer.firstdelivery.com/llms-auth.txt\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/first/authentication/first-authentication.yml
summary_line: 1 scheme
tags:
- Delivery
- Software
- Restaurant
- Logistics
- Software-as-a-Service
---
