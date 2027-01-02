---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proofledger-io-proofs-api-openapi.yml
  format: yaml
  label: ProofLedger Proofs API
  slug: proofledger-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-proofs-api-openapi.yml
- filename: proofledger-io-verification-api-openapi.yml
  format: yaml
  label: ProofLedger Verification API
  slug: proofledger-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-verification-api-openapi.yml
- filename: proofledger-io-webhooks-api-openapi.yml
  format: yaml
  label: ProofLedger Webhooks API
  slug: proofledger-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proofledger-io/openapi/proofledger-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ProofLedger Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProofLedger secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ProofLedger
provider_slug: proofledger-io
scheme_count: 1
schemes:
- bearerFormat: ProofLedger API key (sk_...)
  description: 'Send your API key as a Bearer token. Keys are issued per-user from Account > API Keys on any plan, including Free (Free 100 API proofs a month; Developer 1,000 and Platform 10,000, then $0.01 per proof). Format: `Authorization: Bearer sk_<8-hex>_<remainder>`. Keys are shown once at creation; store them securely.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/proofledger-io-openapi.yml
  type: http
slug: proofledger-io-authentication
source_filename: proofledger-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/proofledger-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ProofLedger API key (sk_...)\n  description: 'Send your API key as a Bearer token. Keys are issued per-user from Account >\n    API Keys on any plan, including Free (Free 100 API proofs a month; Developer 1,000 and Platform\n    10,000, then $0.01 per proof). Format: `Authorization: Bearer sk_<8-hex>_<remainder>`. Keys\n    are shown once at creation; store them securely.'\n  sources:\n  - openapi/proofledger-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/proofledger-io/authentication/proofledger-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Proof of Existence
- Timestamping
- Blockchain
- Polygon
- Hashing
- Digital Evidence
- Webhook
- MCP
- Agent Run Receipts
---
