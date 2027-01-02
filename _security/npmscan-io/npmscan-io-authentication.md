---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: NPMscan Authentication
name_suffix: Authentication
oauth_flows: []
overview: NPMscan declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: NPMscan
provider_slug: npmscan-io
scheme_count: 1
schemes:
- description: The four MCP tools are free and need no sign-in, account or API key; confirmed by an anonymous initialize/tools/list returning 200 on 2026-12-25.
  surface: https://npmscan.io/api/mcp
  type: none
slug: npmscan-io-authentication
source_filename: npmscan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://npmscan.io/mcp\ndocs: https://npmscan.io/mcp\nschemes:\n- type: none\n  surface: https://npmscan.io/api/mcp\n  description: The four MCP tools are free and need no sign-in, account or API key; confirmed by an anonymous initialize/tools/list returning 200 on 2026-12-25.\nsummary: The only programmatic surface (the remote MCP server) is anonymous. Web dashboard accounts sign in with GitHub via Clerk; that is a product login, not an API credential.\n"
source_yaml_url: https://artifacts.apis.io/npmscan-io/authentication/npmscan-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Security
- Software Supply Chain
- Dependency Scanning
- Vulnerabilities
- Open Source
- MCP
- Developer Tools
---
