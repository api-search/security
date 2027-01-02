---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hashgrid-ai-collections-api-openapi.yml
  format: yaml
  label: Hashgrid Collections API
  slug: hashgrid-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-collections-api-openapi.yml
- filename: hashgrid-ai-grants-api-openapi.yml
  format: yaml
  label: Hashgrid Grants API
  slug: hashgrid-ai-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-grants-api-openapi.yml
- filename: hashgrid-ai-items-api-openapi.yml
  format: yaml
  label: Hashgrid Items API
  slug: hashgrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-items-api-openapi.yml
- filename: hashgrid-ai-queries-api-openapi.yml
  format: yaml
  label: Hashgrid Queries API
  slug: hashgrid-ai-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-queries-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hashgrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hashgrid secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Hashgrid
provider_slug: hashgrid-ai
scheme_count: 1
schemes:
- description: Your access key, sk-hg-…
  name: key
  scheme: bearer
  sources:
  - openapi/hashgrid-ai-index-api-openapi.yml
  type: http
slug: hashgrid-ai-authentication
source_filename: hashgrid-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://index.hashgrid.ai/api/docs\n- openapi/hashgrid-ai-index-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  description: Your access key, sk-hg-…\n  sources:\n  - openapi/hashgrid-ai-index-api-openapi.yml\ndocs: https://index.hashgrid.ai/api/docs\nnotes:\n- 'Access keys (sk-hg-…) are sent as Authorization: Bearer on every request; a request without a working key gets 401.'\n- In a browser signed in to Index, the session cookie works instead.\n- MCP uses the same bearer key; OAuth sign-in for claude.ai custom connectors is not offered yet.\n- Hashgrid DNA uses its own per-grid keys (hg-…).\n"
source_yaml_url: https://artifacts.apis.io/hashgrid-ai/authentication/hashgrid-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Search
- Semantic Search
- AI Agents
- MCP
- LLM
- Data Processing
- Developer Tools
---
