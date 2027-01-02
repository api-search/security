---
anonymous_access: true
api_key_in: []
api_specs:
- filename: andque-com-ask-api-openapi.yml
  format: yaml
  label: andq Ask API
  slug: andque-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ask-api-openapi.yml
- filename: andque-com-gate-api-openapi.yml
  format: yaml
  label: andq Gate API
  slug: andque-com-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-gate-api-openapi.yml
- filename: andque-com-ingredients-api-openapi.yml
  format: yaml
  label: andq Ingredients API
  slug: andque-com-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-ingredients-api-openapi.yml
- filename: andque-com-mcp-api-openapi.yml
  format: yaml
  label: andq MCP API
  slug: andque-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-mcp-api-openapi.yml
- filename: andque-com-weather-api-openapi.yml
  format: yaml
  label: andq Weather API
  slug: andque-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-weather-api-openapi.yml
- filename: andque-com-well-known-api-openapi.yml
  format: yaml
  label: andq .well Known API
  slug: andque-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-well-known-api-openapi.yml
- filename: andque-com-x402-paid-b2a-streams-api-openapi.yml
  format: yaml
  label: andq x402 Paid B2A Streams API
  slug: andque-com-x402-paid-b2a-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/andque-com/openapi/andque-com-x402-paid-b2a-streams-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: andq Authentication
name_suffix: Authentication
oauth_flows: []
overview: andq declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: andq
provider_slug: andque-com
scheme_count: 4
schemes:
- description: Stripe-issued sk_strata_live_ key minted once on checkout at /keys; only its SHA-256 hash is stored. Used for the STRATA MCP 2nd floor and REST.
  header: X-MCP-API-Key
  in: header
  name: X-MCP-API-Key
  type: apiKey
- description: Listed alongside X-MCP-API-Key as an API key channel in the STRATA llms.txt access matrix.
  header: X-Api-Key
  in: header
  name: X-Api-Key
  type: apiKey
- description: HTTP 402 (x402 v2) per-request USD payment on Base; no account. Discovery manifest https://strata.andque.com/.well-known/x402.json.
  name: x402
  type: payment
- description: Free 1st floor (list_data_streams, probe_stream_inventory, /gate/probe/*), BODY /ask, ANSWERS JSON API and the official company MCP server need no credential.
  name: none
  type: none
slug: andque-com-authentication
source_filename: andque-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://strata.andque.com/llms.txt; https://strata.andque.com/keys\ndocs: https://strata.andque.com/keys\nschemes:\n- name: X-MCP-API-Key\n  type: apiKey\n  in: header\n  header: X-MCP-API-Key\n  description: Stripe-issued sk_strata_live_ key minted once on checkout at /keys; only its SHA-256 hash is stored. Used for the STRATA MCP 2nd floor and REST.\n- name: X-Api-Key\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  description: Listed alongside X-MCP-API-Key as an API key channel in the STRATA llms.txt access matrix.\n- name: x402\n  type: payment\n  description: HTTP 402 (x402 v2) per-request USD payment on Base; no account. Discovery manifest https://strata.andque.com/.well-known/x402.json.\n- name: none\n  type: none\n  description: Free 1st floor (list_data_streams, probe_stream_inventory, /gate/probe/*), BODY /ask, ANSWERS JSON API and the official company MCP server need no credential.\nnote: The published OpenAPI\
  \ documents declare no securitySchemes; the schemes above are read from the docs.\n"
source_yaml_url: https://artifacts.apis.io/andque-com/authentication/andque-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Japan
- Corporate Registry
- KYB
- Regulatory Data
- MCP
- x402
- Agentic Commerce
- Health
- Supplements
- Open Data
- AI Agents
---
