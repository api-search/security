---
anonymous_access: false
api_key_in: []
api_specs:
- filename: okamistocks-io-openapi-generated.yml
  format: yaml
  label: OkamiStocks API
  slug: okamistocks-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/okamistocks-io/openapi/_ae-authored/okamistocks-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OkamiStocks Authentication
name_suffix: Authentication
oauth_flows: []
overview: OkamiStocks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OkamiStocks
provider_slug: okamistocks-io
scheme_count: 2
schemes:
- description: 'Send your API key as token in the request body of every call, as a form field or a JSON field: this API reads the key from the body, not from an Authorization header.'
  field: token
  in: body
  name: token
  surface: REST API
  type: apiKey
- description: 'The MCP server takes the same key as an Authorization: Bearer header.'
  name: bearer
  scheme: bearer
  surface: MCP server (https://okamistocks.io/mcp)
  type: http
slug: okamistocks-io-authentication
source_filename: okamistocks-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://okamistocks.io/documentation#auth\ndocs: https://okamistocks.io/documentation#auth\nschemes:\n- name: token\n  type: apiKey\n  in: body\n  field: token\n  surface: REST API\n  description: 'Send your API key as token in the request body of every call, as a form field or a JSON field: this API reads the key from the body, not from an Authorization header.'\n- name: bearer\n  type: http\n  scheme: bearer\n  surface: MCP server (https://okamistocks.io/mcp)\n  description: 'The MCP server takes the same key as an Authorization: Bearer header.'\nsummary:\n  key_issuance: 'Self-serve: register for the Free plan, verify email, copy the key from the dashboard; regenerate there if exposed.'\n  email_verification: A valid key on an unverified account returns 403 until the address is verified.\n  errors:\n    '401': '{\"error\":\"Unauthenticated\"} for an invalid or missing key'\n    '403': unverified email, or plan restriction\
  \ naming the required plan\n  oauth: Not offered.\n"
source_yaml_url: https://artifacts.apis.io/okamistocks-io/authentication/okamistocks-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Stock Market Data
- Financial Data
- Market Data
- Cryptocurrency
- Options
- Technical Indicators
- MCP
---
