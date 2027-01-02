---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: InvHub Authentication
name_suffix: Authentication
oauth_flows: []
overview: InvHub declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: InvHub
provider_slug: invhub-ch
scheme_count: 4
schemes:
- header: Authorization
  in: header
  name: bearer_token
  note: Documented as recommended option.
  scheme: bearer
  surface: A2A agent
  type: http
- header: X-A2A-API-Key
  in: header
  name: api_key
  surface: A2A agent
  type: apiKey
- in: query
  name: api_key_query
  note: Documented "for simple clients"; not declared in the agent card.
  parameter: api_key
  surface: A2A agent
  type: apiKey
- name: rest_api_token
  note: 'Homepage: "API-Token (Read/Write)"; header/format not published.'
  surface: REST API (customer instances)
  type: apiKey
slug: invhub-ch-authentication
source_filename: invhub-ch-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://invhub.ch/a2a-docs.md\n- https://invhub.ch/.well-known/agent-card.json\ndocs: https://invhub.ch/a2a-docs.html\nsummary: The InvHub A2A agent requires an API key on every request except /health. Keys are distributed out-of-band\n  (email eingang@invhub.ch or demo booking). The customer REST API is described on the homepage as using Read/Write\n  API tokens; its auth mechanics are not publicly documented.\nschemes:\n- name: bearer_token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  surface: A2A agent\n  note: Documented as recommended option.\n- name: api_key\n  type: apiKey\n  in: header\n  header: X-A2A-API-Key\n  surface: A2A agent\n- name: api_key_query\n  type: apiKey\n  in: query\n  parameter: api_key\n  surface: A2A agent\n  note: Documented \"for simple clients\"; not declared in the agent card.\n- name: rest_api_token\n  type: apiKey\n  surface: REST API (customer instances)\n \
  \ note: 'Homepage: \"API-Token (Read/Write)\"; header/format not published.'\n"
source_yaml_url: https://artifacts.apis.io/invhub-ch/authentication/invhub-ch-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Warehouse Management
- Inventory
- Logistics
- Barcodes
- A2A
- Agents
- Software-as-a-Service
- Switzerland
---
