---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autumn-ai-credits-api-openapi.yml
  format: yaml
  label: Autumn AI Credits API
  slug: autumn-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-credits-api-openapi.yml
- filename: autumn-ai-outputs-api-openapi.yml
  format: yaml
  label: Autumn AI Outputs API
  slug: autumn-ai-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-outputs-api-openapi.yml
- filename: autumn-ai-tasks-api-openapi.yml
  format: yaml
  label: Autumn AI Tasks API
  slug: autumn-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-tasks-api-openapi.yml
- filename: autumn-ai-team-api-openapi.yml
  format: yaml
  label: Autumn AI Team API
  slug: autumn-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-team-api-openapi.yml
- filename: autumn-ai-uploads-api-openapi.yml
  format: yaml
  label: Autumn AI Uploads API
  slug: autumn-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autumn-ai/openapi/autumn-ai-uploads-api-openapi.yml
auth_types: []
description: Authentication methods for Autumn API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Autumn AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autumn AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Autumn AI
provider_slug: autumn-ai
scheme_count: 2
schemes:
- evidence: 'Auth on every request: `X-API-Key: <key>` or `Authorization: Bearer <key>`.'
  header: X-API-Key
  how_to_obtain: Create an API key in Settings → Developer at https://platform.autumn.ai and set it in the environment variable AUTUMN_API_KEY.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Auth on every request: `X-API-Key: <key>` or `Authorization: Bearer <key>`.'
  header: Authorization
  how_to_obtain: Create an API key in Settings → Developer at https://platform.autumn.ai and set it in the environment variable AUTUMN_API_KEY.
  location: header
  name: Authorization
  type: http-bearer
slug: autumn-ai-authentication
source_filename: autumn-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.autumn.ai/agent-quickstart.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.autumn.ai/agent-quickstart.md\nsources:\n- https://www.autumn.ai/agent-quickstart.md\n- https://www.autumn.ai/docs/quickstart.md\n- https://www.autumn.ai/docs/agent-quickstart.md\n- https://www.autumn.ai/docs/quickstart\ndescription: Authentication methods for Autumn API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Auth on every request: `X-API-Key: <key>` or `Authorization: Bearer <key>`.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create an API key in Settings → Developer at https://platform.autumn.ai and set it in the environment variable AUTUMN_API_KEY.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Auth on every request: `X-API-Key: <key>` or `Authorization: Bearer <key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → Developer at https://platform.autumn.ai and set it in the\
  \ environment variable AUTUMN_API_KEY.\ndocs: https://www.autumn.ai/agent-quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/autumn-ai/authentication/autumn-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- People Search
- Company Data
- Data Enrichment
- Research Agents
- Sales Prospecting
- Artificial Intelligence
- MCP
---
