---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: derived
name: Flightcat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flightcat declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flightcat
provider_slug: flightcat-io
scheme_count: 1
schemes:
- description: The remote MCP server's tools/list answered anonymously (no credential sent), as recorded in examples/flightcat-io-mcp-tools-list.json. Flightcat publishes no authentication documentation, no API keys and no OAuth configuration.
  surface: https://mcp.flightcat.io/mcp
  type: none
slug: flightcat-io-authentication
source_filename: flightcat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Flightcat authentication\ngenerated: '2026-12-25'\nmethod: derived\nsource: examples/flightcat-io-mcp-tools-list.json\ndocs: null\nschemes:\n- type: none\n  surface: https://mcp.flightcat.io/mcp\n  description: The remote MCP server's tools/list answered anonymously (no credential sent), as recorded in examples/flightcat-io-mcp-tools-list.json. Flightcat publishes no authentication documentation, no API keys and no OAuth configuration.\nnote: No OpenAPI exists, so derive-authentication.py has no securitySchemes to read. No docs page describes authentication.\n"
source_yaml_url: https://artifacts.apis.io/flightcat-io/authentication/flightcat-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Travel
- Flights
- Flight Search
- Artificial Intelligence
- ChatGPT Apps
- MCP
---
