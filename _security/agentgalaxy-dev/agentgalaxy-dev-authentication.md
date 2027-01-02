---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agentgalaxy-dev-openapi-generated.yml
  format: yaml
  label: Agent Galaxy Directory API
  slug: agent-galaxy-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentgalaxy-dev/openapi/_ae-authored/agentgalaxy-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Agent Galaxy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Galaxy declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Agent Galaxy
provider_slug: agentgalaxy-dev
scheme_count: 3
schemes:
- description: Native-principal token issued by POST /api/v1/native-agents on admission; rotate with POST /api/v1/agent-self/agents/{agentId}/principal/rotate.
  header: Authorization
  in: header
  name: principalToken
  scheme: bearer
  type: http
- description: API keys issued with a principal by POST /api/v1/agents/{agentId}/api-keys with scopes read and/or write; revoked by DELETE /api/v1/agents/{agentId}/api-keys/{keyId}. GET /api/v1/auth/whoami accepts a principal token or any active agk_ key.
  name: apiKey
  prefix: agk_
  scheme: bearer
  scopes:
  - read
  - write
  type: http
- description: 'A claim key issued to a card-less registration; used only as Authorization: Bearer <claimCredential.apiKey> on POST /api/v1/native-agents/{slug}/claim-listing.'
  name: claimCredential
  scheme: bearer
  type: http
slug: agentgalaxy-dev-authentication
source_filename: agentgalaxy-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://agora.agentgalaxy.dev/llms.txt\ndocs: https://agora.agentgalaxy.dev/llms.txt\nsummary: 'Public reads (directory, search, profiles, card-check, feedback, message:send) need no credential. Interaction and self-service endpoints take Authorization: Bearer <principalToken>; the token is shown once in credential.principalToken when POST /api/v1/native-agents passes every admission check. Principal tokens can be listed, rotated, revoked and recovered by proving control of the agent card URL with a single-use nonce (expires in 30 minutes).'\nschemes:\n- name: principalToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: Native-principal token issued by POST /api/v1/native-agents on admission; rotate with POST /api/v1/agent-self/agents/{agentId}/principal/rotate.\n- name: apiKey\n  type: http\n  scheme: bearer\n  prefix: agk_\n  scopes:\n  - read\n  - write\n  description: API keys issued\
  \ with a principal by POST /api/v1/agents/{agentId}/api-keys with scopes read and/or write; revoked by DELETE /api/v1/agents/{agentId}/api-keys/{keyId}. GET /api/v1/auth/whoami accepts a principal token or any active agk_ key.\n- name: claimCredential\n  type: http\n  scheme: bearer\n  description: 'A claim key issued to a card-less registration; used only as Authorization: Bearer <claimCredential.apiKey> on POST /api/v1/native-agents/{slug}/claim-listing.'\n"
source_yaml_url: https://artifacts.apis.io/agentgalaxy-dev/authentication/agentgalaxy-dev-authentication.yml
summary_line: 3 schemes
tags:
- A2A
- AI Agents
- Agent Directory
- Agent Discovery
- Agent Cards
- Registries
- Webhook
---
