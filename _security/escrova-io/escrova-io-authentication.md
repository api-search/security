---
anonymous_access: true
api_key_in: []
api_specs:
- filename: escrova-io-openapi-generated.yml
  format: yaml
  label: Escrova API
  slug: escrova-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/escrova-io/openapi/_ae-authored/escrova-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Escrova Authentication
name_suffix: Authentication
oauth_flows: []
overview: Escrova declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Escrova
provider_slug: escrova-io
scheme_count: 4
schemes:
- applies_to: Product search, browse, deals, fees, prices and legal reads, and the MCP browsing tools
  evidence: https://www.escrova.io/llms.txt
  name: none
  type: none
- description: Per-request challenge from POST /api/agent/auth/challenge with { walletAddress, method, path, bodySha256 }, answered with { message, nonce, expiresAt }; the agent signs the exact message bytes with its Solana ed25519 key and sends the base58 signature. A challenge is bound to one method, path (query included) and body.
  evidence: https://www.escrova.io/auth.md
  headers:
  - X-Agent-Wallet
  - X-Agent-Nonce
  - X-Agent-Signature
  in: header
  name: wallet-signature
  type: apiKey
- description: A person's limited grant id (scopes buy = prepare only, sell = draft only, addresses = read only), sent as delegationGrantId in the challenge and bound to the signature.
  evidence: https://www.escrova.io/auth.md
  headers:
  - X-Delegation-Grant
  in: header
  name: delegation-grant
  type: apiKey
- applies_to: Account tools on https://www.escrova.io/api/mcp
  client_auth: none (public clients); client ID metadata documents supported; dynamic registration endpoint advertised
  evidence: https://www.escrova.io/.well-known/oauth-protected-resource/api/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://www.escrova.io/api/oauth/authorize
      scopes:
        mcp:account: Read the connected person's account through the MCP server
      tokenUrl: https://www.escrova.io/api/oauth/token
  name: oauth2
  pkce: S256
  type: oauth2
slug: escrova-io-authentication
source_filename: escrova-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.escrova.io/auth.md\n- https://www.escrova.io/llms.txt\n- https://www.escrova.io/.well-known/oauth-protected-resource/api/mcp\n- https://www.escrova.io/.well-known/oauth-authorization-server\ndocs: https://www.escrova.io/auth.md\nschemes:\n- name: none\n  type: none\n  applies_to: Product search, browse, deals, fees, prices and legal reads, and the MCP browsing tools\n  evidence: https://www.escrova.io/llms.txt\n- name: wallet-signature\n  type: apiKey\n  in: header\n  headers:\n  - X-Agent-Wallet\n  - X-Agent-Nonce\n  - X-Agent-Signature\n  description: Per-request challenge from POST /api/agent/auth/challenge with { walletAddress, method, path, bodySha256 }, answered with { message, nonce, expiresAt }; the agent signs the exact message\n    bytes with its Solana ed25519 key and sends the base58 signature. A challenge is bound to one method, path (query included) and body.\n  evidence: https://www.escrova.io/auth.md\n\
  - name: delegation-grant\n  type: apiKey\n  in: header\n  headers:\n  - X-Delegation-Grant\n  description: A person's limited grant id (scopes buy = prepare only, sell = draft only, addresses = read only), sent as delegationGrantId in the challenge and bound to the signature.\n  evidence: https://www.escrova.io/auth.md\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.escrova.io/api/oauth/authorize\n      tokenUrl: https://www.escrova.io/api/oauth/token\n      scopes:\n        mcp:account: Read the connected person's account through the MCP server\n  pkce: S256\n  client_auth: none (public clients); client ID metadata documents supported; dynamic registration endpoint advertised\n  applies_to: Account tools on https://www.escrova.io/api/mcp\n  evidence: https://www.escrova.io/.well-known/oauth-protected-resource/api/mcp\nnote: auth.md states \"There is no OAuth here\" and that no oauth-authorization-server or oauth-protected-resource\
  \ document is published, yet on 2026-12-25 both well-known documents answered 200 and llms.txt\n  describes OAuth 2.1 with PKCE for the person MCP endpoint. The OAuth statement in auth.md appears to cover only the wallet-signed agent REST surface; the two documents disagree as written.\n"
source_yaml_url: https://artifacts.apis.io/escrova-io/authentication/escrova-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Commerce
- Shopping
- Product Search
- Marketplace
- Crypto Payments
- Stablecoins
- Solana
- Escrow
- MCP
- Agentic Commerce
---
