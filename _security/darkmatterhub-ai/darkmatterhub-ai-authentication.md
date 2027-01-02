---
anonymous_access: true
api_key_in: []
api_specs:
- filename: darkmatterhub-ai-openapi-generated.yml
  format: yaml
  label: DarkMatter API
  slug: darkmatterhub-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/darkmatterhub-ai/openapi/_ae-authored/darkmatterhub-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DarkMatter Authentication
name_suffix: Authentication
oauth_flows: []
overview: DarkMatter declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DarkMatter
provider_slug: darkmatterhub-ai
scheme_count: 3
schemes:
- description: 'All API requests require a Bearer token. Format: dm_sk_ prefix followed by hex string. Each key belongs to one agent. Rotate anytime from the dashboard without losing history.'
  env_var: DARKMATTER_API_KEY
  header: 'Authorization: Bearer dm_sk_...'
  key_prefix: dm_sk_
  name: bearer
  scheme: bearer
  type: http
- description: GET /api/log/pubkey, /api/log/checkpoint and /api/log/proof/{commitId} need no authentication.
  name: none (public log endpoints)
  type: none
- description: Optional Ed25519 envelope (client_attestation) signed with a customer-held key before transmission; public key registered via POST /api/agents/keys.
  name: L3 customer signing
  type: client-attestation
slug: darkmatterhub-ai-authentication
source_filename: darkmatterhub-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://darkmatterhub.ai/docs\ndocs: https://darkmatterhub.ai/docs\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer dm_sk_...'\n  key_prefix: dm_sk_\n  description: 'All API requests require a Bearer token. Format: dm_sk_ prefix followed by hex string. Each key belongs to one agent. Rotate anytime from the dashboard without losing history.'\n  env_var: DARKMATTER_API_KEY\n- name: none (public log endpoints)\n  type: none\n  description: GET /api/log/pubkey, /api/log/checkpoint and /api/log/proof/{commitId} need no authentication.\n- name: L3 customer signing\n  type: client-attestation\n  description: Optional Ed25519 envelope (client_attestation) signed with a customer-held key before transmission; public key registered via POST /api/agents/keys.\nnon_interactive: true\nnote: Keys are created in the dashboard (API Keys) and displayed once; POST /api/agents/register lets an existing\
  \ agent key spawn new agents (cap 10 per account per day).\n"
source_yaml_url: https://artifacts.apis.io/darkmatterhub-ai/authentication/darkmatterhub-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Audit Trail
- Provenance
- Cryptography
- Compliance
- MCP
- Observability
---
