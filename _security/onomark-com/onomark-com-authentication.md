---
anonymous_access: false
api_key_in: []
api_specs:
- filename: onomark-com-bundles-api-openapi.yml
  format: yaml
  label: ONOMARK Bundles API
  slug: onomark-com-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-bundles-api-openapi.yml
- filename: onomark-com-companies-api-openapi.yml
  format: yaml
  label: ONOMARK Companies API
  slug: onomark-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-companies-api-openapi.yml
- filename: onomark-com-compliance-api-openapi.yml
  format: yaml
  label: ONOMARK Compliance API
  slug: onomark-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-compliance-api-openapi.yml
- filename: onomark-com-procurement-api-openapi.yml
  format: yaml
  label: ONOMARK Procurement API
  slug: onomark-com-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-procurement-api-openapi.yml
- filename: onomark-com-trademarks-api-openapi.yml
  format: yaml
  label: ONOMARK Trademarks API
  slug: onomark-com-trademarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-trademarks-api-openapi.yml
- filename: onomark-com-validation-api-openapi.yml
  format: yaml
  label: ONOMARK Validation API
  slug: onomark-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onomark-com/openapi/onomark-com-validation-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ONOMARK Authentication
name_suffix: Authentication
oauth_flows: []
overview: ONOMARK declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ONOMARK
provider_slug: onomark-com
scheme_count: 1
schemes:
- description: 'Your ONOMARK API key, shown once when created in the developer panel. Keys start with `onmk_`.

    '
  evidence: 'Declared in openapi.yaml as a single `securitySchemes.ApiKeyAuth` (type: apiKey, in: header, name: x-api-key) and referenced by the top-level `security` array, i.e. applied to every operation. Confirmed verbatim in https://onomark.com/llms-full.txt: "All endpoints are POST with a JSON body and this header: x-api-key: onmk_..."

    '
  header: x-api-key
  in: header
  key_prefix: onmk_
  name: ApiKeyAuth
  scope: global
  type: apiKey
  where_obtained: https://onomark.com/developers/panel/
slug: onomark-com-authentication
source_filename: onomark-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://onomark.com/llms-full.txt\ndocs: https://onomark.com/developers/\nnotes: >\n  Single authentication method: an API key sent in the `x-api-key` request\n  header. The OpenAPI contract declares a single `apiKey` security scheme\n  named `ApiKeyAuth` applied globally to every operation. Keys are created\n  in the developer panel (https://onomark.com/developers/panel/), shown once\n  on creation, and start with the `onmk_` prefix. 25 free trial credits are\n  granted on signup (valid 15 days, no card). No OAuth, OIDC, HTTP Basic,\n  mTLS or signature-based scheme is published.\nschemes:\n  - type: apiKey\n    name: ApiKeyAuth\n    in: header\n    header: x-api-key\n    key_prefix: onmk_\n    description: >\n      Your ONOMARK API key, shown once when created in the developer\n      panel. Keys start with `onmk_`.\n    where_obtained: https://onomark.com/developers/panel/\n    scope: global\n    evidence: >\n      Declared\
  \ in openapi.yaml as a single `securitySchemes.ApiKeyAuth`\n      (type: apiKey, in: header, name: x-api-key) and referenced by the\n      top-level `security` array, i.e. applied to every operation.\n      Confirmed verbatim in https://onomark.com/llms-full.txt:\n      \"All endpoints are POST with a JSON body and this header:\n      x-api-key: onmk_...\"\n"
source_yaml_url: https://artifacts.apis.io/onomark-com/authentication/onomark-com-authentication.yml
summary_line: 1 scheme
tags:
- Trademarks
- Brand Protection
- VAT Validation
- IBAN Validation
- Email Verification
- Name Check
- VIES
- Europe
---
