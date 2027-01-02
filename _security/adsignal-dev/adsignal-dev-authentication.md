---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adsignal-dev-tools-api-openapi.yml
  format: yaml
  label: AdSignal Tools API
  slug: adsignal-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsignal-dev/openapi/adsignal-dev-tools-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AdSignal Authentication
name_suffix: Authentication
oauth_flows: []
overview: AdSignal secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AdSignal
provider_slug: adsignal-dev
scheme_count: 2
schemes:
- applies_to:
  - REST /v1/tools/*
  - MCP https://adsignal.dev/mcp
  header: 'Authorization: Bearer as_live_<your_token>'
  key_prefix: as_live_
  name: BearerAuth
  obtain: Workspace key from the web app; verify an email for 50 free starter credits (no card required).
  scheme: bearer
  sources:
  - openapi/adsignal-dev-openapi.yml
  type: http
- description: Accountless pay-per-call with x402 USDC on Base; a 402 response carries the x402 payment challenge.
  name: x402
  sources:
  - https://adsignal.dev/llms.txt
  - https://adsignal.dev/.well-known/mcp.json
  type: x402
slug: adsignal-dev-authentication
source_filename: adsignal-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/adsignal-dev-openapi.yml; https://adsignal.dev/llms.txt; https://adsignal.dev/developers; https://adsignal.dev/.well-known/mcp.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/adsignal-dev-openapi.yml\n  header: 'Authorization: Bearer as_live_<your_token>'\n  key_prefix: as_live_\n  obtain: Workspace key from the web app; verify an email for 50 free starter credits (no card required).\n  applies_to:\n  - REST /v1/tools/*\n  - MCP https://adsignal.dev/mcp\n- name: x402\n  type: x402\n  description: Accountless pay-per-call with x402 USDC on Base; a 402 response carries the x402 payment challenge.\n  sources:\n  - https://adsignal.dev/llms.txt\n  - https://adsignal.dev/.well-known/mcp.json\ndocs: https://adsignal.dev/developers\n"
source_yaml_url: https://artifacts.apis.io/adsignal-dev/authentication/adsignal-dev-authentication.yml
summary_line: http · 2 schemes
tags:
- Ad Intelligence
- Lead Generation
- B2B Sales
- Contact Verification
- Local SEO
- MCP
- Marketing Tools
---
