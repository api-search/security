---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Simsima Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simsima declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Simsima
provider_slug: simsima-io
scheme_count: 2
schemes:
- applies_to:
  - summary
  - export.csv
  - export.json
  - /providers
  - /stats
  - MCP server
  name: none
  text: The daily snapshot below is open and keyless.
  type: none
- applies_to:
  - /v1/history
  - /v1/plans/{country}
  in: header
  name: ApiKeyAuth
  obtain: Email me a free API key (form on the data page)
  parameter: X-API-Key
  text: Depth tier — free key (X-API-Key header)
  type: apiKey
slug: simsima-io-authentication
source_filename: simsima-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://simsima.io/en/esim-price-index/data\ndocs: https://simsima.io/en/esim-price-index/data\nname: Simsima authentication\nschemes:\n- name: none\n  type: none\n  applies_to: [summary, export.csv, export.json, /providers, /stats, MCP server]\n  text: \"The daily snapshot below is open and keyless.\"\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  applies_to: [/v1/history, \"/v1/plans/{country}\"]\n  text: \"Depth tier — free key (X-API-Key header)\"\n  obtain: \"Email me a free API key (form on the data page)\"\nnotes: The MCP server at https://mcp.simsima.io/mcp is documented in https://simsima.io/llms.txt as \"Public, no auth\". No OAuth is documented, so no scopes file is written.\n"
source_yaml_url: https://artifacts.apis.io/simsima-io/authentication/simsima-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- eSIM
- Travel
- Mobile Data
- Telecommunications
- Open Data
- MCP
---
