---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: Skinow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skinow declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: Skinow
provider_slug: skinow-co
scheme_count: 0
schemes: []
slug: skinow-co-authentication
source_filename: skinow-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: 'generated: ''2026-11-30''

  method: none

  source: https://skinow.co/mcp.md

  docs: https://skinow.co/mcp

  schemes: []

  summary: ''No authentication. The MCP server (https://skinow.co/mcp, legacy https://skimetric.eu/mcp, and the OpenAI endpoint https://skinow.co/openai/mcp) is documented as "Auth: none (no account, no API key)". The public JSON endpoints listed in llms.txt (/api/accuracy, /api/snow-forecast) are likewise linked without credentials.''

  evidence: ''Auth: none (no account, no API key)''

  notes: ''claim_url and pdf_url returned by trip tools are documented as bearer invitation links ("anyone holding it can redeem it to join the trip") -- capability URLs, not an API auth scheme.''

  '
source_yaml_url: https://artifacts.apis.io/skinow-co/authentication/skinow-co-authentication.yml
summary_line: 0 schemes
tags:
- Company
- Weather
- Snow Forecasts
- Skiing
- Travel
- MCP
- AI Agents
---
