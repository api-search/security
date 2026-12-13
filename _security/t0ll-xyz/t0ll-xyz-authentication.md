---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: t0ll-xyz-account-api-openapi.yml
  format: yaml
  label: Toll Account API
  slug: t0ll-xyz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-account-api-openapi.yml
- filename: t0ll-xyz-agent-api-openapi.yml
  format: yaml
  label: Toll Agent API
  slug: t0ll-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-agent-api-openapi.yml
- filename: t0ll-xyz-agent-privacy-api-openapi.yml
  format: yaml
  label: Toll Agent Privacy API
  slug: t0ll-xyz-agent-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-agent-privacy-api-openapi.yml
- filename: t0ll-xyz-approvals-api-openapi.yml
  format: yaml
  label: Toll Approvals API
  slug: t0ll-xyz-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-approvals-api-openapi.yml
- filename: t0ll-xyz-ask-api-openapi.yml
  format: yaml
  label: Toll Ask API
  slug: t0ll-xyz-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-ask-api-openapi.yml
- filename: t0ll-xyz-blocklist-api-openapi.yml
  format: yaml
  label: Toll Blocklist API
  slug: t0ll-xyz-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-blocklist-api-openapi.yml
- filename: t0ll-xyz-check-api-openapi.yml
  format: yaml
  label: Toll Check API
  slug: t0ll-xyz-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-check-api-openapi.yml
- filename: t0ll-xyz-deployer-api-openapi.yml
  format: yaml
  label: Toll Deployer API
  slug: t0ll-xyz-deployer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-deployer-api-openapi.yml
- filename: t0ll-xyz-hook-api-openapi.yml
  format: yaml
  label: Toll Hook API
  slug: t0ll-xyz-hook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-hook-api-openapi.yml
- filename: t0ll-xyz-markets-api-openapi.yml
  format: yaml
  label: Toll Markets API
  slug: t0ll-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-markets-api-openapi.yml
- filename: t0ll-xyz-presign-api-openapi.yml
  format: yaml
  label: Toll Presign API
  slug: t0ll-xyz-presign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-presign-api-openapi.yml
- filename: t0ll-xyz-privacy-api-openapi.yml
  format: yaml
  label: Toll Privacy API
  slug: t0ll-xyz-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-privacy-api-openapi.yml
- filename: t0ll-xyz-product-api-openapi.yml
  format: yaml
  label: Toll Product API
  slug: t0ll-xyz-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-product-api-openapi.yml
- filename: t0ll-xyz-record-api-openapi.yml
  format: yaml
  label: Toll Record API
  slug: t0ll-xyz-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-record-api-openapi.yml
- filename: t0ll-xyz-revenue-api-openapi.yml
  format: yaml
  label: Toll Revenue API
  slug: t0ll-xyz-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-revenue-api-openapi.yml
- filename: t0ll-xyz-rules-api-openapi.yml
  format: yaml
  label: Toll Rules API
  slug: t0ll-xyz-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-rules-api-openapi.yml
- filename: t0ll-xyz-tx-api-openapi.yml
  format: yaml
  label: Toll Tx API
  slug: t0ll-xyz-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-tx-api-openapi.yml
- filename: t0ll-xyz-watch-api-openapi.yml
  format: yaml
  label: Toll Watch API
  slug: t0ll-xyz-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-watch-api-openapi.yml
- filename: t0ll-xyz-x402-api-openapi.yml
  format: yaml
  label: Toll X402 API
  slug: t0ll-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/t0ll-xyz/openapi/t0ll-xyz-x402-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Toll Authentication
name_suffix: Authentication
oauth_flows: []
overview: Toll secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Toll
provider_slug: t0ll-xyz
scheme_count: 2
schemes:
- description: A Toll key from https://t0ll.xyz/toll#keys.
  in: header
  name: TollPass
  parameter: x-toll-pass
  sources:
  - openapi/t0ll-xyz-openapi.json
  type: apiKey
- description: 'The same Toll key as Authorization: Bearer <key>.'
  name: TollBearer
  scheme: bearer
  sources:
  - openapi/t0ll-xyz-openapi.json
  type: http
slug: t0ll-xyz-authentication
source_filename: t0ll-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/t0ll-xyz-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: TollPass\n  type: apiKey\n  in: header\n  parameter: x-toll-pass\n  description: A Toll key from https://t0ll.xyz/toll#keys.\n  sources:\n  - openapi/t0ll-xyz-openapi.json\n- name: TollBearer\n  type: http\n  scheme: bearer\n  description: 'The same Toll key as Authorization: Bearer <key>.'\n  sources:\n  - openapi/t0ll-xyz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/t0ll-xyz/authentication/t0ll-xyz-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Finance
- Blockchain
- Artificial Intelligence
- Safety
- AI Agents
---
