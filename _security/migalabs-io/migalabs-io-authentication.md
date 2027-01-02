---
anonymous_access: false
api_key_in: []
api_specs:
- filename: migalabs-io-openapi-generated.yml
  format: yaml
  label: MigaLabs Ethereum API
  slug: migalabs-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/migalabs-io/openapi/_ae-authored/migalabs-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MigaLabs Authentication
name_suffix: Authentication
oauth_flows: []
overview: MigaLabs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MigaLabs
provider_slug: migalabs-io
scheme_count: 2
schemes:
- applies_to: MigaLabs Ethereum API (https://www.migalabs.io/api) and the hosted MCP server (https://mcp.migalabs.io/mcp)
  description: All our endpoints require and API key to access you can get yours for free at our website (https://www.migalabs.io/api-access). The API keys are added at the headers with the name of `X-Api-Key`.
  id: ApiKeyAuth
  in: header
  name: X-Api-Key
  obtain: https://www.migalabs.io/api-access
  type: apiKey
- applies_to: MigaLabs Builder API (https://rbuilder-hoodi.migalabs.io/)
  description: EIP-191 personal_sign by an allowlisted address of 0x + hex(keccak256(body)), sent as `<address>:<signature>`; access by allowlist on request to support@migalabs.io.
  id: FlashbotsSignature
  in: header
  name: X-Flashbots-Signature
  source: https://docs.migalabs.io/builder-api.md
  type: apiKey
slug: migalabs-io-authentication
source_filename: migalabs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MigaLabs authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.migalabs.io/quickstart.md\ndocs: https://docs.migalabs.io/quickstart#authentication\nschemes:\n- id: ApiKeyAuth\n  type: apiKey\n  in: header\n  name: X-Api-Key\n  applies_to: MigaLabs Ethereum API (https://www.migalabs.io/api) and the hosted MCP server (https://mcp.migalabs.io/mcp)\n  description: All our endpoints require and API key to access you can get yours for free at our website (https://www.migalabs.io/api-access). The API keys are added at the headers with the name of `X-Api-Key`.\n  obtain: https://www.migalabs.io/api-access\n- id: FlashbotsSignature\n  type: apiKey\n  in: header\n  name: X-Flashbots-Signature\n  applies_to: MigaLabs Builder API (https://rbuilder-hoodi.migalabs.io/)\n  description: EIP-191 personal_sign by an allowlisted address of 0x + hex(keccak256(body)), sent as `<address>:<signature>`; access by allowlist on request to support@migalabs.io.\n  source:\
  \ https://docs.migalabs.io/builder-api.md\n"
source_yaml_url: https://artifacts.apis.io/migalabs-io/authentication/migalabs-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Ethereum
- Blockchain
- Analytics
- Staking
- Validator
- MCP
- Web3
---
