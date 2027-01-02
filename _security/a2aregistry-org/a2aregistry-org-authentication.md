---
anonymous_access: true
api_key_in: []
api_specs:
- filename: a2aregistry-org-a2a-registry-api-api-openapi.yml
  format: yaml
  label: A2A Registry A2A Registry API
  slug: a2aregistry-org-a2a-registry-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-a2a-registry-api-api-openapi.yml
- filename: a2aregistry-org-admin-api-openapi.yml
  format: yaml
  label: A2A Registry Admin API
  slug: a2aregistry-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-admin-api-openapi.yml
- filename: a2aregistry-org-agents-api-openapi.yml
  format: yaml
  label: A2A Registry Agents API
  slug: a2aregistry-org-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-agents-api-openapi.yml
- filename: a2aregistry-org-categories-api-openapi.yml
  format: yaml
  label: A2A Registry Categories API
  slug: a2aregistry-org-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-categories-api-openapi.yml
- filename: a2aregistry-org-health-api-openapi.yml
  format: yaml
  label: A2A Registry Health API
  slug: a2aregistry-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-health-api-openapi.yml
- filename: a2aregistry-org-stats-api-openapi.yml
  format: yaml
  label: A2A Registry Stats API
  slug: a2aregistry-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2aregistry-org/openapi/a2aregistry-org-stats-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: A2A Registry Authentication
name_suffix: Authentication
oauth_flows: []
overview: A2A Registry declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: A2A Registry
provider_slug: a2aregistry-org
scheme_count: 3
schemes:
- evidence: The OpenAPI document at https://a2aregistry.org/api/openapi.json declares no components.securitySchemes and no top-level or operation-level `security` entries. All 46 public operations (list/search agents, fetch agent, health, uptime, stats, categories, register, flag, chat, update notes) are advertised as accessible without a credential.
  scope: public endpoints
  type: none
- evidence: The provider's README (api Reference table) states "PUT /agents/{id} — Re-fetch and update agent from wellKnownURI (admin key required)". The /api/admin/* paths exist in the OpenAPI spec (admin flags, review queue, review decision, snapshot and restore), consistent with an operator-only key. The OpenAPI itself does NOT model this scheme (no securityScheme is declared and no operation carries a `security` block), so the exact header name, placement and issuance process are not specified in a machine-readable form. Treat as a documented-but-unspecified admin credential.
  in: header
  name: admin key
  required_for:
  - PUT /api/agents/{agent_id} (update_agent_agents__agent_id__put)
  - POST /api/admin/agents/{agent_id}/restore
  - GET  /api/admin/flags
  - GET  /api/admin/review
  - GET  /api/admin/agents/{agent_id}/review
  - POST /api/admin/agents/{agent_id}/review
  - GET  /api/admin/snapshot
  type: apiKey
- evidence: The README reads "DELETE /agents/{id} — Remove agent (ownership verified)". The OpenAPI document models no explicit credential for this operation; ownership is verified by the registry itself (presumably by re-fetching the agent card at its wellKnownURI and checking the caller controls that URI), which is an application-level check rather than an HTTP security scheme. Not a standards-based auth scheme.
  scope: DELETE /api/agents/{agent_id}
  type: ownership-proof
slug: a2aregistry-org-authentication
source_filename: a2aregistry-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/prassanna-ravishankar/a2a-registry/blob/main/README.md\nschemes:\n  - type: none\n    scope: public endpoints\n    evidence: >-\n      The OpenAPI document at https://a2aregistry.org/api/openapi.json declares\n      no components.securitySchemes and no top-level or operation-level\n      `security` entries. All 46 public operations (list/search agents, fetch\n      agent, health, uptime, stats, categories, register, flag, chat, update\n      notes) are advertised as accessible without a credential.\n  - type: apiKey\n    name: admin key\n    in: header\n    required_for:\n      - PUT /api/agents/{agent_id} (update_agent_agents__agent_id__put)\n      - POST /api/admin/agents/{agent_id}/restore\n      - GET  /api/admin/flags\n      - GET  /api/admin/review\n      - GET  /api/admin/agents/{agent_id}/review\n      - POST /api/admin/agents/{agent_id}/review\n      - GET  /api/admin/snapshot\n    evidence: >-\n\
  \      The provider's README (api Reference table) states \"PUT /agents/{id} —\n      Re-fetch and update agent from wellKnownURI (admin key required)\". The\n      /api/admin/* paths exist in the OpenAPI spec (admin flags, review queue,\n      review decision, snapshot and restore), consistent with an operator-only\n      key. The OpenAPI itself does NOT model this scheme (no securityScheme\n      is declared and no operation carries a `security` block), so the exact\n      header name, placement and issuance process are not specified in a\n      machine-readable form. Treat as a documented-but-unspecified admin\n      credential.\n  - type: ownership-proof\n    scope: DELETE /api/agents/{agent_id}\n    evidence: >-\n      The README reads \"DELETE /agents/{id} — Remove agent (ownership\n      verified)\". The OpenAPI document models no explicit credential for this\n      operation; ownership is verified by the registry itself (presumably by\n      re-fetching the agent card at its wellKnownURI\
  \ and checking the caller\n      controls that URI), which is an application-level check rather than an\n      HTTP security scheme. Not a standards-based auth scheme.\nnotes: >-\n  Because the OpenAPI declares no securitySchemes at all,\n  derive-authentication.py wrote nothing for this provider (\"providers with\n  auth profiles: 0\"). This file is the searched-doc overlay: it records the\n  one admin-key and one ownership-proof statements the README makes, together\n  with the honest fact that neither is represented in the contract. There is\n  no OAuth2, OIDC, mutualTLS, basic or bearer scheme on the API surface.\n"
source_yaml_url: https://artifacts.apis.io/a2aregistry-org/authentication/a2aregistry-org-authentication.yml
summary_line: 3 schemes
tags:
- A2A
- Agent Registry
- AI Agents
- Agent Discovery
- Agent Cards
- MCP
---
