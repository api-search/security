---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: stacktr-ee-agent-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Agent feedback API
  slug: stacktr-ee-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-agent-feedback-api-openapi.yml
- filename: stacktr-ee-api-keys-api-openapi.yml
  format: yaml
  label: Stacktree API keys API
  slug: stacktr-ee-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-api-keys-api-openapi.yml
- filename: stacktr-ee-client-spaces-api-openapi.yml
  format: yaml
  label: Stacktree Client spaces API
  slug: stacktr-ee-client-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-client-spaces-api-openapi.yml
- filename: stacktr-ee-custom-domains-api-openapi.yml
  format: yaml
  label: Stacktree Custom domains API
  slug: stacktr-ee-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-custom-domains-api-openapi.yml
- filename: stacktr-ee-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Feedback API
  slug: stacktr-ee-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-feedback-api-openapi.yml
- filename: stacktr-ee-mcp-api-openapi.yml
  format: yaml
  label: Stacktree MCP API
  slug: stacktr-ee-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-mcp-api-openapi.yml
- filename: stacktr-ee-oauth-api-openapi.yml
  format: yaml
  label: Stacktree OAuth API
  slug: stacktr-ee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-oauth-api-openapi.yml
- filename: stacktr-ee-provision-api-openapi.yml
  format: yaml
  label: Stacktree Provision API
  slug: stacktr-ee-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-provision-api-openapi.yml
- filename: stacktr-ee-share-tokens-api-openapi.yml
  format: yaml
  label: Stacktree Share tokens API
  slug: stacktr-ee-share-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-share-tokens-api-openapi.yml
- filename: stacktr-ee-sign-off-api-openapi.yml
  format: yaml
  label: Stacktree Sign Off API
  slug: stacktr-ee-sign-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sign-off-api-openapi.yml
- filename: stacktr-ee-sites-api-openapi.yml
  format: yaml
  label: Stacktree Sites API
  slug: stacktr-ee-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sites-api-openapi.yml
- filename: stacktr-ee-webhooks-api-openapi.yml
  format: yaml
  label: Stacktree Webhooks API
  slug: stacktr-ee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-webhooks-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Stacktree Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Stacktree secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Stacktree
provider_slug: stacktr-ee
scheme_count: 3
schemes:
- bearerFormat: API key (stk_live_…)
  description: 'Long-lived API key, created from app.stacktr.ee, bought over x402 at POST /provision, or minted headlessly via the RFC 8628 device-code flow (POST /api-keys/device-code). Pass as `Authorization: Bearer stk_live_…`. Accepted on every REST route AND on the MCP transport at POST /mcp.'
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/stacktr-ee-openapi.yml
  type: http
- description: 'Keyless auth for the wallet that PAID for a page (x402 pay-per-publish): POST /wallet-auth/challenge {"wallet":"0x…"}, personal_sign (EIP-191) the returned message with that wallet, then send `Authorization: Wallet challenge=WAUTH-…,sig=0x…`. Single-use, 5-minute TTL, EVM EOA only. Scope: PUT /sites/{id} on pages carrying that payer_wallet (adopted pages while the wallet stays account-linked).'
  in: header
  name: walletSignature
  parameter: Authorization
  sources:
  - openapi/stacktr-ee-openapi.yml
  type: apiKey
- description: OAuth 2.1 with PKCE + Dynamic Client Registration (RFC 7591). Used by claude.ai connectors and other agent runtimes.
  flows:
  - authorizationUrl: https://api.stacktr.ee/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://api.stacktr.ee/oauth/token
  name: oauth2
  sources:
  - openapi/stacktr-ee-openapi.yml
  type: oauth2
slug: stacktr-ee-authentication
source_filename: stacktr-ee-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/stacktr-ee-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: API key (stk_live_…)\n  description: 'Long-lived API key, created from app.stacktr.ee, bought over x402 at POST /provision,\n    or minted headlessly via the RFC 8628 device-code flow (POST /api-keys/device-code). Pass\n    as `Authorization: Bearer stk_live_…`. Accepted on every REST route AND on the MCP transport\n    at POST /mcp.'\n  sources:\n  - openapi/stacktr-ee-openapi.yml\n- name: walletSignature\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Keyless auth for the wallet that PAID for a page (x402 pay-per-publish): POST\n    /wallet-auth/challenge {\"wallet\":\"0x…\"}, personal_sign (EIP-191) the returned message with\n    that wallet, then send `Authorization:\
  \ Wallet challenge=WAUTH-…,sig=0x…`. Single-use, 5-minute\n    TTL, EVM EOA only. Scope: PUT /sites/{id} on pages carrying that payer_wallet (adopted pages\n    while the wallet stays account-linked).'\n  sources:\n  - openapi/stacktr-ee-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.stacktr.ee/oauth/authorize\n    tokenUrl: https://api.stacktr.ee/oauth/token\n    scopes: 2\n  description: OAuth 2.1 with PKCE + Dynamic Client Registration (RFC 7591). Used by claude.ai\n    connectors and other agent runtimes.\n  sources:\n  - openapi/stacktr-ee-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stacktr-ee/authentication/stacktr-ee-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- Publishing
- HTML
- Automation
- Cloud
---
