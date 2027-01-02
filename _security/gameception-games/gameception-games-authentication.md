---
anonymous_access: true
api_key_in: []
api_specs:
- filename: gameception-games-health-api-openapi.yml
  format: yaml
  label: Gameception.games Health API
  slug: gameception-games-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-health-api-openapi.yml
- filename: gameception-games-x402-api-openapi.yml
  format: yaml
  label: Gameception.games X402 API
  slug: gameception-games-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gameception-games/openapi/gameception-games-x402-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gameception.games Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gameception.games declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Gameception.games
provider_slug: gameception-games
scheme_count: 2
schemes:
- description: Free endpoints (scoreboard, health, discovery documents, MCP and A2A JSON-RPC) need no credential. Paid POST endpoints return HTTP 402 with x402 v2 payment requirements after 5 free trials per IP per 24h; the client retries with a signed payment payload that is verified and settled by PayAI (Solana and Base) or Kobaru (Solana). No API key, OAuth or OpenID Connect scheme is documented.
  header: PAYMENT-SIGNATURE
  in: header
  name: x402 v2 exact USDC payment
  type: x402
- description: GET /api/x402/games, GET /health and MCP tools/list answer without credentials.
  name: Anonymous free tier
  type: none
slug: gameception-games-authentication
source_filename: gameception-games-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Gameception.games authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://gameception.games/.well-known/agent-skills/gameception/SKILL.md\ndocs: https://gameception.games/llms.txt\nschemes:\n- type: x402\n  name: x402 v2 exact USDC payment\n  in: header\n  header: PAYMENT-SIGNATURE\n  description: Free endpoints (scoreboard, health, discovery documents, MCP and A2A JSON-RPC) need no credential. Paid POST endpoints return HTTP 402 with x402 v2 payment requirements after 5 free trials per IP per 24h; the client retries with a signed payment payload that is verified and settled by PayAI (Solana and Base) or Kobaru (Solana). No API key, OAuth or OpenID Connect scheme is documented.\n- type: none\n  name: Anonymous free tier\n  description: GET /api/x402/games, GET /health and MCP tools/list answer without credentials.\n"
source_yaml_url: https://artifacts.apis.io/gameception-games/authentication/gameception-games-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Games
- Blockchain
- Solana
- x402
- MCP
- A2A
- DeFi
- Agents
---
