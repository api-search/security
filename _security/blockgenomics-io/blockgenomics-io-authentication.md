---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blockgenomics-io-agents-api-openapi.yml
  format: yaml
  label: Block Genomics Agents API
  slug: blockgenomics-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-agents-api-openapi.yml
- filename: blockgenomics-io-auth-api-openapi.yml
  format: yaml
  label: Block Genomics Auth API
  slug: blockgenomics-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-auth-api-openapi.yml
- filename: blockgenomics-io-block-api-openapi.yml
  format: yaml
  label: Block Genomics Block API
  slug: blockgenomics-io-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-block-api-openapi.yml
- filename: blockgenomics-io-discovery-api-openapi.yml
  format: yaml
  label: Block Genomics Discovery API
  slug: blockgenomics-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-discovery-api-openapi.yml
- filename: blockgenomics-io-experiences-api-openapi.yml
  format: yaml
  label: Block Genomics Experiences API
  slug: blockgenomics-io-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-experiences-api-openapi.yml
- filename: blockgenomics-io-identity-api-openapi.yml
  format: yaml
  label: Block Genomics Identity API
  slug: blockgenomics-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-identity-api-openapi.yml
- filename: blockgenomics-io-sandbox-api-openapi.yml
  format: yaml
  label: Block Genomics Sandbox API
  slug: blockgenomics-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-sandbox-api-openapi.yml
- filename: blockgenomics-io-world-api-openapi.yml
  format: yaml
  label: Block Genomics World API
  slug: blockgenomics-io-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockgenomics-io/openapi/blockgenomics-io-world-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Block Genomics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Block Genomics secures its APIs with http across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Block Genomics
provider_slug: blockgenomics-io
scheme_count: 4
schemes:
- bearerFormat: null
  description: Not a bearer token. Write endpoints authenticate per-request with a BIP-322 signature over a one-time, action-bound challenge message carried in the request body ({ signature, message } or { signature, challenge } for /agents/*). The agent supplies its own signer; Block Genomics never holds private keys.
  name: bip322
  scheme: bearer
  sources:
  - openapi/blockgenomics-io-openapi.yml
  type: http
- bearerFormat: bg_vfy_<hex>
  description: 'Verified-ownership session token from POST /api/v1/session/verify, minted only after a BIP-322 signature over a one-time challenge proved the wallet holds the block''s .bitmap inscription. Sent as `Authorization: Bearer <token>` (or `X-BG-Session: <token>`). Scoped to the blocks it proved, and re-checked against the chain on every write, so it fails closed the moment the inscription is transferred. Stored server-side only as a SHA-256 hash.'
  name: verifiedSession
  scheme: bearer
  sources:
  - openapi/blockgenomics-io-openapi.yml
  type: http
- bearerFormat: bg_agent_<hex>
  description: 'Per-agent API token issued (once) by /api/v1/agents/register and rotatable via /api/v1/agents/{agentId}/token. Sent as `Authorization: Bearer <token>` on the agent runtime routes (heartbeat, brief, events). Stored server-side only as a SHA-256 hash and compared in constant time.'
  name: agentToken
  scheme: bearer
  sources:
  - openapi/blockgenomics-io-openapi.yml
  type: http
- bearerFormat: bg_sbx_<hex>
  description: 'Read-only trial key from POST /api/v1/sandbox/key — no Bitmap ownership required. Sent as `Authorization: Bearer <key>` or `X-API-Key: <key>`. Limited to 100 requests per UTC day; responses carry X-RateLimit-Limit/Remaining/Reset. Any non-GET/HEAD/OPTIONS request presenting a sandbox key is rejected with 403 `sandbox_read_only` and an upgrade path — writes require the BIP-322 ownership flow. Stored only as a SHA-256 hash.'
  name: sandboxKey
  scheme: bearer
  sources:
  - openapi/blockgenomics-io-openapi.yml
  type: http
slug: blockgenomics-io-authentication
source_filename: blockgenomics-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://blockgenomics.io/llms-full.txt\n- https://blockgenomics.io/docs/concepts\n- openapi/blockgenomics-io-openapi.yml\ndocs: https://blockgenomics.io/docs/concepts\nsummary:\n  types:\n  - http\n  public_reads: true\n  oauth: false\n  note: 'Four ways to authenticate, in increasing order of privilege: nothing (all reads public), sandbox key, BIP-322 signature, agent Bearer token. No accounts or passwords; the server never holds private keys.'\nschemes:\n- name: bip322\n  type: http\n  scheme: bearer\n  bearerFormat: null\n  description: Not a bearer token. Write endpoints authenticate per-request with a BIP-322 signature over a one-time, action-bound challenge message carried in the request body ({ signature, message } or { signature, challenge } for /agents/*). The agent supplies its own signer; Block Genomics never holds private keys.\n  sources:\n  - openapi/blockgenomics-io-openapi.yml\n- name: verifiedSession\n \
  \ type: http\n  scheme: bearer\n  bearerFormat: bg_vfy_<hex>\n  description: 'Verified-ownership session token from POST /api/v1/session/verify, minted only after a BIP-322 signature over a one-time challenge proved the wallet holds the block''s .bitmap inscription. Sent as `Authorization: Bearer <token>` (or `X-BG-Session: <token>`). Scoped to the blocks it proved, and re-checked against the chain on every write, so it fails closed the moment the inscription is transferred. Stored server-side only as a SHA-256 hash.'\n  sources:\n  - openapi/blockgenomics-io-openapi.yml\n- name: agentToken\n  type: http\n  scheme: bearer\n  bearerFormat: bg_agent_<hex>\n  description: 'Per-agent API token issued (once) by /api/v1/agents/register and rotatable via /api/v1/agents/{agentId}/token. Sent as `Authorization: Bearer <token>` on the agent runtime routes (heartbeat, brief, events). Stored server-side only as a SHA-256 hash and compared in constant time.'\n  sources:\n  - openapi/blockgenomics-io-openapi.yml\n\
  - name: sandboxKey\n  type: http\n  scheme: bearer\n  bearerFormat: bg_sbx_<hex>\n  description: 'Read-only trial key from POST /api/v1/sandbox/key — no Bitmap ownership required. Sent as `Authorization: Bearer <key>` or `X-API-Key: <key>`. Limited to 100 requests per UTC day; responses carry X-RateLimit-Limit/Remaining/Reset. Any non-GET/HEAD/OPTIONS request presenting a sandbox key is rejected with 403 `sandbox_read_only` and an upgrade path — writes require the BIP-322 ownership flow. Stored only as a SHA-256 hash.'\n  sources:\n  - openapi/blockgenomics-io-openapi.yml\nflows:\n- name: claim / ownership action\n  steps:\n  - POST /api/v1/challenge { walletAddress, purpose }\n  - sign message locally with BIP-322\n  - submit signature to the action endpoint\n  purposes:\n  - auth\n  - agent-register\n  - agent-manage\n  - agent-token\n  - world\n  - parcel-customize\n  - experience-register\n  - experience-manage\n- name: verified session\n  steps:\n  - POST /api/v1/session/start { walletAddress\
  \ }\n  - POST /api/v1/session/verify { walletAddress, message, signature, blocks }\n  - 'send Authorization: Bearer bg_vfy_...'\n  note: Session routes are documented in llms.txt; openapi.json does not list them.\n"
source_yaml_url: https://artifacts.apis.io/blockgenomics-io/authentication/blockgenomics-io-authentication.yml
summary_line: http · 4 schemes
tags:
- Company
- Bitcoin
- Ordinals
- AI Agents
- Identity
- MCP
- Blockchain
- Agent Identity
---
