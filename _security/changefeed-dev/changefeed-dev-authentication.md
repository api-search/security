---
anonymous_access: true
api_key_in: []
api_specs:
- filename: changefeed-dev-contract-check-api-openapi.yml
  format: yaml
  label: API Change Feed Contract Check API
  slug: changefeed-dev-contract-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-contract-check-api-openapi.yml
- filename: changefeed-dev-explain-api-openapi.yml
  format: yaml
  label: API Change Feed Explain API
  slug: changefeed-dev-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-explain-api-openapi.yml
- filename: changefeed-dev-preview-api-openapi.yml
  format: yaml
  label: API Change Feed Preview API
  slug: changefeed-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-preview-api-openapi.yml
- filename: changefeed-dev-protocols-api-openapi.yml
  format: yaml
  label: API Change Feed Protocols API
  slug: changefeed-dev-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-protocols-api-openapi.yml
- filename: changefeed-dev-safety-audit-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Audit API
  slug: changefeed-dev-safety-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-audit-api-openapi.yml
- filename: changefeed-dev-safety-check-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Check API
  slug: changefeed-dev-safety-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-check-api-openapi.yml
- filename: changefeed-dev-safety-quick-api-openapi.yml
  format: yaml
  label: API Change Feed Safety Quick API
  slug: changefeed-dev-safety-quick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-safety-quick-api-openapi.yml
- filename: changefeed-dev-sources-api-openapi.yml
  format: yaml
  label: API Change Feed Sources API
  slug: changefeed-dev-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-sources-api-openapi.yml
- filename: changefeed-dev-tx-status-api-openapi.yml
  format: yaml
  label: API Change Feed Tx Status API
  slug: changefeed-dev-tx-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-tx-status-api-openapi.yml
- filename: changefeed-dev-upgrade-check-api-openapi.yml
  format: yaml
  label: API Change Feed Upgrade Check API
  slug: changefeed-dev-upgrade-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-upgrade-check-api-openapi.yml
- filename: changefeed-dev-changes-api-openapi.yml
  format: yaml
  label: API Change Feed Changes API
  slug: changefeed-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-changes-api-openapi.yml
- filename: changefeed-dev-digest-api-openapi.yml
  format: yaml
  label: API Change Feed Digest API
  slug: changefeed-dev-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-digest-api-openapi.yml
- filename: changefeed-dev-quick-check-api-openapi.yml
  format: yaml
  label: API Change Feed Quick Check API
  slug: changefeed-dev-quick-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/changefeed-dev/openapi/changefeed-dev-quick-check-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: API Change Feed Authentication
name_suffix: Authentication
oauth_flows: []
overview: API Change Feed declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: API Change Feed
provider_slug: changefeed-dev
scheme_count: 4
schemes:
- description: Paid routes answer HTTP 402 with x402 payment terms; any x402 client pays in USDC on Base and retries automatically. No account or API key.
  facilitator: coinbase (per /.well-known/x402.json)
  name: x402
  network: base
  type: payment
- description: 'Send its key as Authorization: Bearer cfk_... (or X-API-Key) on HTTP or MCP requests and paid routes and tools answer without a payment.'
  key_prefix: cfk_
  name: Developer plan key
  scheme: bearer
  type: http
- description: Alternative header for the same plan key.
  header: X-API-Key
  in: header
  name: X-API-Key
  type: apiKey
- description: Free routes (quick-check, safety-quick, sources, preview) need no credential.
  name: anonymous
  type: none
slug: changefeed-dev-authentication
source_filename: changefeed-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://changefeed.dev/llms.txt\ndocs: https://changefeed.dev/llms.txt\nschemes:\n- name: x402\n  type: payment\n  description: Paid routes answer HTTP 402 with x402 payment terms; any x402 client pays in USDC on Base and retries automatically. No account or API key.\n  network: base\n  facilitator: coinbase (per /.well-known/x402.json)\n- name: Developer plan key\n  type: http\n  scheme: bearer\n  description: 'Send its key as Authorization: Bearer cfk_... (or X-API-Key) on HTTP or MCP requests and paid routes and tools answer without a payment.'\n  key_prefix: cfk_\n- name: X-API-Key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: Alternative header for the same plan key.\n- name: anonymous\n  type: none\n  description: Free routes (quick-check, safety-quick, sources, preview) need no credential.\nsummary: The OpenAPI declares no securitySchemes; authentication is documented in llms.txt. MCP discovery (initialize,\
  \ tools/list) is anonymous.\n"
source_yaml_url: https://artifacts.apis.io/changefeed-dev/authentication/changefeed-dev-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Change Management
- Breaking Changes
- Deprecation
- Software Supply Chain
- Security
- AI Agents
- MCP
- x402
- Developer Tools
- Blockchain
---
