---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Provenonce Authentication
name_suffix: Authentication
oauth_flows: []
overview: Provenonce declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Provenonce
provider_slug: provenonce-dev
scheme_count: 5
schemes:
- description: 'Per-agent API key, HMAC-signed, checked for per-key revocation, bound to one agent hash. Sent as Authorization: Bearer pvn_...'
  format: pvn_<payload>.<signature>
  name: agentApiKey
  scheme: bearer
  type: http
  used_for:
  - POST /api/v1/agent/init
  - POST /api/v1/agent/heartbeat
  - POST /api/v1/sigil
  - POST /api/v1/agent/reissue-proof
  - POST /api/v1/agent/spawn
  - POST /api/v1/agent/resync
  - PATCH /api/v1/agent/metadata
  - POST /api/v1/agent/wallet
  - GET /api/v1/agent/passport
- description: Gates root agent registration (enforced on mainnet, optional on devnet). Alternatively x-registration-token from POST /register/token.
  header: x-registration-secret
  in: header
  name: registrationSecret
  type: apiKey
- description: Partner API key for partner webhooks.
  docs: https://web.archive.org/web/20260412092121id_/https://provenonce.dev/api-reference/webhooks
  format: pvp_ / pvt_ prefix
  name: partnerKey
  scheme: bearer
  type: http
- description: Admin key; the changelog says the adminKey security scheme is documented in the OpenAPI spec (v0.15.0).
  docs: https://web.archive.org/web/20260412092228id_/https://provenonce.dev/changelog
  format: pva_ prefix
  name: adminKey
  scheme: bearer
  type: http
- description: 'Optional operator wallet: Solana (Ed25519) or Ethereum (secp256k1) ownership signature verified at registration; paid routes require a Solana payment transaction signature.'
  name: walletSignature
  type: signature
slug: provenonce-dev-authentication
source_filename: provenonce-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://web.archive.org/web/20260412100345id_/https://provenonce.dev/getting-started/authentication\ndocs: https://web.archive.org/web/20260412100345id_/https://provenonce.dev/getting-started/authentication\nnote: Archived provider docs (Wayback snapshot 2026-04-12); live provenonce.dev returns HTTP 402 DEPLOYMENT_DISABLED\n  on 2026-12-24.\nschemes:\n- name: agentApiKey\n  type: http\n  scheme: bearer\n  format: pvn_<payload>.<signature>\n  description: 'Per-agent API key, HMAC-signed, checked for per-key revocation, bound to one agent hash. Sent as\n    Authorization: Bearer pvn_...'\n  used_for:\n  - POST /api/v1/agent/init\n  - POST /api/v1/agent/heartbeat\n  - POST /api/v1/sigil\n  - POST /api/v1/agent/reissue-proof\n  - POST /api/v1/agent/spawn\n  - POST /api/v1/agent/resync\n  - PATCH /api/v1/agent/metadata\n  - POST /api/v1/agent/wallet\n  - GET /api/v1/agent/passport\n- name: registrationSecret\n  type: apiKey\n  in:\
  \ header\n  header: x-registration-secret\n  description: Gates root agent registration (enforced on mainnet, optional on devnet). Alternatively x-registration-token\n    from POST /register/token.\n- name: partnerKey\n  type: http\n  scheme: bearer\n  format: pvp_ / pvt_ prefix\n  description: Partner API key for partner webhooks.\n  docs: https://web.archive.org/web/20260412092121id_/https://provenonce.dev/api-reference/webhooks\n- name: adminKey\n  type: http\n  scheme: bearer\n  format: pva_ prefix\n  description: Admin key; the changelog says the adminKey security scheme is documented in the OpenAPI spec (v0.15.0).\n  docs: https://web.archive.org/web/20260412092228id_/https://provenonce.dev/changelog\n- name: walletSignature\n  type: signature\n  description: 'Optional operator wallet: Solana (Ed25519) or Ethereum (secp256k1) ownership signature verified\n    at registration; paid routes require a Solana payment transaction signature.'\npublic_endpoints:\n- GET /api/v1/status/:hash\n\
  - GET /api/v1/verify/:hash\n- GET /api/v1/agent/beat-status/:hash\n- GET /api/v1/beat/anchor\n- GET /api/v1/fees/summary\n- GET /api/v1/crl\n"
source_yaml_url: https://artifacts.apis.io/provenonce-dev/authentication/provenonce-dev-authentication.yml
summary_line: 5 schemes
tags:
- Company
- AI Agents
- Agent Identity
- Cryptography
- MCP
- Provenance
- Solana
---
