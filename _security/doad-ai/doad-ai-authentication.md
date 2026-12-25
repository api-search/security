---
anonymous_access: false
api_key_in: []
api_specs:
- filename: doad-ai-openapi-generated.yml
  format: yaml
  label: doad REST API
  slug: doad-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doad-ai/openapi/_ae-authored/doad-ai-openapi-generated.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: doad Authentication
name_suffix: Authentication
oauth_flows: []
overview: doad secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: doad
provider_slug: doad-ai
scheme_count: 2
schemes:
- description: Send an API key in `X-API-Key`. Keys start with lt_.
  header: X-API-Key
  in: header
  name: apiKey
  sources:
  - openapi/_ae-authored/doad-ai-openapi-generated.yml
  - https://doad.ai/docs/rest-api
  type: apiKey
- description: 'The same lt_ key sent as `Authorization: Bearer lt_…` (REST and MCP).'
  name: bearer
  scheme: bearer
  sources:
  - https://doad.ai/docs/rest-api
  - https://doad.ai/docs/connect-agent
  type: http
slug: doad-ai-authentication
source_filename: doad-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://doad.ai/docs/rest-api\ndocs: https://doad.ai/docs/settings\nsummary:\n  types:\n  - apiKey\n  - http\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: 'Send an API key in `X-API-Key`. Keys start with lt_.'\n  sources:\n  - openapi/_ae-authored/doad-ai-openapi-generated.yml\n  - https://doad.ai/docs/rest-api\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'The same lt_ key sent as `Authorization: Bearer lt_…` (REST and MCP).'\n  sources:\n  - https://doad.ai/docs/rest-api\n  - https://doad.ai/docs/connect-agent\nkey_management:\n  prefix: lt_\n  created_at: https://doad.ai/settings?tab=api-keys\n  lifetimes: [7 days, 30 days, 90 days, 1 year, no expiry]\n  shown_once: true\n  max_active_keys: 3\n  revocation: 'Revoke cuts a key off within a minute. Its history stays.'\n  permissions: 'A key lets an AI agent or a script act as you: it can do everything you can\
  \ in doad except manage keys.'\n  audit_log: 'Everything done with your keys is listed under Activity for 90 days.'\noauth: 'Not offered. The MCP docs state that doad connects with an API key for now; web-app MCP clients that require an OAuth sign-in cannot add it directly.'\nnote: The generated OpenAPI declares only the X-API-Key apiKey scheme; Bearer form added from the docs. No OAuth scopes exist, so no scopes/ artifact.\n"
source_yaml_url: https://artifacts.apis.io/doad-ai/authentication/doad-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Advertising
- Ad Campaigns
- TikTok Ads
- Google Ads
- AI Agents
- MCP
- Marketing Automation
---
