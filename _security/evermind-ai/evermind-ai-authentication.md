---
anonymous_access: false
api_key_in: []
api_specs:
- filename: evermind-ai-health-api-openapi.yml
  format: yaml
  label: EverMind Health API
  slug: evermind-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-health-api-openapi.yml
- filename: evermind-ai-metrics-api-openapi.yml
  format: yaml
  label: EverMind Metrics API
  slug: evermind-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-metrics-api-openapi.yml
- filename: evermind-ai-ome-api-openapi.yml
  format: yaml
  label: EverMind Ome API
  slug: evermind-ai-ome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-ome-api-openapi.yml
- filename: evermind-ai-storage-api-openapi.yml
  format: yaml
  label: EverMind Storage API
  slug: evermind-ai-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-storage-api-openapi.yml
- filename: evermind-ai-tasks-api-openapi.yml
  format: yaml
  label: EverMind Tasks API
  slug: evermind-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-tasks-api-openapi.yml
- filename: evermind-ai-knowledge-api-openapi.yml
  format: yaml
  label: EverMind Knowledge API
  slug: evermind-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-knowledge-api-openapi.yml
- filename: evermind-ai-memory-api-openapi.yml
  format: yaml
  label: EverMind Memory API
  slug: evermind-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evermind-ai/openapi/evermind-ai-memory-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: EverMind Authentication
name_suffix: Authentication
oauth_flows: []
overview: EverMind secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: EverMind
provider_slug: evermind-ai
scheme_count: 1
schemes:
- description: 'API key issued by EverOS, sent as `Authorization: Bearer <api_key>`.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/evermind-ai-everos-cloud-openapi.yml
  type: http
slug: evermind-ai-authentication
source_filename: evermind-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/evermind-ai-everos-cloud-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key issued by EverOS, sent as `Authorization: Bearer <api_key>`.'\n  sources:\n  - openapi/evermind-ai-everos-cloud-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/evermind-ai/authentication/evermind-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Memory
- Long-Term Memory
- MCP
- Open Source
- Knowledge Base
---
