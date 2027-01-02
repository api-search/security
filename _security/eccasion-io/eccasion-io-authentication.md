---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Eccasion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eccasion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Eccasion
provider_slug: eccasion-io
scheme_count: 1
schemes:
- applies_to:
  - https://portal.eccasion.io/mcp
  - https://portal.eccasion.io/cars.json
  evidence: Server URL https://portal.eccasion.io/mcp ... Streamable HTTP, no authentication. You don't need an Eccasion account and you don't sign in.
  type: none
slug: eccasion-io-authentication
source_filename: eccasion-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://portal.eccasion.io/en/ai-assistants\ndocs: https://portal.eccasion.io/en/ai-assistants\nschemes:\n- type: none\n  applies_to:\n  - https://portal.eccasion.io/mcp\n  - https://portal.eccasion.io/cars.json\n  evidence: Server URL https://portal.eccasion.io/mcp ... Streamable HTTP, no authentication. You don't need an\n    Eccasion account and you don't sign in.\nsummary: Public, anonymous, read-only access. No API keys or OAuth are documented; the MCP server answers initialize\n  and tools/list anonymously (probed 2026-12-25) and publishes no OAuth protected-resource metadata (404).\n"
source_yaml_url: https://artifacts.apis.io/eccasion-io/authentication/eccasion-io-authentication.yml
summary_line: 1 scheme
tags:
- Automotive
- Used Cars
- Electric Vehicles
- Car Auctions
- Marketplace
- MCP
- Netherlands
---
