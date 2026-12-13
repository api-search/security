---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clerkfield-com-account-api-openapi.yml
  format: yaml
  label: Clerkfield Account API
  slug: clerkfield-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-account-api-openapi.yml
- filename: clerkfield-com-business-verification-api-openapi.yml
  format: yaml
  label: Clerkfield Business verification API
  slug: clerkfield-com-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-business-verification-api-openapi.yml
- filename: clerkfield-com-coverage-api-openapi.yml
  format: yaml
  label: Clerkfield Coverage API
  slug: clerkfield-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-coverage-api-openapi.yml
- filename: clerkfield-com-ucc-liens-api-openapi.yml
  format: yaml
  label: Clerkfield UCC liens API
  slug: clerkfield-com-ucc-liens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-ucc-liens-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Clerkfield Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clerkfield secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Clerkfield
provider_slug: clerkfield-com
scheme_count: 1
schemes:
- description: 'API key from your Clerkfield profile (Authorization: Bearer <key>).'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/clerkfield-com-openapi.json
  type: http
slug: clerkfield-com-authentication
source_filename: clerkfield-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/clerkfield-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from your Clerkfield profile (Authorization: Bearer <key>).'\n  sources:\n  - openapi/clerkfield-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/clerkfield-com/authentication/clerkfield-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Business Verification
- UCC lien search
- MCA funding
- Compliance
- Underwriting
- State Records
- KYB
- MCP
---
