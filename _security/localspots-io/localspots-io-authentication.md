---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: LocalSpots Authentication
name_suffix: Authentication
oauth_flows: []
overview: LocalSpots declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LocalSpots
provider_slug: localspots-io
scheme_count: 1
schemes:
- applies_to: https://localspots.io/mcp
  evidence: In any other assistant that accepts a remote MCP server, add the same URL and choose no sign-in.
  name: none
  type: none
slug: localspots-io-authentication
source_filename: localspots-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://localspots.io/support\ndocs: https://localspots.io/support\nsummary: >-\n  The public MCP connector at https://localspots.io/mcp is anonymous: the support page says to \"choose no sign-in\" and\n  that \"No account is needed.\" Anonymous initialize and tools/list calls succeeded on 2026-12-25. The consumer app signs\n  in with Apple, Google or email (privacy notice), which is not a public developer surface.\nschemes:\n- name: none\n  type: none\n  applies_to: https://localspots.io/mcp\n  evidence: In any other assistant that accepts a remote MCP server, add the same URL and choose no sign-in.\n"
source_yaml_url: https://artifacts.apis.io/localspots-io/authentication/localspots-io-authentication.yml
summary_line: 1 scheme
tags:
- Travel
- City Guides
- Itinerary Planning
- Local Recommendations
- Maps
- MCP
- Consumer App
---
