---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deeptrail-io-investigations-api-openapi.yml
  format: yaml
  label: DeepTrail Investigations API
  slug: deeptrail-io-investigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrail-io/openapi/deeptrail-io-investigations-api-openapi.yml
- filename: deeptrail-io-tools-api-openapi.yml
  format: yaml
  label: DeepTrail Tools API
  slug: deeptrail-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrail-io/openapi/deeptrail-io-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DeepTrail Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeepTrail secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DeepTrail
provider_slug: deeptrail-io
scheme_count: 1
schemes:
- description: DeepTrail API key, not a browser session or JWT.
  guidance: Send on every request. Keep keys server-side, outside URLs, public bundles and logs. Native browser EventSource cannot attach the Bearer header; use fetch streaming or an SDK for the SSE events endpoint. Do not forward the Bearer header to signed media storage links.
  header: 'Authorization: Bearer <DeepTrail API key>'
  key_management: API keys are created in the account dashboard (https://deeptrail.io/dashboard). Keys belonging to one account share credits, ownership and quotas; rotating a key in that account preserves access.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/deeptrail-io-openapi.yml
  - https://deeptrail.io/docs/API.md
  type: http
slug: deeptrail-io-authentication
source_filename: deeptrail-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://deeptrail.io/docs/API.md\ndocs: https://deeptrail.io/docs/API.md#authentication-and-credits\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: DeepTrail API key, not a browser session or JWT.\n  header: 'Authorization: Bearer <DeepTrail API key>'\n  key_management: API keys are created in the account dashboard (https://deeptrail.io/dashboard). Keys belonging to one account share credits, ownership and quotas; rotating a key in that account preserves access.\n  guidance: Send on every request. Keep keys server-side, outside URLs, public bundles and logs. Native browser EventSource cannot attach the Bearer header; use fetch streaming or an SDK for the SSE events endpoint. Do not forward the Bearer header to signed media storage links.\n  sources:\n  - openapi/deeptrail-io-openapi.yml\n  - https://deeptrail.io/docs/API.md\noauth: false\nnote: No OAuth, scopes or\
  \ per-key permissions are documented; API key authentication is independent of browser sessions.\n"
source_yaml_url: https://artifacts.apis.io/deeptrail-io/authentication/deeptrail-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- OSINT
- Online Investigations
- Social Media
- Artificial Intelligence
- AI Agents
- Profile Lookup
- MCP
---
