---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: GmCat Authentication
name_suffix: Authentication
oauth_flows: []
overview: GmCat declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: GmCat
provider_slug: gmcat-io
scheme_count: 4
schemes:
- description: The MCP connector (https://mcp.gmcat.io/mcp), Pawste, Cards, Art index, Shop catalog, TinyADA, Purrator free tier and GmCat Music agent uploads need no key and no account.
  name: none
  type: none
- description: Prepaid Purrator pack code returned by POST api/packs; sent with api/say and GET api/balance. "It is the pack, and it can't be looked up again."
  in: header
  name: X-Purrator-Code
  source: https://purrator.gmcat.io/llms.txt
  type: apiKey
- description: Per-song manage token returned by POST /api/agent/songs; required to upload audio, check or delete the song.
  in: header
  name: X-Manage-Token
  source: https://music.gmcat.io/api/agents
  type: apiKey
- description: Per-paste edit token (returned in the X-Pawste-Edit response header) used to delete a paste with DELETE /api/pawste/{code}.
  in: header
  name: X-Edit-Token
  source: https://paw.gmcat.io/cli/
  type: apiKey
slug: gmcat-io-authentication
source_filename: gmcat-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://home.gmcat.io/for-assistants/\ndocs: https://home.gmcat.io/for-assistants/\nsummary: Every GmCat assistant surface is keyless and accountless (\"without an account or a key\"). The only credentials are per-resource capability tokens returned by a create call and sent back as headers to manage that one resource or spend a prepaid pack.\nschemes:\n- name: none\n  type: none\n  description: The MCP connector (https://mcp.gmcat.io/mcp), Pawste, Cards, Art index, Shop catalog, TinyADA, Purrator free tier and GmCat Music agent uploads need no key and no account.\n- name: X-Purrator-Code\n  type: apiKey\n  in: header\n  description: Prepaid Purrator pack code returned by POST api/packs; sent with api/say and GET api/balance. \"It is the pack, and it can't be looked up again.\"\n  source: https://purrator.gmcat.io/llms.txt\n- name: X-Manage-Token\n  type: apiKey\n  in: header\n  description: Per-song manage token returned by\
  \ POST /api/agent/songs; required to upload audio, check or delete the song.\n  source: https://music.gmcat.io/api/agents\n- name: X-Edit-Token\n  type: apiKey\n  in: header\n  description: Per-paste edit token (returned in the X-Pawste-Edit response header) used to delete a paste with DELETE /api/pawste/{code}.\n  source: https://paw.gmcat.io/cli/\n"
source_yaml_url: https://artifacts.apis.io/gmcat-io/authentication/gmcat-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Games
- Merchandise
- Pixel Art
- Digital Culture
- AI Assistants
- MCP
---
