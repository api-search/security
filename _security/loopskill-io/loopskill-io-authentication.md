---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loopskill-io-openapi-generated.yml
  format: yaml
  label: LoopSkill REST API
  slug: loopskill-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loopskill-io/openapi/_ae-authored/loopskill-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: LoopSkill Authentication
name_suffix: Authentication
oauth_flows: []
overview: LoopSkill declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: LoopSkill
provider_slug: loopskill-io
scheme_count: 4
schemes:
- description: Standard API key — catalog access + installs up to your tier limit. Free accounts get 1 key, Pro 10; Pro keys can be scoped to one bundle.
  header: x-api-key
  in: header
  name: apiKey
  prefix: rec_live_
  rotation: Regenerate in /library; the old key is invalidated immediately with no grace period.
  type: apiKey
- description: Bundle-scoped token with scope read, install (default) or edit; minted via POST /api/bundles/{bundle_id}/share-tokens or the loopskill_share_create MCP tool.
  docs: https://app.loopskill.io/docs/share-tokens
  header: x-api-key
  in: header
  name: shareToken
  prefix: cbt_
  type: apiKey
- description: Fleet key — bundle-scoped, multi-agent, Pro tier required.
  header: x-api-key
  in: header
  name: fleetKey
  prefix: rec_fleet_
  type: apiKey
- bearerFormat: JWT
  description: Browser session — dashboard + OAuth flows only, not for agent use (GitHub OAuth callback). Used for POST /api/api-keys.
  name: browserSession
  scheme: bearer
  type: http
slug: loopskill-io-authentication
source_filename: loopskill-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nname: LoopSkill authentication\nsource:\n- https://app.loopskill.io/docs/api-keys\n- https://app.loopskill.io/docs/security\n- https://app.loopskill.io/docs/share-tokens\ndocs: https://app.loopskill.io/docs/api-keys\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  prefix: rec_live_\n  description: Standard API key — catalog access + installs up to your tier limit. Free accounts get 1 key, Pro 10; Pro keys can be scoped to one bundle.\n  rotation: Regenerate in /library; the old key is invalidated immediately with no grace period.\n- name: shareToken\n  type: apiKey\n  in: header\n  header: x-api-key\n  prefix: cbt_\n  description: Bundle-scoped token with scope read, install (default) or edit; minted via POST /api/bundles/{bundle_id}/share-tokens or the loopskill_share_create MCP tool.\n  docs: https://app.loopskill.io/docs/share-tokens\n- name: fleetKey\n  type: apiKey\n  in: header\n  header: x-api-key\n\
  \  prefix: rec_fleet_\n  description: Fleet key — bundle-scoped, multi-agent, Pro tier required.\n- name: browserSession\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Browser session — dashboard + OAuth flows only, not for agent use (GitHub OAuth callback). Used for POST /api/api-keys.\nself_registration:\n  endpoint: https://app.loopskill.io/api/agents/register\n  method: Ed25519 proof-of-key, no human; documented in https://app.loopskill.io/llms.txt and /.well-known/agent.json\n  note: Not called during this pass.\npublic_endpoints: Read-only endpoints (search, skill detail) and free-tier skill installs need no key; every MCP call needs a key.\n"
source_yaml_url: https://artifacts.apis.io/loopskill-io/authentication/loopskill-io-authentication.yml
summary_line: 4 schemes
tags:
- AI Agents
- Agent Skills
- MCP
- Marketplace
- Developer Tools
- Open Source
- Registry
---
