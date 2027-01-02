---
anonymous_access: false
api_key_in: []
api_specs:
- filename: brawsr-io-checkpoints-api-openapi.yml
  format: yaml
  label: brawsr Checkpoints API
  slug: brawsr-io-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-checkpoints-api-openapi.yml
- filename: brawsr-io-operations-api-openapi.yml
  format: yaml
  label: brawsr Operations API
  slug: brawsr-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-operations-api-openapi.yml
- filename: brawsr-io-sessions-api-openapi.yml
  format: yaml
  label: brawsr Sessions API
  slug: brawsr-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-sessions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: brawsr Authentication
name_suffix: Authentication
oauth_flows: []
overview: brawsr secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: brawsr
provider_slug: brawsr-io
scheme_count: 1
schemes:
- name: apiKey
  scheme: bearer
  sources:
  - openapi/brawsr-io-openapi.yml
  type: http
slug: brawsr-io-authentication
source_filename: brawsr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/brawsr-io-openapi.yml ; https://docs.brawsr.io/docs/guides/api-and-sdk\n  (source github.com/brawsr/docs)\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/brawsr-io-openapi.yml\ndocs: https://docs.brawsr.io/docs/guides/api-and-sdk\nnote: 'Project API key sent as \"Authorization: Bearer brawsr_...\" on every REST and\n  WebSocket (CDP) request; never in a URL. SDKs and the MCP server read BRAWSR_API_KEY.\n  Keys must stay server-side.'\n"
source_yaml_url: https://artifacts.apis.io/brawsr-io/authentication/brawsr-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Browser Automation
- Browser-as-a-Service
- Chrome DevTools Protocol
- AI Agents
- MCP
- Checkpoints
---
