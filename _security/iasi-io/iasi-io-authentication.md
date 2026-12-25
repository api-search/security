---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: iasi.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: iasi.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: iasi.io
provider_slug: iasi-io
scheme_count: 1
schemes:
- applies_to:
  - IașiMCP remote MCP endpoint (https://mcp.iasi.io/mcp)
  - iasi.io Data Endpoints (https://iasi.io/*.json, /aq, /metar, /polen)
  evidence:
  - quote: IașiMCP este gratuit și public – nu ai nevoie de cont, de înregistrare sau de o cheie API.
    url: https://iasi.io/mcp/
  - quote: All return JSON and need no auth.
    url: https://iasi.io/llms.txt
  id: none
  type: none
slug: iasi-io-authentication
source_filename: iasi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://iasi.io/mcp/\ndocs: https://iasi.io/llms.txt\nname: iasi.io authentication\nschemes:\n- id: none\n  type: none\n  applies_to:\n  - IașiMCP remote MCP endpoint (https://mcp.iasi.io/mcp)\n  - iasi.io Data Endpoints (https://iasi.io/*.json, /aq, /metar, /polen)\n  evidence:\n  - url: https://iasi.io/mcp/\n    quote: \"IașiMCP este gratuit și public – nu ai nevoie de cont, de înregistrare sau de o cheie API.\"\n  - url: https://iasi.io/llms.txt\n    quote: \"All return JSON and need no auth.\"\nnote: No securitySchemes are published (there is no OpenAPI). The docs state both surfaces are anonymous; no API keys, OAuth or accounts exist.\n"
source_yaml_url: https://artifacts.apis.io/iasi-io/authentication/iasi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Open Data
- Civic Data
- Romania
- Local Information
- Flights
- Air Quality
---
