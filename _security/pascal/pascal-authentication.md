---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pascal-openapi-generated.yml
  format: yaml
  label: Pascal REST Read API
  slug: pascal-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pascal/openapi/_ae-authored/pascal-openapi-generated.yml
- filename: pascal-openapi-generated.yml
  format: yaml
  label: Pascal Write API
  slug: pascal-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pascal/openapi/_ae-authored/pascal-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pascal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pascal declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Pascal
provider_slug: pascal
scheme_count: 3
schemes:
- applies_to: REST Read API https://data.pascal.trade and Market Data WebSocket wss://data.pascal.trade/ws
  evidence: All write requests are signed. Read requests are unauthenticated.
  name: unauthenticated-read
  type: none
- algorithm: Ed25519
  applies_to:
  - create/revoke trading keys
  - withdraw collateral
  - register deposit addresses
  key: Solana wallet key (signer == owner)
  location: request body RequestAuth
  name: wallet-signed-request
  replay_protection: client_ts_ms must increase past the last accepted timestamp nonce (CLIENT_TS_NOT_INCREASING); recv_window_ms at most 60,000ms
  type: request-signature
- algorithm: Ed25519
  applies_to:
  - place and replace orders
  - cancel orders
  - mass cancel orders
  key: registered trading key (max 10 unrevoked per account, expiration at most 365 days)
  location: request body RequestAuth
  name: trading-key-signed-request
  type: request-signature
slug: pascal-authentication
source_filename: pascal-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.pascal.trade/llms/api.txt\ndocs: https://docs.pascal.trade/\nsummary: 'Read requests are unauthenticated. All write requests are signed: every signed request carries a RequestAuth object (client_ts_ms, recv_window_ms,\n  owner, signer, signature) with an Ed25519 signature over the signed payload bytes. Wallet keys sign custody, withdrawal and trading-key lifecycle\n  operations (signer == owner); separate trading keys sign order placement and cancellation.'\nschemes:\n- name: unauthenticated-read\n  type: none\n  applies_to: REST Read API https://data.pascal.trade and Market Data WebSocket wss://data.pascal.trade/ws\n  evidence: All write requests are signed. Read requests are unauthenticated.\n- name: wallet-signed-request\n  type: request-signature\n  algorithm: Ed25519\n  location: request body RequestAuth\n  key: Solana wallet key (signer == owner)\n  applies_to:\n  - create/revoke trading keys\n  - withdraw\
  \ collateral\n  - register deposit addresses\n  replay_protection: client_ts_ms must increase past the last accepted timestamp nonce (CLIENT_TS_NOT_INCREASING); recv_window_ms at most 60,000ms\n- name: trading-key-signed-request\n  type: request-signature\n  algorithm: Ed25519\n  location: request body RequestAuth\n  key: registered trading key (max 10 unrevoked per account, expiration at most 365 days)\n  applies_to:\n  - place and replace orders\n  - cancel orders\n  - mass cancel orders\nkey_management:\n  create: POST https://trade.pascal.trade/api/v1/trading-keys (wallet-signed create_trading_key permit) or the web app Trading Keys > Create Key\n  revoke: POST https://trade.pascal.trade/api/v1/trading-key-revocations\nenvironments:\n  deployment_id:\n    local: 0\n    staging: 1\n    canary: 2\n    prod: 3\n  note: Signed requests encode deployment_id so they are not replayable across environments; use prod for real trading.\nsigning_reference: https://docs.pascal.trade/llms/request-signing.txt\n"
source_yaml_url: https://artifacts.apis.io/pascal/authentication/pascal-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Prediction Markets
- Trading
- Exchange
- Solana
- Cryptocurrency
- Market Data
- WebSocket
---
