---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: runearc-com-openapi.yml
  format: yaml
  label: Runearc REST API
  slug: runearc-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runearc-com/openapi/runearc-com-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Runearc Authentication
name_suffix: Authentication
oauth_flows: []
overview: Runearc secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Runearc
provider_slug: runearc-com
scheme_count: 2
schemes:
- description: API key or session token. Some account/mobile operations require a session or mobile token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/runearc-com-openapi.yml
  type: http
- description: Bearer credential for browser WebSocket clients.
  in: query
  name: websocketToken
  parameter: token
  sources:
  - openapi/runearc-com-openapi.yml
  type: apiKey
slug: runearc-com-authentication
source_filename: runearc-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/runearc-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - query\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key or session token. Some account/mobile operations require a session or\n    mobile token.\n  sources:\n  - openapi/runearc-com-openapi.yml\n- name: websocketToken\n  type: apiKey\n  in: query\n  parameter: token\n  description: Bearer credential for browser WebSocket clients.\n  sources:\n  - openapi/runearc-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/runearc-com/authentication/runearc-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Email
- Email API
- Transactional Email
- Inboxes
- Webhook
- MCP
- AI Agents
- Custom Domains
---
