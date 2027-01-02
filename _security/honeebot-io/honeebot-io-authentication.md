---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Honee – cruise · honeefy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Honee – cruise · honeefy declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Honee – cruise · honeefy
provider_slug: honeebot-io
scheme_count: 2
schemes:
- applies_to: https://app.honeebot.io/mcp/cruise
  description: 'Default: "There is no login and no password : anyone who knows the address can use the advisor". The per-client key is part of the URL path (https://app.honeebot.io/mcp/<your-key>).'
  name: Open MCP address
  type: none
- description: If enabled for a client, "Claude and ChatGPT then open the honeebot sign-in window when connecting, and only advisors who belong to your client get through." Optional "One device" mode limits each advisor to one browser and one chat client.
  name: Optional client Login
  optional: true
  type: oauth2
slug: honeebot-io-authentication
source_filename: honeebot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: honee – cruise · honeefy authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://app.honeebot.io/mcp/guide\ndocs: https://app.honeebot.io/mcp/guide\nschemes:\n- type: none\n  name: Open MCP address\n  description: 'Default: \"There is no login and no password : anyone who knows the address can use the advisor\". The per-client key is part of the URL path (https://app.honeebot.io/mcp/<your-key>).'\n  applies_to: https://app.honeebot.io/mcp/cruise\n- type: oauth2\n  name: Optional client Login\n  description: If enabled for a client, \"Claude and ChatGPT then open the honeebot sign-in window when connecting, and only advisors who belong to your client get through.\" Optional \"One device\" mode limits\n    each advisor to one browser and one chat client.\n  optional: true\nnote: Anonymous initialize/tools/list on the cruise endpoint returned 200 with no credentials (2026-12-25).\n"
source_yaml_url: https://artifacts.apis.io/honeebot-io/authentication/honeebot-io-authentication.yml
summary_line: 2 schemes
tags:
- Travel
- Cruises
- AI Assistant
- MCP
- Tourism
- Booking
- Germany
---
