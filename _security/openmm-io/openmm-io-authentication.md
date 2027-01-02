---
anonymous_access: true
api_key_in: []
api_specs:
- filename: openmm-io-account-api-openapi.yml
  format: yaml
  label: OpenMM Account API
  slug: openmm-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-account-api-openapi.yml
- filename: openmm-io-cardano-api-openapi.yml
  format: yaml
  label: OpenMM Cardano API
  slug: openmm-io-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-cardano-api-openapi.yml
- filename: openmm-io-health-api-openapi.yml
  format: yaml
  label: OpenMM Health API
  slug: openmm-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-health-api-openapi.yml
- filename: openmm-io-market-data-api-openapi.yml
  format: yaml
  label: OpenMM Market Data API
  slug: openmm-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-market-data-api-openapi.yml
- filename: openmm-io-orders-api-openapi.yml
  format: yaml
  label: OpenMM Orders API
  slug: openmm-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-orders-api-openapi.yml
- filename: openmm-io-price-api-openapi.yml
  format: yaml
  label: OpenMM Price API
  slug: openmm-io-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-price-api-openapi.yml
- filename: openmm-io-strategy-api-openapi.yml
  format: yaml
  label: OpenMM Strategy API
  slug: openmm-io-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-strategy-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenMM Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenMM declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: OpenMM
provider_slug: openmm-io
scheme_count: 3
schemes:
- description: '"The OpenMM API server uses environment-based authentication. API credentials are configured server-side, not passed in requests." The spec declares no securitySchemes; docs say "No special headers required for local use."'
  scope: REST API (self-hosted)
  type: none
- env_vars:
  - MEXC_API_KEY
  - MEXC_SECRET
  - GATEIO_API_KEY
  - GATEIO_SECRET_KEY
  - BITGET_API_KEY
  - BITGET_SECRET_KEY
  - BITGET_PASSPHRASE
  - KRAKEN_API_KEY
  - KRAKEN_SECRET_KEY
  scope: exchange access
  type: server-side exchange credentials
- description: Pay per tool call with USDC on Base; server returns 402 Payment Required with the price, the local `openmm serve` vault signs an EIP-3009 authorization.
  scope: hosted MCP server (mcp.openmm.io)
  source: https://raw.githubusercontent.com/QBT-Labs/openMM-MCP/main/README.md
  type: x402
slug: openmm-io-authentication
source_filename: openmm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: OpenMM authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.openmm.io/api-reference/authentication.md\ndocs: https://docs.openmm.io/api-reference/authentication\nschemes:\n- type: none\n  scope: REST API (self-hosted)\n  description: '\"The OpenMM API server uses environment-based authentication. API credentials are configured server-side,\n    not passed in requests.\" The spec declares no securitySchemes; docs say \"No special headers required for local use.\"'\n- type: server-side exchange credentials\n  scope: exchange access\n  env_vars:\n  - MEXC_API_KEY\n  - MEXC_SECRET\n  - GATEIO_API_KEY\n  - GATEIO_SECRET_KEY\n  - BITGET_API_KEY\n  - BITGET_SECRET_KEY\n  - BITGET_PASSPHRASE\n  - KRAKEN_API_KEY\n  - KRAKEN_SECRET_KEY\n- type: x402\n  scope: hosted MCP server (mcp.openmm.io)\n  description: Pay per tool call with USDC on Base; server returns 402 Payment Required with the price, the local `openmm\n    serve` vault signs an EIP-3009 authorization.\n\
  \  source: https://raw.githubusercontent.com/QBT-Labs/openMM-MCP/main/README.md\nnote: Docs advise adding a reverse proxy / API gateway auth layer (JWT, API keys, nginx basic auth) for production; the docs\n  also mention an X-402-Payment header \"for future x402 micropayment support\" on the REST API.\n"
source_yaml_url: https://artifacts.apis.io/openmm-io/authentication/openmm-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cryptocurrency
- Market Making
- Trading
- MCP
- Agent Skills
- Open Source
- Cardano
- x402
---
