---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: sitepulsar-ai-audit-api-openapi.yml
  format: yaml
  label: SitePulsar Audit API
  slug: sitepulsar-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitepulsar-ai/openapi/sitepulsar-ai-audit-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SitePulsar Authentication
name_suffix: Authentication
oauth_flows: []
overview: SitePulsar secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SitePulsar
provider_slug: sitepulsar-ai
scheme_count: 2
schemes:
- description: 'API key from your SitePulsar dashboard (/api-keys). Format: `Authorization: Bearer sp_live_<key>`'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sitepulsar-ai-openapi.json
  type: http
- description: Supabase session cookie. Authenticate via the web app at /login.
  in: cookie
  name: cookieAuth
  parameter: sb-access-token
  sources:
  - openapi/sitepulsar-ai-openapi.json
  type: apiKey
slug: sitepulsar-ai-authentication
source_filename: sitepulsar-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sitepulsar-ai-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from your SitePulsar dashboard (/api-keys). Format: `Authorization:\n    Bearer sp_live_<key>`'\n  sources:\n  - openapi/sitepulsar-ai-openapi.json\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: sb-access-token\n  description: Supabase session cookie. Authenticate via the web app at /login.\n  sources:\n  - openapi/sitepulsar-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sitepulsar-ai/authentication/sitepulsar-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Agent Readiness
- Auditing
- Software-as-a-Service
- Analytics
---
