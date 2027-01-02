---
anonymous_access: false
api_key_in: []
api_specs:
- filename: relaymcp-net-domains-api-openapi.yml
  format: yaml
  label: RelayMCP Domains API
  slug: relaymcp-net-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-domains-api-openapi.yml
- filename: relaymcp-net-events-api-openapi.yml
  format: yaml
  label: RelayMCP Events API
  slug: relaymcp-net-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-events-api-openapi.yml
- filename: relaymcp-net-inboxes-api-openapi.yml
  format: yaml
  label: RelayMCP Inboxes API
  slug: relaymcp-net-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-inboxes-api-openapi.yml
- filename: relaymcp-net-links-api-openapi.yml
  format: yaml
  label: RelayMCP Links API
  slug: relaymcp-net-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-links-api-openapi.yml
- filename: relaymcp-net-messages-api-openapi.yml
  format: yaml
  label: RelayMCP Messages API
  slug: relaymcp-net-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-messages-api-openapi.yml
- filename: relaymcp-net-webhooks-api-openapi.yml
  format: yaml
  label: RelayMCP Webhooks API
  slug: relaymcp-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaymcp-net/openapi/relaymcp-net-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: RelayMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: RelayMCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: RelayMCP
provider_slug: relaymcp-net
scheme_count: 1
schemes:
- bearerFormat: rl_live_...
  description: Create a key in Relay Account settings. Keys are shown once and never stored in plaintext.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/relaymcp-net-openapi.json
  type: http
slug: relaymcp-net-authentication
source_filename: relaymcp-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/relaymcp-net-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: rl_live_...\n  description: Create a key in Relay Account settings. Keys are shown once and never stored\n    in plaintext.\n  sources:\n  - openapi/relaymcp-net-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/relaymcp-net/authentication/relaymcp-net-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Email
- Inbox
---
