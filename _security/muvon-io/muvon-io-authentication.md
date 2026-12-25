---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Muvon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Muvon declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Muvon
provider_slug: muvon-io
scheme_count: 3
schemes:
- api: OctoHub API
  applies_to:
  - /v1/completions
  - /v1/chat/completions
  - /v1/embeddings
  - WebSocket handshake
  description: 'Client API key issued via the admin API, sent as `Authorization: Bearer <client-api-key>`. Required even when no master key is configured.'
  name: client API key
  scheme: bearer
  type: http
- api: OctoHub API
  applies_to:
  - /v1/admin/*
  description: 'Master `api_key` set in octohub.toml, sent as `Authorization: Bearer <master-key>`. Requests without a valid master key return 401; admin endpoints are unavailable when no master key is configured.'
  name: master key
  scheme: bearer
  type: http
- api: Octocode MCP Server
  description: Self-hosted local MCP server (stdio by default); no authentication scheme documented. Upstream embedding/LLM provider keys are supplied via environment variables (doc/API_KEYS.md).
  type: none
slug: muvon-io-authentication
source_filename: muvon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Muvon authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/Muvon/octohub/blob/master/API.md\ndocs: https://github.com/Muvon/octohub/blob/master/API.md#authentication\nschemes:\n- api: OctoHub API\n  type: http\n  scheme: bearer\n  name: client API key\n  applies_to: [/v1/completions, /v1/chat/completions, /v1/embeddings, WebSocket handshake]\n  description: 'Client API key issued via the admin API, sent as `Authorization: Bearer <client-api-key>`. Required even when no master key is configured.'\n- api: OctoHub API\n  type: http\n  scheme: bearer\n  name: master key\n  applies_to: [/v1/admin/*]\n  description: 'Master `api_key` set in octohub.toml, sent as `Authorization: Bearer <master-key>`. Requests without a valid master key return 401; admin endpoints are unavailable when no master key is configured.'\n- api: Octocode MCP Server\n  type: none\n  description: 'Self-hosted local MCP server (stdio by default); no authentication scheme\
  \ documented. Upstream embedding/LLM provider keys are supplied via environment variables (doc/API_KEYS.md).'\nnote: Both products are self-hosted; there is no Muvon-operated endpoint.\n"
source_yaml_url: https://artifacts.apis.io/muvon-io/authentication/muvon-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Model Context Protocol
- Code Search
- Semantic Search
- AI Agents
- Open Source
- Developer Tools
---
