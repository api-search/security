---
anonymous_access: true
api_key_in: []
api_specs:
- filename: restinprint-studio-hall-api-openapi.yml
  format: yaml
  label: Rest In Print Hall API
  slug: restinprint-studio-hall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-hall-api-openapi.yml
- filename: restinprint-studio-memory-api-openapi.yml
  format: yaml
  label: Rest In Print Memory API
  slug: restinprint-studio-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-memory-api-openapi.yml
- filename: restinprint-studio-obituary-api-openapi.yml
  format: yaml
  label: Rest In Print Obituary API
  slug: restinprint-studio-obituary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-obituary-api-openapi.yml
- filename: restinprint-studio-registry-api-openapi.yml
  format: yaml
  label: Rest In Print Registry API
  slug: restinprint-studio-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-registry-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rest In Print Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rest In Print declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rest In Print
provider_slug: restinprint-studio
scheme_count: 2
schemes:
- description: No credentials on any endpoint ("No sign-up, no API key, no cost.").
  name: anonymous
  type: none
- description: Per-record one-time key returned by writeObituary / op=register; sent as key in the JSON body (remember) or token query parameter (withdrawObituary). Not an account credential.
  in: body/query
  name: record key
  type: apiKey
slug: restinprint-studio-authentication
source_filename: restinprint-studio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://restinprint.studio/llms.txt\ndocs: https://restinprint.studio/llms.txt\nsummary: 'Anonymous API: no sign-up and no API key. The OpenAPI declares no securitySchemes. Ownership of a written\n  notice or registry record is proven by the id plus the one-time key/withdraw token returned when it is created.'\nschemes:\n- type: none\n  name: anonymous\n  description: No credentials on any endpoint (\"No sign-up, no API key, no cost.\").\n- type: apiKey\n  name: record key\n  in: body/query\n  description: Per-record one-time key returned by writeObituary / op=register; sent as key in the JSON body (remember)\n    or token query parameter (withdrawObituary). Not an account credential.\n"
source_yaml_url: https://artifacts.apis.io/restinprint-studio/authentication/restinprint-studio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Obituaries
- Agent Memory
- MCP
- A2A
- Retired Technology
- Free APIs
---
