---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Idea Grasp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Idea Grasp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Idea Grasp
provider_slug: ideagrasp-io
scheme_count: 2
schemes:
- description: MCP clients connecting to https://app.ideagrasp.io/mcp (or /mcp/chatgpt for ChatGPT) complete an OAuth sign-in (Google or Email Magic Link). No scope list for the MCP authorization is published; Google OAuth sign-in is limited to "openid/email/profile only" per https://ideagrasp.io/llms.txt.
  name: mcp-oauth
  type: oauth2
- description: 'Personal or scoped Sub-API keys issued in Studio → API Keys, sent as "Authorization": "Bearer igk_…" in the MCP client config. Up to 25 Sub-API Keys per workspace, each optionally with a per-key credit cap, tool scope or default budget_project (https://ideagrasp.io/multi-agent). Keys can be paused or revoked in Studio. The GitHub README also refers to a personal "sk_..." key from https://ideagrasp.io/studio.'
  format: Bearer igk_…
  header: Authorization
  in: header
  name: bearer-api-key
  scheme: bearer
  type: http
slug: ideagrasp-io-authentication
source_filename: ideagrasp-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://ideagrasp.io/connect\ndocs: https://ideagrasp.io/connect\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  description: >-\n    MCP clients connecting to https://app.ideagrasp.io/mcp (or /mcp/chatgpt for ChatGPT) complete an OAuth sign-in\n    (Google or Email Magic Link). No scope list for the MCP authorization is published; Google OAuth sign-in is\n    limited to \"openid/email/profile only\" per https://ideagrasp.io/llms.txt.\n- name: bearer-api-key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Bearer igk_…'\n  description: >-\n    Personal or scoped Sub-API keys issued in Studio → API Keys, sent as \"Authorization\": \"Bearer igk_…\" in the MCP\n    client config. Up to 25 Sub-API Keys per workspace, each optionally with a per-key credit cap, tool scope or\n    default budget_project (https://ideagrasp.io/multi-agent). Keys can be paused or revoked in Studio. The GitHub\n    README\
  \ also refers to a personal \"sk_...\" key from https://ideagrasp.io/studio.\n"
source_yaml_url: https://artifacts.apis.io/ideagrasp-io/authentication/ideagrasp-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Generative AI
- Video Generation
- Image Generation
- Voice
- Music
- Creative Tools
---
