---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ptdata-io-data-api-openapi.yml
  format: yaml
  label: PtData Data API
  slug: ptdata-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ptdata-io/openapi/ptdata-io-data-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PtData Authentication
name_suffix: Authentication
oauth_flows: []
overview: PtData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PtData
provider_slug: ptdata-io
scheme_count: 2
schemes:
- description: Free tier is open over HTTPS — no API key. 120/min · 200/day per IP (UTC). Evaluation / non-commercial use.
  name: anonymous-free-tier
  type: none
- description: Pro and Scale tiers send an API key as a Bearer token on REST and on the MCP endpoint (https://api.ptdata.io/mcp). The key is revealed once after checkout ("One-time key reveal after checkout", pricing page) and managed at https://api.ptdata.io/account.
  failure: Invalid Bearer → 401.
  format: 'Authorization: Bearer <key>'
  header: Authorization
  key_prefix_observed: ptd_live_
  name: bearerKey
  scheme: bearer
  tiers:
  - Pro
  - Scale
  type: http
slug: ptdata-io-authentication
source_filename: ptdata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PtData authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://api.ptdata.io/docs\ndocs: https://api.ptdata.io/docs\nnote: The OpenAPI (openapi.json, product endpoints only) declares no securitySchemes; the profile below is from the docs page.\nschemes:\n- name: anonymous-free-tier\n  type: none\n  description: \"Free tier is open over HTTPS — no API key. 120/min · 200/day per IP (UTC). Evaluation / non-commercial use.\"\n- name: bearerKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: \"Authorization: Bearer <key>\"\n  key_prefix_observed: ptd_live_\n  tiers: [Pro, Scale]\n  description: Pro and Scale tiers send an API key as a Bearer token on REST and on the MCP endpoint (https://api.ptdata.io/mcp). The key is revealed once after checkout (\"One-time key reveal after checkout\", pricing page) and managed at https://api.ptdata.io/account.\n  failure: \"Invalid Bearer → 401.\"\nsdk_env_var: PTDATA_API_KEY\nsdk_env_var_source: https://github.com/ptdata-io/ptdata-python\n"
source_yaml_url: https://artifacts.apis.io/ptdata-io/authentication/ptdata-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Financial Data
- Point-In-Time Data
- Fundamentals
- SEC EDGAR
- Backtesting
- Quantitative Finance
- MCP
---
