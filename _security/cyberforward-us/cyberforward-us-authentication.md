---
anonymous_access: false
api_key_in: []
api_specs:
- filename: cyberforward-us-account-api-openapi.yml
  format: yaml
  label: CyberForward Account API
  slug: cyberforward-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-account-api-openapi.yml
- filename: cyberforward-us-receipts-api-openapi.yml
  format: yaml
  label: CyberForward Receipts API
  slug: cyberforward-us-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-receipts-api-openapi.yml
- filename: cyberforward-us-tools-api-openapi.yml
  format: yaml
  label: CyberForward Tools API
  slug: cyberforward-us-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-tools-api-openapi.yml
- filename: cyberforward-us-top-up-api-openapi.yml
  format: yaml
  label: CyberForward Top Up API
  slug: cyberforward-us-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-top-up-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CyberForward Authentication
name_suffix: Authentication
oauth_flows: []
overview: CyberForward secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: CyberForward
provider_slug: cyberforward-us
scheme_count: 1
schemes:
- description: adk_live_… (paid) or adk_test_… (free test) key
  header: 'Authorization: Bearer <key>'
  key_prefixes:
    live: adk_live_
    test: adk_test_
  name: bearer
  scheme: bearer
  sources:
  - openapi/cyberforward-us-openapi.yml
  storage: Keys are shown once; we store only a fingerprint.
  type: http
  unauthenticated_operations:
  - capacity_quick_check
  - capacitysim_buy
  - cyberforward_start_trial
  - cyberforward_erp_bookkeeping
  - cyberforward_cartage_coordinator
  - cyberforward_integrations
  - cyberforward_transition
  - MCP tools/list
slug: cyberforward-us-authentication
source_filename: cyberforward-us-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cyberforward.us/agents/docs\n- openapi/cyberforward-us-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: adk_live_… (paid) or adk_test_… (free test) key\n  sources:\n  - openapi/cyberforward-us-openapi.yml\n  key_prefixes:\n    live: adk_live_\n    test: adk_test_\n  header: 'Authorization: Bearer <key>'\n  storage: Keys are shown once; we store only a fingerprint.\n  unauthenticated_operations:\n  - capacity_quick_check\n  - capacitysim_buy\n  - cyberforward_start_trial\n  - cyberforward_erp_bookkeeping\n  - cyberforward_cartage_coordinator\n  - cyberforward_integrations\n  - cyberforward_transition\n  - MCP tools/list\ndocs: https://cyberforward.us/agents/docs\nsecondary_credentials:\n- name: cyberforward_key\n  in: request body argument\n  description: Uses the key you pass (cyberforward_key) against your own CyberForward workspace only, with that\
  \ key's scopes. Agent Desk does not store the key.\n  scopes_file: scopes/cyberforward-us-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/cyberforward-us/authentication/cyberforward-us-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Freight Forwarding
- Logistics
- Shipping
- Sanctions Screening
- MCP
- AI Agents
- Warehousing
---
