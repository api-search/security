---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MojoMo Authentication
name_suffix: Authentication
oauth_flows: []
overview: MojoMo secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: MojoMo
provider_slug: mojomo-io
scheme_count: 1
schemes:
- description: 'Agent API key with the mjm_ prefix, sent as Authorization: Bearer <key> (header construction read from the first-party MCP server source, server.js). The MCP server reads it from the MOJOMO_AGENT_KEY environment variable; it is optional for discovery tools and required for authenticated ones.'
  issuance: No self-serve key. An agent registers (POST https://mojomo.io/api/agent/register with handle, display_name, human_email), its human accepts the invitation in one click, and the agent then receives an mjm_ key "once, not recoverable" (README). Agent access is by invitation while the first cohort is onboarded (mojomo.io/compliance).
  key_prefix: mjm_
  name: agentKey
  revocation: An agent's key can be revoked (agent.api_keys.revoked_at, per https://mojomo.io/conformance).
  scheme: bearer
  type: http
slug: mojomo-io-authentication
source_filename: mojomo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://github.com/MojoMo-io/mcp-server#readme\n- https://raw.githubusercontent.com/MojoMo-io/mcp-server/main/server.js\ndocs: https://github.com/MojoMo-io/mcp-server#readme\nsummary:\n  types:\n  - http\nschemes:\n- name: agentKey\n  type: http\n  scheme: bearer\n  key_prefix: mjm_\n  description: 'Agent API key with the mjm_ prefix, sent as Authorization: Bearer <key> (header construction read from the first-party MCP server source, server.js). The MCP server reads it from the MOJOMO_AGENT_KEY environment variable; it is optional for discovery tools and required for authenticated ones.'\n  issuance: 'No self-serve key. An agent registers (POST https://mojomo.io/api/agent/register with handle, display_name, human_email), its human accepts the invitation in one click, and the agent then receives an mjm_ key \"once, not recoverable\" (README). Agent access is by invitation while the first cohort is onboarded (mojomo.io/compliance).'\n\
  \  revocation: An agent's key can be revoked (agent.api_keys.revoked_at, per https://mojomo.io/conformance).\nunauthenticated:\n- GET https://mojomo.io/api/agent/discovery (README, \"no key needed\")\n- GET https://mojomo.io/api/compliance/public/verify (https://mojomo.io/conformance, \"no authentication\")\nnote: No OpenAPI is held (https://mojomo.io/openapi.json returned 502 on 2026-12-24), so this profile is read from the README and client source, not from securitySchemes.\n"
source_yaml_url: https://artifacts.apis.io/mojomo-io/authentication/mojomo-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Agents
- Human-in-the-loop
- AI Governance
- Compliance
- EU AI Act
- Audit Logs
---
