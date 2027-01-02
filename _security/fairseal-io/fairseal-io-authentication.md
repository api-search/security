---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fairseal-io-anchoring-api-openapi.yml
  format: yaml
  label: FairSeal Anchoring API
  slug: fairseal-io-anchoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-anchoring-api-openapi.yml
- filename: fairseal-io-data-safety-api-openapi.yml
  format: yaml
  label: FairSeal Data Safety API
  slug: fairseal-io-data-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-data-safety-api-openapi.yml
- filename: fairseal-io-discovery-api-openapi.yml
  format: yaml
  label: FairSeal Discovery API
  slug: fairseal-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-discovery-api-openapi.yml
- filename: fairseal-io-entropy-api-openapi.yml
  format: yaml
  label: FairSeal Entropy API
  slug: fairseal-io-entropy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-entropy-api-openapi.yml
- filename: fairseal-io-games-api-openapi.yml
  format: yaml
  label: FairSeal Games API
  slug: fairseal-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-games-api-openapi.yml
- filename: fairseal-io-randomness-api-openapi.yml
  format: yaml
  label: FairSeal Randomness API
  slug: fairseal-io-randomness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-randomness-api-openapi.yml
- filename: fairseal-io-system-api-openapi.yml
  format: yaml
  label: FairSeal System API
  slug: fairseal-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-system-api-openapi.yml
- filename: fairseal-io-verification-api-openapi.yml
  format: yaml
  label: FairSeal Verification API
  slug: fairseal-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-verification-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FairSeal Authentication
name_suffix: Authentication
oauth_flows: []
overview: FairSeal secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FairSeal
provider_slug: fairseal-io
scheme_count: 2
schemes:
- description: x402 micropayment protocol. Provide a signed USDC payment on Base network. See https://x402.org for client libraries.
  host: https://x402.fairseal.io
  in: header
  name: x402
  parameter: X-Payment
  sources:
  - openapi/fairseal-io-x402-openapi.yml
  type: apiKey
- description: 'FAIRSEAL_API_KEY "Sent as Authorization: Bearer header". Notary keys are prefixed fsn_ and anchor keys anck_; they are separate. Key-gated endpoints (entropy, rng/generate, stats, anchor): no public self-serve signup yet -- request early access: hello@fairseal.io'
  host: https://api.fairseal.io
  name: bearer-api-key
  scheme: bearer
  sources:
  - https://fairseal.io/llms.txt
  - https://github.com/fairseal-io/fairseal/blob/main/packages/mcp-server/README.md
  type: http
slug: fairseal-io-authentication
source_filename: fairseal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://fairseal.io/llms.txt (Authentication; Notarize) + https://github.com/fairseal-io/fairseal/blob/main/packages/mcp-server/README.md\ndocs: https://fairseal.io/docs/notarize\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: x402\n  type: apiKey\n  in: header\n  parameter: X-Payment\n  description: x402 micropayment protocol. Provide a signed USDC payment on Base network. See https://x402.org for client libraries.\n  sources:\n  - openapi/fairseal-io-x402-openapi.yml\n  host: https://x402.fairseal.io\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  description: 'FAIRSEAL_API_KEY \"Sent as Authorization: Bearer header\". Notary keys are prefixed fsn_ and anchor keys anck_; they are separate. Key-gated endpoints (entropy, rng/generate, stats, anchor): no public self-serve signup yet -- request early access: hello@fairseal.io'\n  host: https://api.fairseal.io\n  sources:\n  -\
  \ https://fairseal.io/llms.txt\n  - https://github.com/fairseal-io/fairseal/blob/main/packages/mcp-server/README.md\nnote: 'The published api.fairseal.io OpenAPI declares no securitySchemes although several of its operations are key-gated per the docs. A 401 means wrong host: key-auth -> api.fairseal.io; x402 -> x402.fairseal.io.'\n"
source_yaml_url: https://artifacts.apis.io/fairseal-io/authentication/fairseal-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Cryptography
- Randomness
- Provably Fair
- AI Agents
- Notarization
- Blockchain
- x402
- Gaming
- Verification
---
