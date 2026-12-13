---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: taifoon-io-bridge-api-openapi.yml
  format: yaml
  label: Taifoon Bridge API
  slug: taifoon-io-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-bridge-api-openapi.yml
- filename: taifoon-io-chain-api-openapi.yml
  format: yaml
  label: Taifoon Chain API
  slug: taifoon-io-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-chain-api-openapi.yml
- filename: taifoon-io-commerce-api-openapi.yml
  format: yaml
  label: Taifoon Commerce API
  slug: taifoon-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-commerce-api-openapi.yml
- filename: taifoon-io-exchange-api-openapi.yml
  format: yaml
  label: Taifoon Exchange API
  slug: taifoon-io-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-exchange-api-openapi.yml
- filename: taifoon-io-intel-api-openapi.yml
  format: yaml
  label: Taifoon Intel API
  slug: taifoon-io-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-intel-api-openapi.yml
- filename: taifoon-io-jev-api-openapi.yml
  format: yaml
  label: Taifoon Jev API
  slug: taifoon-io-jev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-jev-api-openapi.yml
- filename: taifoon-io-network-api-openapi.yml
  format: yaml
  label: Taifoon Network API
  slug: taifoon-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-network-api-openapi.yml
- filename: taifoon-io-pipe-api-openapi.yml
  format: yaml
  label: Taifoon Pipe API
  slug: taifoon-io-pipe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-pipe-api-openapi.yml
- filename: taifoon-io-proofs-api-openapi.yml
  format: yaml
  label: Taifoon Proofs API
  slug: taifoon-io-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proofs-api-openapi.yml
- filename: taifoon-io-root-api-openapi.yml
  format: yaml
  label: Taifoon Root API
  slug: taifoon-io-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-root-api-openapi.yml
- filename: taifoon-io-routes-api-openapi.yml
  format: yaml
  label: Taifoon Routes API
  slug: taifoon-io-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-routes-api-openapi.yml
- filename: taifoon-io-streams-api-openapi.yml
  format: yaml
  label: Taifoon Streams API
  slug: taifoon-io-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-streams-api-openapi.yml
- filename: taifoon-io-x402-api-openapi.yml
  format: yaml
  label: Taifoon X402 API
  slug: taifoon-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-x402-api-openapi.yml
- filename: taifoon-io-agents-api-openapi.yml
  format: yaml
  label: Taifoon Agents API
  slug: taifoon-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-agents-api-openapi.yml
- filename: taifoon-io-proof-api-openapi.yml
  format: yaml
  label: Taifoon Proof API
  slug: taifoon-io-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taifoon-io/openapi/taifoon-io-proof-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Taifoon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taifoon secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Taifoon
provider_slug: taifoon-io
scheme_count: 2
schemes:
- description: A relayer key (tfr_…), minted by the operator. GET /v1/relayer/whoami tests one and lists what it may call.
  in: header
  name: RelayerKey
  parameter: X-API-Key
  sources:
  - openapi/taifoon-io-coordination-openapi.yml
  type: apiKey
- description: The operator’s token, for the few writes nobody else may make (POST judge/study, onboarding/refresh?force=1).
  in: header
  name: OperatorToken
  parameter: x-operator-token
  sources:
  - openapi/taifoon-io-coordination-openapi.yml
  type: apiKey
slug: taifoon-io-authentication
source_filename: taifoon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://www.taifoon.io/docs/api\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: RelayerKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: A relayer key (tfr_…), minted by the operator. GET /v1/relayer/whoami\n    tests one and lists what it may call.\n  sources:\n  - openapi/taifoon-io-coordination-openapi.yml\n- name: OperatorToken\n  type: apiKey\n  in: header\n  parameter: x-operator-token\n  description: The operator’s token, for the few writes nobody else may make (POST\n    judge/study, onboarding/refresh?force=1).\n  sources:\n  - openapi/taifoon-io-coordination-openapi.yml\ndocs: https://www.taifoon.io/docs/api\nderived_from: openapi/taifoon-io-coordination-openapi.yml\nnotes: 'Reads answer without a key. A few writes and the metered gateway take a key\n  in the X-API-Key header (llms.txt: \"Send the key as X-API-Key (or Authorization:\n  Bearer)\"). A free key (tfr_free_…)\
  \ is minted by POST /v1/register with no body,\n  payment or signature, at most 3 a day per caller IP; the answer carries the key\n  once plus the tenant''s live and sandbox keys. Keys can be scoped (products, chains,\n  origins, addresses), capped per day/month, rate-capped and given an end date, and\n  rolled with a grace period up to 168 hours (https://www.taifoon.io/docs/guides/buy).\n  x402 priced routes can be paid per call without a key.'\nkey_management:\n  docs: https://www.taifoon.io/docs/guides/buy\n  prefix: tfr_\n  rotation: 'POST /v1/tenant/keys {action: roll, env, grace_hours} (up to 168)'\n"
source_yaml_url: https://artifacts.apis.io/taifoon-io/authentication/taifoon-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- AI Agents
- Agent Coordination
- Blockchain
- Escrow
- MCP
- A2A
- Web3
---
