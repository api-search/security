---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: AI Health Index Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Health Index declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AI Health Index
provider_slug: aihealthindex-io
scheme_count: 1
schemes:
- applies_to: https://aihealthindex.io/api/functions/mcp
  evidence: Anonymous initialize and tools/list returned HTTP 200 on 2026-12-24; ChatGPT setup instructions say to "choose no authentication".
  type: none
slug: aihealthindex-io-authentication
source_filename: aihealthindex-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aihealthindex.io/mcp\ndocs: https://aihealthindex.io/mcp\nsummary: No authentication. The remote MCP server and RSS feeds are open to anonymous callers; the docs say \"No headers or credentials are needed.\" and \"It is free, with no account and no API key.\"\nschemes:\n- type: none\n  applies_to: https://aihealthindex.io/api/functions/mcp\n  evidence: Anonymous initialize and tools/list returned HTTP 200 on 2026-12-24; ChatGPT setup instructions say to \"choose no authentication\".\n"
source_yaml_url: https://artifacts.apis.io/aihealthindex-io/authentication/aihealthindex-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Artificial Intelligence
- MCP
- Research
- Vendor Ratings
- RSS
---
