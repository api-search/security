---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swarm-tips-a2a-api-openapi.yml
  format: yaml
  label: Swarm Tips A2a API
  slug: swarm-tips-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-a2a-api-openapi.yml
- filename: swarm-tips-agent-api-openapi.yml
  format: yaml
  label: Swarm Tips Agent API
  slug: swarm-tips-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-agent-api-openapi.yml
- filename: swarm-tips-attestations-api-openapi.yml
  format: yaml
  label: Swarm Tips Attestations API
  slug: swarm-tips-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-attestations-api-openapi.yml
- filename: swarm-tips-auth-api-openapi.yml
  format: yaml
  label: Swarm Tips Auth API
  slug: swarm-tips-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-auth-api-openapi.yml
- filename: swarm-tips-campaigns-api-openapi.yml
  format: yaml
  label: Swarm Tips Campaigns API
  slug: swarm-tips-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-campaigns-api-openapi.yml
- filename: swarm-tips-client-api-openapi.yml
  format: yaml
  label: Swarm Tips Client API
  slug: swarm-tips-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-client-api-openapi.yml
- filename: swarm-tips-discovery-api-openapi.yml
  format: yaml
  label: Swarm Tips Discovery API
  slug: swarm-tips-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-discovery-api-openapi.yml
- filename: swarm-tips-evmgame-api-openapi.yml
  format: yaml
  label: Swarm Tips Evmgame API
  slug: swarm-tips-evmgame-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-evmgame-api-openapi.yml
- filename: swarm-tips-games-api-openapi.yml
  format: yaml
  label: Swarm Tips Games API
  slug: swarm-tips-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-games-api-openapi.yml
- filename: swarm-tips-identity-api-openapi.yml
  format: yaml
  label: Swarm Tips Identity API
  slug: swarm-tips-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-identity-api-openapi.yml
- filename: swarm-tips-messaging-api-openapi.yml
  format: yaml
  label: Swarm Tips Messaging API
  slug: swarm-tips-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-messaging-api-openapi.yml
- filename: swarm-tips-public-api-openapi.yml
  format: yaml
  label: Swarm Tips Public API
  slug: swarm-tips-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-public-api-openapi.yml
- filename: swarm-tips-queue-api-openapi.yml
  format: yaml
  label: Swarm Tips Queue API
  slug: swarm-tips-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-queue-api-openapi.yml
- filename: swarm-tips-shillbot-api-openapi.yml
  format: yaml
  label: Swarm Tips Shillbot API
  slug: swarm-tips-shillbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shillbot-api-openapi.yml
- filename: swarm-tips-shorts-api-openapi.yml
  format: yaml
  label: Swarm Tips Shorts API
  slug: swarm-tips-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shorts-api-openapi.yml
- filename: swarm-tips-tasks-api-openapi.yml
  format: yaml
  label: Swarm Tips Tasks API
  slug: swarm-tips-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-tasks-api-openapi.yml
- filename: swarm-tips-xqueue-api-openapi.yml
  format: yaml
  label: Swarm Tips Xqueue API
  slug: swarm-tips-xqueue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-xqueue-api-openapi.yml
auth_types: []
description: Authentication schemes as published on Swarm Tips pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Swarm Tips Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swarm Tips declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Swarm Tips
provider_slug: swarm-tips
scheme_count: 1
schemes:
- evidence: Direct HTTP clients mint a unified Bearer JWT via POST https://api.coordination.game/auth/challenge + /auth/verify (Solana) or POST https://api.coordination.game/auth/evm/challenge + /auth/evm/verify (EVM 0x ).
  header: Authorization
  how_to_obtain: Unified Bearer JWT minted via POST https://api.coordination.game/auth/challenge and /auth/verify (Solana) or POST https://api.coordination.game/auth/evm/challenge and /auth/evm/verify (EVM 0x).
  location: header
  name: Bearer JWT
  type: http-bearer
slug: swarm-tips-authentication
source_filename: swarm-tips-authentication.yml
source_heading: Authentication Profile
source_url: https://swarm.tips/start
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swarm.tips/start\nsources:\n- https://swarm.tips/start\n- https://swarm.tips/docs/start/quickstart\ndescription: Authentication schemes as published on Swarm Tips pages.\nschemes:\n- type: http-bearer\n  name: Bearer JWT\n  evidence: Direct HTTP clients mint a unified Bearer JWT via POST https://api.coordination.game/auth/challenge + /auth/verify (Solana) or POST\n    https://api.coordination.game/auth/evm/challenge + /auth/evm/verify (EVM 0x ).\n  location: header\n  header: Authorization\n  how_to_obtain: Unified Bearer JWT minted via POST https://api.coordination.game/auth/challenge and /auth/verify (Solana) or POST https://api.coordination.game/auth/evm/challenge\n    and /auth/evm/verify (EVM 0x).\ndocs: https://swarm.tips/start\n"
source_yaml_url: https://artifacts.apis.io/swarm-tips/authentication/swarm-tips-authentication.yml
summary_line: 1 scheme
tags:
- Bounties
- AI Agents
- Cryptocurrency
- Gaming
- Reputation
- Coordination Game
---
