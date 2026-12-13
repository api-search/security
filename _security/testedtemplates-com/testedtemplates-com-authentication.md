---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Tested Templates & Tools Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tested Templates & Tools declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tested Templates & Tools
provider_slug: testedtemplates-com
scheme_count: 1
schemes:
- applies_to: https://testedtemplates.com/mcp
  description: The docs and /.well-known/mcp.json describe no credentials for the public directory endpoint. In pre-flight discovery on 2026-11-25, tools/list returned 4 tools without authentication. The local STDIO server runs on the user's machine and has no network authentication.
  type: none
slug: testedtemplates-com-authentication
source_filename: testedtemplates-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Tested Templates & Tools authentication\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://testedtemplates.com/.well-known/mcp.json\ndocs: https://testedtemplates.com/code/mcp-server/\nschemes:\n- type: none\n  applies_to: https://testedtemplates.com/mcp\n  description: The docs and /.well-known/mcp.json describe no credentials for the public directory endpoint. In pre-flight discovery on 2026-11-25, tools/list returned 4 tools without authentication. The local STDIO server runs on the user's machine and has no network authentication.\n"
source_yaml_url: https://artifacts.apis.io/testedtemplates-com/authentication/testedtemplates-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Spreadsheet Templates
- Personal Finance
- Calculators
- MCP
- Self-Hosting
- Freelancers
---
