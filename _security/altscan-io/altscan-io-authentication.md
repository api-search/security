---
anonymous_access: true
api_key_in: []
api_specs:
- filename: altscan-io-addresses-api-openapi.yml
  format: yaml
  label: Altscan Addresses API
  slug: altscan-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-addresses-api-openapi.yml
- filename: altscan-io-blocks-api-openapi.yml
  format: yaml
  label: Altscan Blocks API
  slug: altscan-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-blocks-api-openapi.yml
- filename: altscan-io-bnbscan-com-rest-api-api-openapi.yml
  format: yaml
  label: Altscan BNBScan.com REST API
  slug: altscan-io-bnbscan-com-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-bnbscan-com-rest-api-api-openapi.yml
- filename: altscan-io-contracts-api-openapi.yml
  format: yaml
  label: Altscan Contracts API
  slug: altscan-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-contracts-api-openapi.yml
- filename: altscan-io-ethscan-io-rest-api-api-openapi.yml
  format: yaml
  label: Altscan EthScan.io REST API
  slug: altscan-io-ethscan-io-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-ethscan-io-rest-api-api-openapi.yml
- filename: altscan-io-stats-api-openapi.yml
  format: yaml
  label: Altscan Stats API
  slug: altscan-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-stats-api-openapi.yml
- filename: altscan-io-tokens-api-openapi.yml
  format: yaml
  label: Altscan Tokens API
  slug: altscan-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-tokens-api-openapi.yml
- filename: altscan-io-transactions-api-openapi.yml
  format: yaml
  label: Altscan Transactions API
  slug: altscan-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-transactions-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Altscan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Altscan declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Altscan
provider_slug: altscan-io
scheme_count: 4
schemes:
- applies_to: GET /api/v1 chain-data endpoints on ethscan.io and bnbscan.com; https://altscan.io/mcp; https://altscan.io/api/chains.json
  name: none
  note: Keyless requests are rate limited per IP.
  type: none
- applies_to:
  - /api/v1/query
  - /api/v1/keys
  - /api/v1/webhooks
  - /api/v1/contracts/{address}/call
  header: X-API-Key
  in: header
  issuance: 'POST /api/v1/keys with ownerAddress, label, an EIP-191 personal_sign signature of "EthScan API Key Request\nAddress: <address lowercase>\nTimestamp: <ms>" (BNBScan uses its own first line) and the timestamp; at most 10 keys per address; the key is shown once.'
  key_prefix: bnbs_
  name: ApiKey
  note: 'A key works only on the explorer that issued it. Not sent as Authorization: Bearer.'
  type: apiKey
- authorization_url: https://ethscan.io/oauth/authorize
  flows:
  - client_credentials
  - authorization_code (PKCE S256)
  metadata: https://ethscan.io/.well-known/oauth-protected-resource
  name: OAuth2Explorer
  note: client_credentials uses an API key as client secret and its keyPrefix as client_id; authorization code signs in with a wallet. Tokens do not manage keys or webhooks. The same server runs on bnbscan.com for BNBScan.
  refresh_tokens: false
  registration_url: https://ethscan.io/oauth/register
  scopes:
  - api
  token_lifetime_seconds: 3600
  token_url: https://ethscan.io/oauth/token
  type: oauth2
- authorization_url: https://altscan.io/oauth/authorize
  flows:
  - authorization_code (PKCE S256)
  metadata: https://altscan.io/.well-known/oauth-authorization-server
  name: OAuth2MCP
  note: Optional for https://altscan.io/mcp; public clients only (token_endpoint_auth_method none); no revocation endpoint.
  refresh_tokens: false
  registration_url: https://altscan.io/oauth/register
  scopes:
  - mcp
  source: https://altscan.io/auth.md
  token_lifetime_seconds: 3600
  token_url: https://altscan.io/oauth/token
  type: oauth2
slug: altscan-io-authentication
source_filename: altscan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Altscan authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://ethscan.io/auth.md\ndocs: https://ethscan.io/auth.md\nsummary: 'Explorer chain-data reads and the altscan.io MCP server are keyless. API keys (X-API-Key) and OAuth 2.1 bearer tokens are issued by anonymous registration: an EIP-191 personal_sign signature proves control of an EVM address; there is no account, email or identity provider. Each site keeps its own keys and tokens.'\nschemes:\n- name: none\n  type: none\n  applies_to: GET /api/v1 chain-data endpoints on ethscan.io and bnbscan.com; https://altscan.io/mcp; https://altscan.io/api/chains.json\n  note: Keyless requests are rate limited per IP.\n- name: ApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  key_prefix: bnbs_\n  applies_to:\n  - /api/v1/query\n  - /api/v1/keys\n  - /api/v1/webhooks\n  - /api/v1/contracts/{address}/call\n  issuance: 'POST /api/v1/keys with ownerAddress, label, an EIP-191 personal_sign signature\
  \ of \"EthScan API Key Request\\nAddress: <address lowercase>\\nTimestamp: <ms>\" (BNBScan uses its own first line) and the timestamp; at most 10 keys per address; the key is shown once.'\n  note: 'A key works only on the explorer that issued it. Not sent as Authorization: Bearer.'\n- name: OAuth2Explorer\n  type: oauth2\n  flows:\n  - client_credentials\n  - authorization_code (PKCE S256)\n  scopes:\n  - api\n  token_url: https://ethscan.io/oauth/token\n  authorization_url: https://ethscan.io/oauth/authorize\n  registration_url: https://ethscan.io/oauth/register\n  metadata: https://ethscan.io/.well-known/oauth-protected-resource\n  token_lifetime_seconds: 3600\n  refresh_tokens: false\n  note: client_credentials uses an API key as client secret and its keyPrefix as client_id; authorization code signs in with a wallet. Tokens do not manage keys or webhooks. The same server runs on bnbscan.com for BNBScan.\n- name: OAuth2MCP\n  type: oauth2\n  flows:\n  - authorization_code (PKCE S256)\n\
  \  scopes:\n  - mcp\n  token_url: https://altscan.io/oauth/token\n  authorization_url: https://altscan.io/oauth/authorize\n  registration_url: https://altscan.io/oauth/register\n  metadata: https://altscan.io/.well-known/oauth-authorization-server\n  token_lifetime_seconds: 3600\n  refresh_tokens: false\n  source: https://altscan.io/auth.md\n  note: Optional for https://altscan.io/mcp; public clients only (token_endpoint_auth_method none); no revocation endpoint.\ndocs_also:\n- https://bnbscan.com/auth.md\n- https://altscan.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/altscan-io/authentication/altscan-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Blockchain
- Block Explorer
- Ethereum
- BNB Chain
- Open Source
- Web3
- MCP
---
