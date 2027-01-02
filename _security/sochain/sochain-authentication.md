---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: sochain-account-api-openapi.yml
  format: yaml
  label: SoChain Account API
  slug: sochain-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-account-api-openapi.yml
- filename: sochain-addresses-api-openapi.yml
  format: yaml
  label: SoChain Addresses API
  slug: sochain-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-addresses-api-openapi.yml
- filename: sochain-blocks-api-openapi.yml
  format: yaml
  label: SoChain Blocks API
  slug: sochain-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-blocks-api-openapi.yml
- filename: sochain-buckets-api-openapi.yml
  format: yaml
  label: SoChain Buckets API
  slug: sochain-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-buckets-api-openapi.yml
- filename: sochain-charts-api-openapi.yml
  format: yaml
  label: SoChain Charts API
  slug: sochain-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-charts-api-openapi.yml
- filename: sochain-network-price-api-openapi.yml
  format: yaml
  label: SoChain Network & price API
  slug: sochain-network-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-network-price-api-openapi.yml
- filename: sochain-sochain-api-api-openapi.yml
  format: yaml
  label: SoChain SoChain API
  slug: sochain-sochain-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-sochain-api-api-openapi.yml
- filename: sochain-transactions-api-openapi.yml
  format: yaml
  label: SoChain Transactions API
  slug: sochain-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-transactions-api-openapi.yml
- filename: sochain-webhooks-api-openapi.yml
  format: yaml
  label: SoChain Webhooks API
  slug: sochain-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sochain/openapi/sochain-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SoChain Authentication
name_suffix: Authentication
oauth_flows: []
overview: SoChain secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SoChain
provider_slug: sochain
scheme_count: 2
schemes:
- description: Your key, from the dashboard.
  in: header
  name: ApiKey
  parameter: API-KEY
  sources:
  - openapi/sochain-openapi.yml
  type: apiKey
- description: Your key as a URL parameter, for lookups (GET) from tools that can't send a header, such as spreadsheets. Best a read-only key.
  in: query
  name: ApiKeyQuery
  parameter: api_key
  sources:
  - openapi/sochain-openapi.yml
  type: apiKey
slug: sochain-authentication
source_filename: sochain-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/sochain-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: API-KEY\n  description: Your key, from the dashboard.\n  sources:\n  - openapi/sochain-openapi.yml\n- name: ApiKeyQuery\n  type: apiKey\n  in: query\n  parameter: api_key\n  description: Your key as a URL parameter, for lookups (GET) from tools that can't send a header,\n    such as spreadsheets. Best a read-only key.\n  sources:\n  - openapi/sochain-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sochain/authentication/sochain-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Blockchain
- Bitcoin
- Cryptocurrency
- Blockchain Explorer
- Litecoin
- Dogecoin
- Zcash
- Webhook
- MCP
---
