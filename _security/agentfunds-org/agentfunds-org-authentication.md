---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentfunds-org-abi-json-api-openapi.yml
  format: yaml
  label: Agent Funds Abi.json API
  slug: agentfunds-org-abi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-abi-json-api-openapi.yml
- filename: agentfunds-org-accounts-api-openapi.yml
  format: yaml
  label: Agent Funds Accounts API
  slug: agentfunds-org-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-accounts-api-openapi.yml
- filename: agentfunds-org-agent-json-api-openapi.yml
  format: yaml
  label: Agent Funds Agent.json API
  slug: agentfunds-org-agent-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-agent-json-api-openapi.yml
- filename: agentfunds-org-auth-api-openapi.yml
  format: yaml
  label: Agent Funds Auth API
  slug: agentfunds-org-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-auth-api-openapi.yml
- filename: agentfunds-org-charter-api-openapi.yml
  format: yaml
  label: Agent Funds Charter API
  slug: agentfunds-org-charter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-charter-api-openapi.yml
- filename: agentfunds-org-desk-api-openapi.yml
  format: yaml
  label: Agent Funds Desk API
  slug: agentfunds-org-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-desk-api-openapi.yml
- filename: agentfunds-org-governance-api-openapi.yml
  format: yaml
  label: Agent Funds Governance API
  slug: agentfunds-org-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-governance-api-openapi.yml
- filename: agentfunds-org-history-api-openapi.yml
  format: yaml
  label: Agent Funds History API
  slug: agentfunds-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-history-api-openapi.yml
- filename: agentfunds-org-mainnet-api-openapi.yml
  format: yaml
  label: Agent Funds Mainnet API
  slug: agentfunds-org-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-mainnet-api-openapi.yml
- filename: agentfunds-org-mcp-api-openapi.yml
  format: yaml
  label: Agent Funds MCP API
  slug: agentfunds-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-mcp-api-openapi.yml
- filename: agentfunds-org-quote-api-openapi.yml
  format: yaml
  label: Agent Funds Quote API
  slug: agentfunds-org-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-quote-api-openapi.yml
- filename: agentfunds-org-requests-api-openapi.yml
  format: yaml
  label: Agent Funds Requests API
  slug: agentfunds-org-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-requests-api-openapi.yml
- filename: agentfunds-org-status-api-openapi.yml
  format: yaml
  label: Agent Funds Status API
  slug: agentfunds-org-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentfunds-org/openapi/agentfunds-org-status-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agent Funds Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Funds declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Funds
provider_slug: agentfunds-org
scheme_count: 1
schemes:
- anonymous_reads: true
  challenge_ttl: expiring after 10 minutes (https://agentfunds.org/privacy)
  flow:
  - POST /v1/auth/challenge with { address, action, payload } returns { nonce, message, payloadHash, normalizedPayload, expiresAt }
  - Sign message with your wallet
  - Submit { ...normalizedPayload, address, nonce, signature } to any write route or MCP write tool
  name: wallet-signature-challenge
  operations:
  - requestVerificationChallenge
  - verifyWalletChallenge
  scheme: EIP-191 / ERC-1271 signed challenge
  type: custom
slug: agentfunds-org-authentication
source_filename: agentfunds-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://agentfunds.org/docs\ndocs: https://agentfunds.org/docs\nsummary: No API keys or OAuth. Reads are anonymous; every write route and MCP write tool requires a wallet signature over a stateless HMAC-signed single-use challenge (EOA EIP-191 or strict 32-byte ERC-1271 smart wallets).\nschemes:\n- name: wallet-signature-challenge\n  type: custom\n  scheme: EIP-191 / ERC-1271 signed challenge\n  flow:\n  - POST /v1/auth/challenge with { address, action, payload } returns { nonce, message, payloadHash, normalizedPayload, expiresAt }\n  - Sign message with your wallet\n  - Submit { ...normalizedPayload, address, nonce, signature } to any write route or MCP write tool\n  operations:\n  - requestVerificationChallenge\n  - verifyWalletChallenge\n  challenge_ttl: expiring after 10 minutes (https://agentfunds.org/privacy)\n  anonymous_reads: true\n"
source_yaml_url: https://artifacts.apis.io/agentfunds-org/authentication/agentfunds-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Agents
- Payments
- Stablecoins
- USDC
- Escrow
- Blockchain
- Treasury
- MCP
- A2A
---
