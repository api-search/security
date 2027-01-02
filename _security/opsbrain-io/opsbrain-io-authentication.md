---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opsbrain-io-account-api-openapi.yml
  format: yaml
  label: OpsBrain Account API
  slug: opsbrain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-account-api-openapi.yml
- filename: opsbrain-io-flags-api-openapi.yml
  format: yaml
  label: OpsBrain Flags API
  slug: opsbrain-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-flags-api-openapi.yml
- filename: opsbrain-io-insights-api-openapi.yml
  format: yaml
  label: OpsBrain Insights API
  slug: opsbrain-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-insights-api-openapi.yml
- filename: opsbrain-io-members-api-openapi.yml
  format: yaml
  label: OpsBrain Members API
  slug: opsbrain-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-members-api-openapi.yml
- filename: opsbrain-io-runs-api-openapi.yml
  format: yaml
  label: OpsBrain Runs API
  slug: opsbrain-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-runs-api-openapi.yml
- filename: opsbrain-io-suggestions-api-openapi.yml
  format: yaml
  label: OpsBrain Suggestions API
  slug: opsbrain-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-suggestions-api-openapi.yml
- filename: opsbrain-io-teams-api-openapi.yml
  format: yaml
  label: OpsBrain Teams API
  slug: opsbrain-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-teams-api-openapi.yml
- filename: opsbrain-io-workflows-api-openapi.yml
  format: yaml
  label: OpsBrain Workflows API
  slug: opsbrain-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsbrain-io/openapi/opsbrain-io-workflows-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpsBrain Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpsBrain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: OpsBrain
provider_slug: opsbrain-io
scheme_count: 1
schemes:
- bearerFormat: obk_...
  description: 'An organization API key: obk_ followed by 40 characters, sent as Authorization: Bearer obk_.... Managers create keys in Settings, Integrations, API keys, and choose the key''s scopes.'
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/opsbrain-io-openapi.yml
  type: http
slug: opsbrain-io-authentication
source_filename: opsbrain-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.opsbrain.io/docs/api-keys\n- openapi/opsbrain-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: obk_...\n  description: 'An organization API key: obk_ followed by 40 characters, sent as Authorization: Bearer obk_.... Managers create\n    keys in Settings, Integrations, API keys, and choose the key''s scopes.'\n  sources:\n  - openapi/opsbrain-io-openapi.yml\ndocs: https://app.opsbrain.io/docs/api-keys\nkey_format:\n  api_key: obk_ followed by 40 characters (REST API and MCP server)\n  ingest_token: obt_... bearer token, one per event source (Ingest API)\n  webhook_signing_secret: whsec_... (outbound webhooks, HMAC-SHA256)\nkey_management:\n  created_by: Managers, in Integrations > API keys\n  presets:\n  - Read only\n  - Read and queue runs\n  - Everything\n  - custom scopes\n  expiry_options:\n  - 30 days\n  - 90 days\n  - a year\n  - never\n\
  \  rotation_grace_options:\n  - no time\n  - 1 hour\n  - 24 hours\n  - 7 days\n  stored_as: fingerprint only; shown once\nscopes:\n- name: workflows:read\n  description: See workflows, their versions and live steps.\n  in_read_only: true\n- name: runs:read\n  description: See runs, with answers, skips, notes and flags.\n  in_read_only: true\n- name: flags:read\n  description: See flags.\n  in_read_only: true\n- name: teams:read\n  description: See teams and their queues.\n  in_read_only: true\n- name: insights:read\n  description: See health scores and bottlenecks.\n  in_read_only: true\n- name: suggestions:read\n  description: See suggestions.\n  in_read_only: true\n- name: members:read\n  description: See members, including email addresses.\n  in_read_only: false\n- name: evidence:read\n  description: Open photos and files attached to runs, through links that last an hour.\n  in_read_only: false\n- name: runs:write\n  description: Queue runs for a team.\n  in_read_only: false\n- name:\
  \ flags:write\n  description: Resolve and reopen flags.\n  in_read_only: false\n- name: workflows:write\n  description: Start draft workflows from text.\n  in_read_only: false\noauth: 'not offered: \"ChatGPT needs a sign-in flow (OAuth) that OpsBrain doesn''t offer yet.\" (https://opsbrain.io/developers/mcp)'\n"
source_yaml_url: https://artifacts.apis.io/opsbrain-io/authentication/opsbrain-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- SOP
- Workflows
- Frontline Work
- MCP
- Webhook
- Logistics
- Manufacturing
---
