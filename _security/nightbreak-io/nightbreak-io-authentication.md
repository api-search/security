---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Nightbreak Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nightbreak declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Nightbreak
provider_slug: nightbreak-io
scheme_count: 2
schemes:
- applies_to: Nightbreak Public JSON API
  evidence: 'Public JSON (no sign-in): Read-only, signed out.'
  name: none
  type: none
- applies_to: Nightbreak Forge MCP Server
  evidence: 'No account or key. Read-only: it stores nothing it is sent and cannot reach anyone''s server or files.'
  name: none
  type: none
slug: nightbreak-io-authentication
source_filename: nightbreak-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Nightbreak authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://nightbreak.io/llms.txt\ndocs: https://nightbreak.io/llms.txt\nschemes:\n- name: none\n  type: none\n  applies_to: Nightbreak Public JSON API\n  evidence: 'Public JSON (no sign-in): Read-only, signed out.'\n- name: none\n  type: none\n  applies_to: Nightbreak Forge MCP Server\n  evidence: 'No account or key. Read-only: it stores nothing it is sent and cannot reach anyone''s server or files.'\nnote: Minecraft servers link to a Nightbreak account through a device-style flow (/nightbreaklogin prints a link and short code, approved in the\n  browser within 30 minutes) or a server token from the account page; that flow is documented for the plugins, not for the public JSON API, and\n  was not exercised.\ndocs_additional:\n- https://forge.nightbreak.io/llms.txt\n- https://wiki.nightbreak.io/global/nightbreak_account_linking_and_tokens/\n"
source_yaml_url: https://artifacts.apis.io/nightbreak-io/authentication/nightbreak-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Minecraft
- Gaming
- Plugins
- Game Modding
- MCP
- Content Marketplace
- Java
- Open Source
---
