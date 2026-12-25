---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: slashml-ai-batch-operations-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Batch Operations API
  slug: slashml-ai-batch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-batch-operations-api-openapi.yml
- filename: slashml-ai-consolidation-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Consolidation API
  slug: slashml-ai-consolidation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-consolidation-api-openapi.yml
- filename: slashml-ai-embodied-robotics-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Embodied Robotics API
  slug: slashml-ai-embodied-robotics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-embodied-robotics-api-openapi.yml
- filename: slashml-ai-health-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Health API
  slug: slashml-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-health-api-openapi.yml
- filename: slashml-ai-mem0-compatible-memories-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Mem0-Compatible Memories API
  slug: slashml-ai-mem0-compatible-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-mem0-compatible-memories-api-openapi.yml
- filename: slashml-ai-ml-native-engine-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) / ml Native Engine API
  slug: slashml-ai-ml-native-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-ml-native-engine-api-openapi.yml
- filename: slashml-ai-platform-control-plane-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Platform Control Plane API
  slug: slashml-ai-platform-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-platform-control-plane-api-openapi.yml
- filename: slashml-ai-redaction-per-agent-access-control-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Redaction & Per-Agent Access Control API
  slug: slashml-ai-redaction-per-agent-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-redaction-per-agent-access-control-api-openapi.yml
- filename: slashml-ai-stateful-decisions-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Stateful Decisions API
  slug: slashml-ai-stateful-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-stateful-decisions-api-openapi.yml
- filename: slashml-ai-swarm-memory-guardrails-api-openapi.yml
  format: yaml
  label: SlashML (/ ml) Swarm Memory & Guardrails API
  slug: slashml-ai-swarm-memory-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashml-ai/openapi/slashml-ai-swarm-memory-guardrails-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: SlashML (/ ml) Authentication
name_suffix: Authentication
oauth_flows: []
overview: SlashML (/ ml) secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SlashML (/ ml)
provider_slug: slashml-ai
scheme_count: 4
schemes:
- description: 'Pass `Authorization: Bearer $SLASHML_API_KEY`. Workspace root keys are prefixed sml_live_ and are created in the console at https://app.slashml.ai (Google/GitHub OAuth or work email) or via the CLI work-email OTP flow (npx -y @slashml/memory@latest --signup / --verify).'
  key_prefixes:
  - kind: workspace root API key
    prefix: sml_live_
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/slashml-ai-openapi.yml
  - https://docs.slashml.ai/llms.txt
  type: http
- description: 'Pass `Authorization: Token $SLASHML_API_KEY`'
  in: header
  name: TokenAuth
  parameter: Authorization
  sources:
  - openapi/slashml-ai-openapi.yml
  type: apiKey
- description: Short-lived scoped delegation tokens (sml_st_*) minted via POST /v1/agents/{agent_id}/tokens (operationId mintAgentToken), pinned to agent_id, tier (coordinator|worker), run_id, project_id, user_id, access_mode, redact_policy and ttl_seconds. Strict server-side non-escalation; revocation via revokeAgentTokens / revokeAllAgentTokens takes effect immediately and revoked calls fail with HTTP 401.
  key_prefixes:
  - kind: delegated coordinator/worker token
    prefix: sml_st_
  name: DelegatedSwarmToken
  scheme: bearer
  sources:
  - https://docs.slashml.ai/swarms/tokens-and-revocation/
  type: http
- applies_to: remote MCP endpoints https://api.slashml.ai/mcp and https://api.slashml.ai/robotics/mcp (not declared in the REST OpenAPI)
  description: Remote Streamable HTTP MCP supports OAuth 2.1 + PKCE or a Bearer token. Docs cite OAuth 2.1 discovery and Dynamic Client Registration (RFC 8414 / RFC 7591) at https://api.slashml.ai/.well-known/oauth-authorization-server, with authorization at https://app.slashml.ai/oauth/authorize. No OAuth scope list is published.
  name: RemoteMcpOAuth
  sources:
  - https://docs.slashml.ai/llms.txt
  - https://docs.slashml.ai/getting-started/mcp-and-hooks/
  type: oauth2
slug: slashml-ai-authentication
source_filename: slashml-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.slashml.ai/llms.txt\ndocs: https://docs.slashml.ai/swarms/tokens-and-revocation/\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'Pass `Authorization: Bearer $SLASHML_API_KEY`. Workspace root keys are prefixed sml_live_ and are created in the console at https://app.slashml.ai (Google/GitHub OAuth or work email) or via the CLI work-email OTP flow (npx -y @slashml/memory@latest --signup / --verify).'\n  key_prefixes:\n  - prefix: sml_live_\n    kind: workspace root API key\n  sources:\n  - openapi/slashml-ai-openapi.yml\n  - https://docs.slashml.ai/llms.txt\n- name: TokenAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Pass `Authorization: Token $SLASHML_API_KEY`'\n  sources:\n  - openapi/slashml-ai-openapi.yml\n- name: DelegatedSwarmToken\n  type: http\n  scheme: bearer\n\
  \  description: 'Short-lived scoped delegation tokens (sml_st_*) minted via POST /v1/agents/{agent_id}/tokens (operationId mintAgentToken), pinned to agent_id, tier (coordinator|worker), run_id, project_id, user_id, access_mode, redact_policy and ttl_seconds. Strict server-side non-escalation; revocation via revokeAgentTokens / revokeAllAgentTokens takes effect immediately and revoked calls fail with HTTP 401.'\n  key_prefixes:\n  - prefix: sml_st_\n    kind: delegated coordinator/worker token\n  sources:\n  - https://docs.slashml.ai/swarms/tokens-and-revocation/\n- name: RemoteMcpOAuth\n  type: oauth2\n  applies_to: remote MCP endpoints https://api.slashml.ai/mcp and https://api.slashml.ai/robotics/mcp (not declared in the REST OpenAPI)\n  description: 'Remote Streamable HTTP MCP supports OAuth 2.1 + PKCE or a Bearer token. Docs cite OAuth 2.1 discovery and Dynamic Client Registration (RFC 8414 / RFC 7591) at https://api.slashml.ai/.well-known/oauth-authorization-server, with authorization\
  \ at https://app.slashml.ai/oauth/authorize. No OAuth scope list is published.'\n  sources:\n  - https://docs.slashml.ai/llms.txt\n  - https://docs.slashml.ai/getting-started/mcp-and-hooks/\nagent_identity:\n  header: X-SlashML-Agent-Id\n  note: Trusted backend orchestrators set X-SlashML-Agent-Id server-side, or issue agent-scoped keys with lock_policy true; the header is ignored when authenticated with sml_st_* tokens.\n  docs: https://docs.slashml.ai/redaction/agent-access/\n"
source_yaml_url: https://artifacts.apis.io/slashml-ai/authentication/slashml-ai-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- AI Agents
- Agent Memory
- Context Engineering
- Model Context Protocol
- Redaction
- Code Search
- Developer Tools
---
