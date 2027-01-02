---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: praxos-environment-api-openapi.yml
  format: yaml
  label: Praxos Environment API
  slug: praxos-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-environment-api-openapi.yml
- filename: praxos-extract-api-openapi.yml
  format: yaml
  label: Praxos Extract API
  slug: praxos-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-extract-api-openapi.yml
- filename: praxos-ontology-api-openapi.yml
  format: yaml
  label: Praxos Ontology API
  slug: praxos-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-ontology-api-openapi.yml
- filename: praxos-search-api-openapi.yml
  format: yaml
  label: Praxos Search API
  slug: praxos-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-search-api-openapi.yml
- filename: praxos-sources-api-openapi.yml
  format: yaml
  label: Praxos Sources API
  slug: praxos-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praxos/openapi/praxos-sources-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Praxos Authentication
name_suffix: Authentication
oauth_flows: []
overview: Praxos secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Praxos
provider_slug: praxos
scheme_count: 2
schemes:
- description: API key for authentication
  docs_note: 'Docs: "Use the header key `api-key`"; keys start with prx_ and are shown on the Account page of the data.praxos.ai dashboard (no longer resolving 2026-12-23).'
  in: header
  name: ApiKeyAuth
  parameter: API-key
  sources:
  - openapi/praxos-knowledge-graph-openapi.yml
  type: apiKey
- description: Per-tool device token (prefixes such as pxcc_ for Claude Code, pxgm_ for Gemini CLI) minted by the Praxos app and stored in the shipper config; the installer prompts for it or takes -t TOKEN.
  name: PraxosDeviceToken
  sources:
  - https://get.mypraxos.com/install.sh
  surface: Praxos MCP Server (local stdio)
  type: apiKey
slug: praxos-authentication
source_filename: praxos-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/praxosAi/docs/blob/main/api-reference/authentication.mdx\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: API-key\n  description: API key for authentication\n  sources:\n  - openapi/praxos-knowledge-graph-openapi.yml\n  docs_note: 'Docs: \"Use the header key `api-key`\"; keys start with prx_ and are shown on the Account page of the data.praxos.ai dashboard (no longer resolving 2026-12-23).'\n- name: PraxosDeviceToken\n  type: apiKey\n  surface: Praxos MCP Server (local stdio)\n  description: Per-tool device token (prefixes such as pxcc_ for Claude Code, pxgm_ for Gemini CLI) minted by the Praxos app and stored in the shipper config; the installer prompts for it or takes -t TOKEN.\n  sources:\n  - https://get.mypraxos.com/install.sh\ndocs: https://github.com/praxosAi/docs/blob/main/api-reference/authentication.mdx\ndocs_also:\n\
  - https://github.com/praxosAi/docs/blob/main/api-key.mdx\n"
source_yaml_url: https://artifacts.apis.io/praxos/authentication/praxos-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Team Messaging
- Collaboration
- AI Agents
- AI Memory
- Knowledge Graph
- MCP
- Coding Agents
- Productivity
---
