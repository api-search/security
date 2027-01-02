---
anonymous_access: false
api_key_in: []
api_specs:
- filename: revampverify-io-remake-api-openapi.yml
  format: yaml
  label: RevampVerify.io Remake API
  slug: revampverify-io-remake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-remake-api-openapi.yml
- filename: revampverify-io-scan-api-openapi.yml
  format: yaml
  label: RevampVerify.io Scan API
  slug: revampverify-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-scan-api-openapi.yml
- filename: revampverify-io-verify-api-openapi.yml
  format: yaml
  label: RevampVerify.io Verify API
  slug: revampverify-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-verify-api-openapi.yml
- filename: revampverify-io-x402-api-openapi.yml
  format: yaml
  label: RevampVerify.io X402 API
  slug: revampverify-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-x402-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RevampVerify.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: RevampVerify.io secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RevampVerify.io
provider_slug: revampverify-io
scheme_count: 1
schemes:
- description: Pack key in the form rvp_<48 hex characters>, received when a pack is bought.
  name: packKey
  scheme: bearer
  sources:
  - openapi/revampverify-io-openapi.yml
  type: http
slug: revampverify-io-authentication
source_filename: revampverify-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/revampverify-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: packKey\n  type: http\n  scheme: bearer\n  description: Pack key in the form rvp_<48 hex characters>, received when a pack is bought.\n  sources:\n  - openapi/revampverify-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/revampverify-io/authentication/revampverify-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security
- WebApp
- Verification
- Compliance
---
