---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eklekta-net-openapi.yml
  format: yaml
  label: VendorCheck API
  slug: vendorcheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eklekta-net/openapi/eklekta-net-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Eklekta VendorCheck Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eklekta VendorCheck secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Eklekta VendorCheck
provider_slug: eklekta-net
scheme_count: 1
schemes:
- description: API key from https://vendorcheck.eklekta.net/get-key/
  name: bearer
  scheme: bearer
  sources:
  - openapi/eklekta-net-openapi.yml
  type: http
slug: eklekta-net-authentication
source_filename: eklekta-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/eklekta-net-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key from https://vendorcheck.eklekta.net/get-key/\n  sources:\n  - openapi/eklekta-net-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/eklekta-net/authentication/eklekta-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Vendor Verification
- Tax ID
- KYB
- Compliance
- MCP
- Webhook
---
