---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: defi.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: defi.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: defi.io
provider_slug: defi-io
scheme_count: 1
schemes:
- applies_to: https://defi.io/mcp
  evidence: No account or key is needed.
  name: none
  type: none
slug: defi-io-authentication
source_filename: defi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://defi.io/connect?locale=en\ndocs: https://defi.io/connect?locale=en\nsummary: The public MCP server at https://defi.io/mcp (Streamable HTTP) requires no authentication. The docs state \"No account or key is needed.\" Swap transactions are returned unsigned and signed by the user's own wallet; defi.io never holds keys.\nschemes:\n- name: none\n  type: none\n  applies_to: https://defi.io/mcp\n  evidence: No account or key is needed.\n"
source_yaml_url: https://artifacts.apis.io/defi-io/authentication/defi-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- DeFi
- Cryptocurrency
- Token Swap
- Ethereum
- Phishing Protection
- MCP
---
