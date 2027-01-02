---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adamftdverify-com-openapi-generated.yml
  format: yaml
  label: ADAMftd Verify API
  slug: adamftd-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adamftdverify-com/openapi/_ae-authored/adamftdverify-com-openapi-generated.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ADAMftd Verify Authentication
name_suffix: Authentication
oauth_flows: []
overview: ADAMftd Verify secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ADAMftd Verify
provider_slug: adamftdverify-com
scheme_count: 2
schemes:
- evidence: https://adamftdverify.com/en/api/sanctions
  header: X-API-KEY
  in: header
  name: apiKey
  type: apiKey
- evidence: https://adamftdverify.com/en/documentation
  name: bearer
  note: Appears only in the generic Quick Start example on the documentation page.
  scheme: bearer
  type: http
slug: adamftdverify-com-authentication
source_filename: adamftdverify-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://adamftdverify.com/en/documentation\ndocs: https://adamftdverify.com/en/documentation\nsummary: >-\n  Every documented request example sends the key in an X-API-KEY header (ADAMFTD_API_KEY placeholder); keys are issued after an access application is approved. The documentation page also shows one illustrative POST /v1/verify example using \"Authorization: Bearer YOUR_KEY\" and states \"All endpoints require authentication via API key in the Authorization header\", which conflicts with the per-API examples.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-KEY\n  evidence: https://adamftdverify.com/en/api/sanctions\n- name: bearer\n  type: http\n  scheme: bearer\n  note: Appears only in the generic Quick Start example on the documentation page.\n  evidence: https://adamftdverify.com/en/documentation\nonboarding:\n  url: https://adamftdverify.com/en/apply\n  note: \"Application reviewed within 24-48\
  \ hours per the apply page; \\\"Start using APIs immediately upon approval\\\".\"\n"
source_yaml_url: https://artifacts.apis.io/adamftdverify-com/authentication/adamftdverify-com-authentication.yml
summary_line: apiKey/http · header X-API-KEY · 2 schemes
tags:
- Company
- Trade Compliance
- Sanctions Screening
- Tariffs
- HS Codes
- Customs
- Shipping
- Supply Chain
- Know Your Business
---
