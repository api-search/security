---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Hijrah Guide Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hijrah Guide declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hijrah Guide
provider_slug: hijrahguide-io
scheme_count: 1
schemes:
- applies_to:
  - https://hijrahguide.io/mcp
  - https://hijrahguide.io/data/cities.json
  - https://hijrahguide.io/data/cities.csv
  note: 'Server URL: https://hijrahguide.io/mcp (Streamable HTTP, no sign-in, no API key). Confirmed by an anonymous initialize + tools/list returning HTTP 200 on 2026-12-25.'
  type: none
slug: hijrahguide-io-authentication
source_filename: hijrahguide-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://hijrahguide.io/mcp\ndocs: https://hijrahguide.io/mcp\nschemes:\n- type: none\n  applies_to:\n  - https://hijrahguide.io/mcp\n  - https://hijrahguide.io/data/cities.json\n  - https://hijrahguide.io/data/cities.csv\n  note: 'Server URL: https://hijrahguide.io/mcp (Streamable HTTP, no sign-in, no API key). Confirmed by an anonymous initialize + tools/list returning HTTP 200 on 2026-12-25.'\nsummary: Public, unauthenticated, read-only. Website member accounts (email sign-in cookie) exist for full reports but are not part of the machine surface.\n"
source_yaml_url: https://artifacts.apis.io/hijrahguide-io/authentication/hijrahguide-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Relocation
- Muslim
- Cities
- Open Data
- MCP
- Travel
- Rankings
---
