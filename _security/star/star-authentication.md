---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Star Authentication
name_suffix: Authentication
oauth_flows: []
overview: Star declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Star
provider_slug: star
scheme_count: 3
schemes:
- description: '`star-sdk auth login` opens a browser page where the creator signs up or logs in and reviews access; "The link fills in the terminal code; manual entry remains a fallback." Permissions are requested per login with `--publish` and `--agent`; a new login replaces the saved connection and does not retain earlier grants. `auth status --json` confirms the account and `auth logout` revokes the saved connection.'
  scopes:
  - publish
  - agent
  surface: star-sdk-cli
  type: browser-approval
- description: The changelog (2026-12-15) says to add https://buildwithstar.com/mcp as a custom connector in Claude and "approve on the Star screen that opens". The protocol details are not documented.
  endpoint: https://buildwithstar.com/mcp
  source: https://buildwithstar.com/changelog
  surface: MCP (Claude custom connector)
  type: oauth-connector
- description: '`npx star-sdk init` writes a gameId to .starrc that is passed to Star.init(); "The gameId is a unique token issued by the Star API."'
  source: https://buildwithstar.com/docs/sdk
  surface: star-sdk (browser leaderboards)
  type: game-id
slug: star-authentication
source_filename: star-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://buildwithstar.com/skills/working-with-star/SKILL.md\ndocs: https://buildwithstar.com/skills/working-with-star/SKILL.md\nname: Star authentication\nschemes:\n- type: browser-approval\n  surface: star-sdk-cli\n  description: '`star-sdk auth login` opens a browser page where the creator signs up or logs in and reviews access; \"The link fills in the terminal code; manual entry remains a fallback.\" Permissions are requested per login with `--publish` and `--agent`; a new login replaces the saved connection and does not retain earlier grants. `auth status --json` confirms the account and `auth logout` revokes the saved connection.'\n  scopes: [publish, agent]\n- type: oauth-connector\n  surface: MCP (Claude custom connector)\n  endpoint: https://buildwithstar.com/mcp\n  description: The changelog (2026-12-15) says to add https://buildwithstar.com/mcp as a custom connector in Claude and \"approve on the Star screen that\
  \ opens\". The protocol details are not documented.\n  source: https://buildwithstar.com/changelog\n- type: game-id\n  surface: star-sdk (browser leaderboards)\n  description: '`npx star-sdk init` writes a gameId to .starrc that is passed to Star.init(); \"The gameId is a unique token issued by the Star API.\"'\n  source: https://buildwithstar.com/docs/sdk\nguidance: Never ask for credentials in chat or put them in game files.\n"
source_yaml_url: https://artifacts.apis.io/star/authentication/star-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Games
- Game Development
- Artificial Intelligence
- Multiplayer
- Hosting
- Leaderboards
- AI Agents
- SDK
---
