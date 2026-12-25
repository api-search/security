---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: CLVA Ratings + Predictions Authentication
name_suffix: Authentication
oauth_flows: []
overview: CLVA Ratings + Predictions declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CLVA Ratings + Predictions
provider_slug: clva-io
scheme_count: 1
schemes:
- applies_to:
  - CLVA Data Feeds (https://clva.io/data)
  - CLVA MCP Server (https://mcp.clva.io/mcp)
  evidence: 'Create a Custom Connector for a remote streamable HTTP MCP server: Name: CLVA · URL: https://mcp.clva.io/mcp · Auth: none'
  evidence_url: https://clva.io/ai/
  name: none
  type: none
slug: clva-io-authentication
source_filename: clva-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://clva.io/ai/\ndocs: https://clva.io/ai/\nsummary: 'No authentication. The JSON data feeds under https://clva.io/data/ are public static files (\"free to read\", no account), and the remote MCP server at https://mcp.clva.io/mcp is documented as \"Free, no login required, read-only\" with connector setup \"Auth: none\".'\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - CLVA Data Feeds (https://clva.io/data)\n  - CLVA MCP Server (https://mcp.clva.io/mcp)\n  evidence: 'Create a Custom Connector for a remote streamable HTTP MCP server: Name: CLVA · URL: https://mcp.clva.io/mcp · Auth: none'\n  evidence_url: https://clva.io/ai/\n"
source_yaml_url: https://artifacts.apis.io/clva-io/authentication/clva-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sports
- Sports Analytics
- Football
- NFL
- Predictions
- Ratings
- MCP
- Open Data
---
