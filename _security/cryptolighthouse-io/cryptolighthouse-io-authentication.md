---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Crypto Lighthouse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crypto Lighthouse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Crypto Lighthouse
provider_slug: cryptolighthouse-io
scheme_count: 1
schemes:
- applies_to:
  - https://api.cryptolighthouse.io/expiring-rewards
  - https://api.cryptolighthouse.io/mcp
  evidence: 'Widgets page: JSON feed "Free: no sign-up"; MCP server "No sign-in." Both answered anonymous requests with 200 on 2026-12-24.'
  name: none
  type: none
slug: cryptolighthouse-io-authentication
source_filename: cryptolighthouse-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://cryptolighthouse.io/widgets\n- https://cryptolighthouse.io/llms.txt\ndocs: https://cryptolighthouse.io/widgets\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://api.cryptolighthouse.io/expiring-rewards\n  - https://api.cryptolighthouse.io/mcp\n  evidence: 'Widgets page: JSON feed \"Free: no sign-up\"; MCP server \"No sign-in.\" Both answered anonymous requests with 200 on 2026-12-24.'\nsummary: 'Public, unauthenticated read-only surfaces: the JSON feed and the remote MCP server need no key, account or sign-in.'\n"
source_yaml_url: https://artifacts.apis.io/cryptolighthouse-io/authentication/cryptolighthouse-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Blockchain
- Flare
- Songbird
- FTSO
- Rewards
- MCP
- JSON Feed
- Widgets
---
