---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cloud Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cloud declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cloud
provider_slug: skkkadoosh-com
scheme_count: 1
schemes:
- applies_to: https://skkkadoosh.com/mcp
  description: Remote MCP server; the owner approves access in their browser the first time ("there is no key to copy"). In Claude Code run /mcp, pick cloud, choose Authenticate; a browser page asks the owner to sign in and approve. Tools answer an auth/401 error when the approval expired or was never done.
  evidence:
  - 'Cloud''s MCP server is remote: `https://skkkadoosh.com/mcp`. The owner approves access in their browser the first time; there is no key to copy.'
  - an auth or 401 error from a tool | the browser approval expired or was never done
  name: mcp-oauth-browser-approval
  observed: 'Preflight probe 2026-11-30: https://skkkadoosh.com/mcp answered 401 unauthenticated (control path 404).'
  type: oauth2
slug: skkkadoosh-com-authentication
source_filename: skkkadoosh-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skkkadoosh.com/docs/agents/connect.md\ndocs: https://skkkadoosh.com/docs/agents/connect.md\nname: Cloud authentication\nschemes:\n- name: mcp-oauth-browser-approval\n  type: oauth2\n  applies_to: https://skkkadoosh.com/mcp\n  description: \"Remote MCP server; the owner approves access in their browser the first time (\\\"there is no key to copy\\\"). In Claude Code run /mcp, pick cloud, choose Authenticate; a browser page asks the owner to sign in and approve. Tools answer an auth/401 error when the approval expired or was never done.\"\n  evidence:\n  - \"Cloud's MCP server is remote: `https://skkkadoosh.com/mcp`. The owner approves access in their browser the first time; there is no key to copy.\"\n  - \"an auth or 401 error from a tool | the browser approval expired or was never done\"\n  observed: \"Preflight probe 2026-11-30: https://skkkadoosh.com/mcp answered 401 unauthenticated (control path 404).\"\nend_user_auth:\n\
  \  description: \"Invited people never create an account: they enter their email and click a one-time sign-in link. The gate passes X-App-User (email) and X-App-Role (viewer, commentor or editor) headers to the owner's app.\"\n  source: https://skkkadoosh.com/docs/agents/invite.md\nnotes: \"Owner credentials for Google Cloud and Neon are entered on a web form (https://skkkadoosh.com/share#link-cloud), never in the agent conversation. No API keys, scopes list or OAuth metadata are documented.\"\n"
source_yaml_url: https://artifacts.apis.io/skkkadoosh-com/authentication/skkkadoosh-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Access Control
- Authentication
- App Sharing
- Google Cloud
- Developer Tools
---
