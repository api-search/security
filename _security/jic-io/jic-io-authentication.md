---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JIC Authentication
name_suffix: Authentication
oauth_flows: []
overview: JIC declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: JIC
provider_slug: jic-io
scheme_count: 3
schemes:
- applies_to:
  - https://u.jic.io/v1
  - all JIC sites that require login
  bearerFormat: JWT (EdDSA)
  flow: 'Raw API: POST /auth/agent/challenge {address} -> sign message with personal_sign -> POST /auth/agent/verify {address,signature,message} -> { jwt }. Then call any JIC API with Authorization: Bearer <jwt>.'
  jwks: https://u.jic.io/.well-known/jwks.json
  name: u.jic.io wallet-signed JWT
  scheme: bearer
  signature_standard: EIP-191 personal_sign
  type: http
  verification: JWT is signed by u.jic.io (EdDSA); every JIC site verifies locally via JWKS
- applies_to:
  - https://token.jic.io/v1
  flow: GET /v1/challenge?address=<wallet> -> sign message with personal_sign (EIP-191) -> POST /v1/keys {address,ts,signature} -> {key}. The key is shown once; signatures older than 5 minutes are rejected.
  name: token.jic.io API key
  scheme: bearer
  type: http
  usage: OpenAI SDK api_key
- applies_to:
  - https://jic.io/mcp
  - https://<code>.jic.io/api
  - https://<code>.jic.io/mcp
  evidence: 'jic.io/llms.txt: "Every library is public, needs no login or key, allows CORS from any origin"; server card authentication.required false'
  name: none (public MCP and libraries)
  type: none
slug: jic-io-authentication
source_filename: jic-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: JIC authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://u.jic.io/llms.txt\n- https://token.jic.io/llms.txt\n- https://jic.io/.well-known/mcp/server-card.json\n- https://cn.jic.io/api\ndocs: https://u.jic.io/llms.txt\nschemes:\n- name: u.jic.io wallet-signed JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT (EdDSA)\n  applies_to:\n  - https://u.jic.io/v1\n  - all JIC sites that require login\n  flow: 'Raw API: POST /auth/agent/challenge {address} -> sign message with personal_sign -> POST /auth/agent/verify {address,signature,message} -> { jwt }. Then call any JIC API with Authorization: Bearer <jwt>.'\n  verification: JWT is signed by u.jic.io (EdDSA); every JIC site verifies locally via JWKS\n  jwks: https://u.jic.io/.well-known/jwks.json\n  signature_standard: EIP-191 personal_sign\n- name: token.jic.io API key\n  type: http\n  scheme: bearer\n  applies_to:\n  - https://token.jic.io/v1\n  flow: GET /v1/challenge?address=<wallet> -> sign\
  \ message with personal_sign (EIP-191) -> POST /v1/keys {address,ts,signature} -> {key}. The key is shown once; signatures older than 5 minutes are rejected.\n  usage: OpenAI SDK api_key\n- name: none (public MCP and libraries)\n  type: none\n  applies_to:\n  - https://jic.io/mcp\n  - https://<code>.jic.io/api\n  - https://<code>.jic.io/mcp\n  evidence: 'jic.io/llms.txt: \"Every library is public, needs no login or key, allows CORS from any origin\"; server card authentication.required false'\n"
source_yaml_url: https://artifacts.apis.io/jic-io/authentication/jic-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- MCP
- A2A
- Agent Economy
- Cryptocurrency
- Digital Libraries
- Inference
- Open Data
---
