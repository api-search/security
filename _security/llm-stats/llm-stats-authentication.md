---
anonymous_access: false
api_key_in: []
api_specs:
- filename: llm-stats-account-api-openapi.yml
  format: yaml
  label: LLM Stats Account API
  slug: llm-stats-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-account-api-openapi.yml
- filename: llm-stats-benchmarks-api-openapi.yml
  format: yaml
  label: LLM Stats Benchmarks API
  slug: llm-stats-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-benchmarks-api-openapi.yml
- filename: llm-stats-changes-api-openapi.yml
  format: yaml
  label: LLM Stats Changes API
  slug: llm-stats-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-changes-api-openapi.yml
- filename: llm-stats-models-api-openapi.yml
  format: yaml
  label: LLM Stats Models API
  slug: llm-stats-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-models-api-openapi.yml
- filename: llm-stats-rankings-api-openapi.yml
  format: yaml
  label: LLM Stats Rankings API
  slug: llm-stats-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-rankings-api-openapi.yml
- filename: llm-stats-scores-api-openapi.yml
  format: yaml
  label: LLM Stats Scores API
  slug: llm-stats-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-scores-api-openapi.yml
- filename: llm-stats-snapshots-api-openapi.yml
  format: yaml
  label: LLM Stats Snapshots API
  slug: llm-stats-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-snapshots-api-openapi.yml
- filename: llm-stats-updates-api-openapi.yml
  format: yaml
  label: LLM Stats Updates API
  slug: llm-stats-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llm-stats/openapi/llm-stats-updates-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LLM Stats Authentication
name_suffix: Authentication
oauth_flows: []
overview: LLM Stats secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LLM Stats
provider_slug: llm-stats
scheme_count: 2
schemes:
- applies_to:
  - Stats API https://api.llm-stats.com/stats/v1
  - Gateway https://gateway.llm-stats.com
  - MCP server (API-key mode)
  description: Every Stats API request is authenticated with an API key sent as a Bearer token. Keys are created in Settings -> API keys after completing the access form in the developer console, shown once, and belong to an organization (shared daily quota and burst limit). The same key works for the Stats API and the Gateway API.
  header: 'Authorization: Bearer <key>'
  key_prefixes:
  - sk_ze_
  - ze_ (older keys)
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/llm-stats-openapi.yml
  - https://docs.llm-stats.com/api-reference/authentication
  type: http
- applies_to:
  - MCP server https://mcp.llm-stats.com/mcp
  description: MCP clients discover the LLM Stats authorization server, open a browser sign-in and receive an access token; the MCP server then provisions a stable per-user API key for Stats and gateway calls. Documented only; no scopes are published.
  name: MCP OAuth
  sources:
  - https://docs.llm-stats.com/api-reference/mcp
  type: oauth2
slug: llm-stats-authentication
source_filename: llm-stats-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.llm-stats.com/api-reference/authentication\n- openapi/llm-stats-openapi.yml\ndocs: https://docs.llm-stats.com/api-reference/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  applies_to:\n  - Stats API https://api.llm-stats.com/stats/v1\n  - Gateway https://gateway.llm-stats.com\n  - MCP server (API-key mode)\n  key_prefixes:\n  - sk_ze_\n  - ze_ (older keys)\n  header: 'Authorization: Bearer <key>'\n  description: Every Stats API request is authenticated with an API key sent as a Bearer token. Keys are created\n    in Settings -> API keys after completing the access form in the developer console, shown once, and belong to\n    an organization (shared daily quota and burst limit). The same key works for the Stats API and the Gateway API.\n  sources:\n  - openapi/llm-stats-openapi.yml\n  - https://docs.llm-stats.com/api-reference/authentication\n\
  - name: MCP OAuth\n  type: oauth2\n  applies_to:\n  - MCP server https://mcp.llm-stats.com/mcp\n  description: MCP clients discover the LLM Stats authorization server, open a browser sign-in and receive an access\n    token; the MCP server then provisions a stable per-user API key for Stats and gateway calls. Documented only;\n    no scopes are published.\n  sources:\n  - https://docs.llm-stats.com/api-reference/mcp\nerrors:\n- status: 401\n  code: authentication_required\n- status: 401\n  code: invalid_api_key\n- status: 403\n  code: stats_api_access_denied\n- status: 403\n  code: stats_api_access_revoked\n"
source_yaml_url: https://artifacts.apis.io/llm-stats/authentication/llm-stats-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Large Language Models
- Benchmarks
- Leaderboards
- AI Model Pricing
- MCP
- Evaluation
---
