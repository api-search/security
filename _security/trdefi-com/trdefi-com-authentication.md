---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: trdefi-com-badges-api-openapi.yml
  format: yaml
  label: TRDEFI Badges API
  slug: trdefi-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-badges-api-openapi.yml
- filename: trdefi-com-catalogue-api-openapi.yml
  format: yaml
  label: TRDEFI Catalogue API
  slug: trdefi-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-catalogue-api-openapi.yml
- filename: trdefi-com-demo-api-openapi.yml
  format: yaml
  label: TRDEFI Demo API
  slug: trdefi-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-demo-api-openapi.yml
- filename: trdefi-com-fusion-api-openapi.yml
  format: yaml
  label: TRDEFI Fusion API
  slug: trdefi-com-fusion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-fusion-api-openapi.yml
- filename: trdefi-com-positions-api-openapi.yml
  format: yaml
  label: TRDEFI Positions API
  slug: trdefi-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-positions-api-openapi.yml
- filename: trdefi-com-quotes-api-openapi.yml
  format: yaml
  label: TRDEFI Quotes API
  slug: trdefi-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trdefi-com/openapi/trdefi-com-quotes-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: TRDEFI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TRDEFI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TRDEFI
provider_slug: trdefi-com
scheme_count: 2
schemes:
- description: 'Pay per request instead of holding a key: retry with the base64 x402 payment payload. `PAYMENT-SIGNATURE` is the x402 v2 header; the deprecated v1 `X-PAYMENT` is still accepted. With no credential at all, the prepare endpoints answer a **402** carrying the payment terms in the `PAYMENT-REQUIRED` header and a `bazaar` discovery extension. A settled call returns its receipt in the `PAYMENT-RESPONSE`'
  in: header
  name: x402
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/trdefi-com-openapi.json
  type: apiKey
- bearerFormat: trd_live_<keyId>_<secret>
  description: An API key issued after review. Held **server-side only** — a key in client-side code is treated as compromised. It can prepare unsigned transactions and read the positions it prepared. It can never sign, broadcast or move value. Request one at https://yield.trdefi.com/docs/api#access
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/trdefi-com-openapi.json
  type: http
slug: trdefi-com-authentication
source_filename: trdefi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trdefi-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: 'Pay per request instead of holding a key: retry with the base64 x402 payment\n    payload. `PAYMENT-SIGNATURE` is the x402 v2 header; the deprecated v1 `X-PAYMENT` is still\n    accepted. With no credential at all, the prepare endpoints answer a **402** carrying the\n    payment terms in the `PAYMENT-REQUIRED` header and a `bazaar` discovery extension. A settled\n    call returns its receipt in the `PAYMENT-RESPONSE`'\n  sources:\n  - openapi/trdefi-com-openapi.json\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: trd_live_<keyId>_<secret>\n  description: An API key issued after review. Held **server-side only** — a key in client-side\n    code is treated as compromised. It can prepare unsigned transactions\
  \ and read the positions\n    it prepared. It can never sign, broadcast or move value. Request one at https://yield.trdefi.com/docs/api#access\n  sources:\n  - openapi/trdefi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trdefi-com/authentication/trdefi-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Non-Custodial Wallet
- Multi-Chain
---
