---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: arcade.fun Authentication
name_suffix: Authentication
oauth_flows: []
overview: arcade.fun declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: arcade.fun
provider_slug: arcade-fun
scheme_count: 3
schemes:
- applies_to: https://arcade.fun/mcp transport and all read-only tools
  description: The public MCP endpoint takes no credentials.
  name: none
  type: none
- applies_to: write tools (start_version, upload_build, update_details, set_* , review_pull_request, set_pr_policy, experience_status, coin_launch_link)
  description: create_experience returns a game id and its manage key; the key is shown once and is the only way back in, from any client.
  in: argument / header
  name: manage key
  parameter: key (MCP tool argument); X-Manage-Key (PUT /api/uploads/<version>/files)
  type: apiKey
- applies_to: Creator Studio projects and Arcade AI credits
  description: Studio projects belong to the wallet used to sign in (terms).
  name: wallet sign-in
  type: wallet
slug: arcade-fun-authentication
source_filename: arcade-fun-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: arcade.fun authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://arcade.fun/build-with-ai.md, MCP initialize instructions at https://arcade.fun/mcp, https://arcade.fun/sdk/online-games.md\nschemes:\n- name: none\n  type: none\n  applies_to: https://arcade.fun/mcp transport and all read-only tools\n  description: The public MCP endpoint takes no credentials.\n- name: manage key\n  type: apiKey\n  in: argument / header\n  parameter: key (MCP tool argument); X-Manage-Key (PUT /api/uploads/<version>/files)\n  applies_to: write tools (start_version, upload_build, update_details, set_* , review_pull_request, set_pr_policy,\n    experience_status, coin_launch_link)\n  description: create_experience returns a game id and its manage key; the key is shown once and is the only way\n    back in, from any client.\n- name: wallet sign-in\n  type: wallet\n  applies_to: Creator Studio projects and Arcade AI credits\n  description: Studio projects belong to the wallet\
  \ used to sign in (terms).\n"
source_yaml_url: https://artifacts.apis.io/arcade-fun/authentication/arcade-fun-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Games
- Browser Games
- Game Development
- MCP
- Publishing
- Creator Tools
- Game Assets
- AI Agents
- Solana
---
