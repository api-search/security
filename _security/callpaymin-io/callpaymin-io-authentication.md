---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: callpaymin-io-ai-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin AI Summaries API
  slug: callpaymin-io-ai-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-ai-summaries-api-openapi.yml
- filename: callpaymin-io-calls-api-openapi.yml
  format: yaml
  label: CallPayMin Calls API
  slug: callpaymin-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-calls-api-openapi.yml
- filename: callpaymin-io-chats-api-openapi.yml
  format: yaml
  label: CallPayMin Chats API
  slug: callpaymin-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-chats-api-openapi.yml
- filename: callpaymin-io-experts-api-openapi.yml
  format: yaml
  label: CallPayMin Experts API
  slug: callpaymin-io-experts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-experts-api-openapi.yml
- filename: callpaymin-io-health-api-openapi.yml
  format: yaml
  label: CallPayMin Health API
  slug: callpaymin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-health-api-openapi.yml
- filename: callpaymin-io-jobs-api-openapi.yml
  format: yaml
  label: CallPayMin Jobs API
  slug: callpaymin-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-jobs-api-openapi.yml
- filename: callpaymin-io-meeting-rooms-api-openapi.yml
  format: yaml
  label: CallPayMin Meeting Rooms API
  slug: callpaymin-io-meeting-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-meeting-rooms-api-openapi.yml
- filename: callpaymin-io-organization-api-openapi.yml
  format: yaml
  label: CallPayMin Organization API
  slug: callpaymin-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-organization-api-openapi.yml
- filename: callpaymin-io-recording-api-openapi.yml
  format: yaml
  label: CallPayMin Recording API
  slug: callpaymin-io-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-recording-api-openapi.yml
- filename: callpaymin-io-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin Summaries API
  slug: callpaymin-io-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-summaries-api-openapi.yml
- filename: callpaymin-io-users-api-openapi.yml
  format: yaml
  label: CallPayMin Users API
  slug: callpaymin-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-users-api-openapi.yml
- filename: callpaymin-io-webhooks-api-openapi.yml
  format: yaml
  label: CallPayMin Webhooks API
  slug: callpaymin-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-webhooks-api-openapi.yml
- filename: callpaymin-io-work-sessions-api-openapi.yml
  format: yaml
  label: CallPayMin Work Sessions API
  slug: callpaymin-io-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-work-sessions-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CallPayMin Authentication
name_suffix: Authentication
oauth_flows: []
overview: CallPayMin secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CallPayMin
provider_slug: callpaymin-io
scheme_count: 2
schemes:
- description: 'API key as Bearer token: `Authorization: Bearer cpm_live_xxx`'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/callpaymin-io-openapi.yml
  type: http
- description: 'API key header: `X-API-Key: cpm_live_xxx`'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/callpaymin-io-openapi.yml
  type: apiKey
slug: callpaymin-io-authentication
source_filename: callpaymin-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.callpaymin.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key as Bearer token: `Authorization: Bearer cpm_live_xxx`'\n  sources:\n  - openapi/callpaymin-io-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key header: `X-API-Key: cpm_live_xxx`'\n  sources:\n  - openapi/callpaymin-io-openapi.yml\ndocs: https://www.callpaymin.io/docs\nkey_format:\n- environment: Production\n  prefix: cpm_live_\n- environment: Test\n  prefix: cpm_test_\nip_allowlist: 'Optional: restrict API access to specific IPs or CIDR ranges in org\n  settings (ipAllowlist); non-listed IPs get 403 IP_NOT_ALLOWED.'\nscopes_ref: scopes/callpaymin-io-scopes.yml\nerrors:\n- status: 401\n  code: MISSING_API_KEY\n- status: 401\n  code: INVALID_API_KEY_FORMAT\n- status: 401\n  code: INVALID_API_KEY\n\
  - status: 401\n  code: API_KEY_REVOKED\n- status: 403\n  code: IP_NOT_ALLOWED\n- status: 403\n  code: INSUFFICIENT_PERMISSIONS\nkey_management: Keys created and revoked in the dashboard (Settings -> API Keys);\n  blog recommends rotating every 90 days (https://www.callpaymin.io/org/blog/securing-your-api-keys).\nrelated_surfaces:\n- surface: MCP server https://www.callpaymin.io/api/mcp\n  auth: OAuth 2.1 with PKCE (S256) and dynamic client registration, signing in with\n    a CallPayMin account\n  source: https://www.callpaymin.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/callpaymin-io/authentication/callpaymin-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Expert Marketplace
- Pay-per-minute
- Video Calls
- Voice Calls
- Paid Meetings
- Freelance Work
- Payments
---
