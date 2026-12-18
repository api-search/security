---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: expandai-extract-api-openapi.yml
  format: yaml
  label: Expand Extract API
  slug: expandai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-extract-api-openapi.yml
- filename: expandai-fetch-api-openapi.yml
  format: yaml
  label: Expand Fetch API
  slug: expandai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-fetch-api-openapi.yml
- filename: expandai-search-api-openapi.yml
  format: yaml
  label: Expand Search API
  slug: expandai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-search-api-openapi.yml
- filename: expandai-snapshots-api-openapi.yml
  format: yaml
  label: Expand Snapshots API
  slug: expandai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-snapshots-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Expand Authentication
name_suffix: Authentication
oauth_flows: []
overview: Expand secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Expand
provider_slug: expandai
scheme_count: 3
schemes:
- description: 'HTTP API: "The `x-expand-api-key` header." Keys are created in the dashboard (https://expand.ai/settings/api-keys) and start with `xpnd_`; the raw key is shown once.'
  in: header
  name: apiKey
  parameter: x-expand-api-key
  sources:
  - openapi/expandai-openapi.yml
  - https://expand.ai/docs/authentication
  type: apiKey
- description: Dashboard session cookie declared in the OpenAPI; not documented for API use.
  in: cookie
  name: cookie
  parameter: xpnd.session_token
  sources:
  - openapi/expandai-openapi.yml
  type: apiKey
- description: 'Hosted MCP server (https://api.expand.ai/v1/mcp): "Authorization: Bearer xpnd_..." in the client config for MCP clients that cannot sign in through the browser; otherwise the hosted MCP server signs users in through a browser OAuth flow.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/expandai-openapi.yml
  - https://expand.ai/docs/authentication
  - https://expand.ai/docs/mcp-server
  type: http
slug: expandai-authentication
source_filename: expandai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://expand.ai/docs/authentication\ndocs: https://expand.ai/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\n  key_prefix: xpnd_\n  env_var: EXPAND_API_KEY\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-expand-api-key\n  description: 'HTTP API: \"The `x-expand-api-key` header.\" Keys are created in the dashboard (https://expand.ai/settings/api-keys) and start with `xpnd_`; the raw key is shown once.'\n  sources:\n  - openapi/expandai-openapi.yml\n  - https://expand.ai/docs/authentication\n- name: cookie\n  type: apiKey\n  in: cookie\n  parameter: xpnd.session_token\n  description: Dashboard session cookie declared in the OpenAPI; not documented for API use.\n  sources:\n  - openapi/expandai-openapi.yml\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'Hosted MCP server (https://api.expand.ai/v1/mcp): \"Authorization: Bearer xpnd_...\"\
  \ in the client config for MCP clients that cannot sign in through the browser; otherwise the hosted MCP server signs users in through a browser OAuth flow.'\n  sources:\n  - openapi/expandai-openapi.yml\n  - https://expand.ai/docs/authentication\n  - https://expand.ai/docs/mcp-server\ninteractive:\n- name: CLI sign-in\n  description: '`expandai login` offers browser approval (device authorization) or pasting an API key; `expandai login --json` is the non-interactive form for agents. A stored sign-in takes precedence over EXPAND_API_KEY.'\n  docs: https://expand.ai/docs/cli-commands\n"
source_yaml_url: https://artifacts.apis.io/expandai/authentication/expandai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Web Scraping
- Web Crawling
- Markdown
- Search
- MCP
- Browser Automation
---
