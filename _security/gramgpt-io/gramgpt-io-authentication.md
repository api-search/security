---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gramgpt-io-accounts-api-openapi.yml
  format: yaml
  label: GramGPT Accounts API
  slug: gramgpt-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-accounts-api-openapi.yml
- filename: gramgpt-io-blacklists-api-openapi.yml
  format: yaml
  label: GramGPT Blacklists API
  slug: gramgpt-io-blacklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-blacklists-api-openapi.yml
- filename: gramgpt-io-history-api-openapi.yml
  format: yaml
  label: GramGPT History API
  slug: gramgpt-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-history-api-openapi.yml
- filename: gramgpt-io-marketplace-api-openapi.yml
  format: yaml
  label: GramGPT Marketplace API
  slug: gramgpt-io-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-marketplace-api-openapi.yml
- filename: gramgpt-io-me-api-openapi.yml
  format: yaml
  label: GramGPT Me API
  slug: gramgpt-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-me-api-openapi.yml
- filename: gramgpt-io-media-api-openapi.yml
  format: yaml
  label: GramGPT Media API
  slug: gramgpt-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-media-api-openapi.yml
- filename: gramgpt-io-meta-api-openapi.yml
  format: yaml
  label: GramGPT Meta API
  slug: gramgpt-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-meta-api-openapi.yml
- filename: gramgpt-io-parsing-api-openapi.yml
  format: yaml
  label: GramGPT Parsing API
  slug: gramgpt-io-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-parsing-api-openapi.yml
- filename: gramgpt-io-photos-api-openapi.yml
  format: yaml
  label: GramGPT Photos API
  slug: gramgpt-io-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-photos-api-openapi.yml
- filename: gramgpt-io-prompts-api-openapi.yml
  format: yaml
  label: GramGPT Prompts API
  slug: gramgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-prompts-api-openapi.yml
- filename: gramgpt-io-proxies-api-openapi.yml
  format: yaml
  label: GramGPT Proxies API
  slug: gramgpt-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-proxies-api-openapi.yml
- filename: gramgpt-io-reminder-templates-api-openapi.yml
  format: yaml
  label: GramGPT Reminder Templates API
  slug: gramgpt-io-reminder-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-reminder-templates-api-openapi.yml
- filename: gramgpt-io-stats-api-openapi.yml
  format: yaml
  label: GramGPT Stats API
  slug: gramgpt-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-stats-api-openapi.yml
- filename: gramgpt-io-tasks-api-openapi.yml
  format: yaml
  label: GramGPT Tasks API
  slug: gramgpt-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tasks-api-openapi.yml
- filename: gramgpt-io-tools-api-openapi.yml
  format: yaml
  label: GramGPT Tools API
  slug: gramgpt-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-tools-api-openapi.yml
- filename: gramgpt-io-webhooks-api-openapi.yml
  format: yaml
  label: GramGPT Webhooks API
  slug: gramgpt-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gramgpt-io/openapi/gramgpt-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GramGPT Authentication
name_suffix: Authentication
oauth_flows: []
overview: GramGPT secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: GramGPT
provider_slug: gramgpt-io
scheme_count: 1
schemes:
- bearerFormat: ggk_live_*
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/gramgpt-io-openapi.yml
  type: http
slug: gramgpt-io-authentication
source_filename: gramgpt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gramgpt.io/api/v1/openapi.json?lang=en\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ggk_live_*\n  sources:\n  - openapi/gramgpt-io-openapi.yml\ndocs: https://gramgpt.io/api/v1/docs/\nnotes:\n- 'All endpoints take Authorization: Bearer ggk_live_<secret>; keys are created in the panel under Settings -> API keys and\n  shown once.'\n- One key for both REST and MCP; up to 10 live keys; each key has scope full or read and an optional rate_limit_per_min.\n- The MCP server also supports OAuth 2.0 authorization_code with PKCE (S256) and dynamic client registration, per https://gramgpt.io/.well-known/oauth-authorization-server;\n  scopes full, read.\n"
source_yaml_url: https://artifacts.apis.io/gramgpt-io/authentication/gramgpt-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Telegram
- Social Media Automation
- Marketing Automation
- Artificial Intelligence
- MCP
- Messaging
---
