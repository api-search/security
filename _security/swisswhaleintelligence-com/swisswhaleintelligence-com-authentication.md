---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swisswhaleintelligence-com-btc-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence BTC API
  slug: swisswhaleintelligence-com-btc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-btc-api-openapi.yml
- filename: swisswhaleintelligence-com-cross-chain-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Cross Chain API
  slug: swisswhaleintelligence-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-cross-chain-api-openapi.yml
- filename: swisswhaleintelligence-com-eth-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence ETH API
  slug: swisswhaleintelligence-com-eth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-eth-api-openapi.yml
- filename: swisswhaleintelligence-com-gold-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Gold API
  slug: swisswhaleintelligence-com-gold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-gold-api-openapi.yml
- filename: swisswhaleintelligence-com-meta-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence Meta API
  slug: swisswhaleintelligence-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-meta-api-openapi.yml
- filename: swisswhaleintelligence-com-sol-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence SOL API
  slug: swisswhaleintelligence-com-sol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-sol-api-openapi.yml
- filename: swisswhaleintelligence-com-usdt-api-openapi.yml
  format: yaml
  label: Swiss Whale Intelligence USDT API
  slug: swisswhaleintelligence-com-usdt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisswhaleintelligence-com/openapi/swisswhaleintelligence-com-usdt-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Swiss Whale Intelligence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swiss Whale Intelligence secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Swiss Whale Intelligence
provider_slug: swisswhaleintelligence-com
scheme_count: 1
schemes:
- bearerFormat: swi_live_<keyid>_<secret>
  description: Bearer token created on dashboard /api-access page. Optional HMAC signing via X-Signature + X-Timestamp headers (replay window 5 min).
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/swisswhaleintelligence-com-openapi.json
  type: http
slug: swisswhaleintelligence-com-authentication
source_filename: swisswhaleintelligence-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/swisswhaleintelligence-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: swi_live_<keyid>_<secret>\n  description: Bearer token created on dashboard /api-access page. Optional HMAC signing via\n    X-Signature + X-Timestamp headers (replay window 5 min).\n  sources:\n  - openapi/swisswhaleintelligence-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/swisswhaleintelligence-com/authentication/swisswhaleintelligence-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cryptocurrency
- Analytics
- Onchain
- Dashboards
---
