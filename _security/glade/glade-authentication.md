---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: GladeKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: GladeKit declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: GladeKit
provider_slug: glade
scheme_count: 3
schemes:
- description: '"Sign-in (email/password or OAuth with Google/GitHub) is handled by our backend. The app keeps session tokens locally and sends them with requests to our backend for authorization."'
  identity_providers:
  - email/password
  - Google
  - GitHub
  name: GladeKit account sign-in (desktop app)
  source: https://www.gladekit.com/docs/security
  type: session
- description: Optional key set in the MCP client config's env field to unlock the paid cloud features (RAG knowledge base, cross-session memory, convention extraction). "All core features are free and local. The cloud intelligence layer is optional and requires a GLADEKIT_API_KEY."
  env_var: GLADEKIT_API_KEY
  in: env
  name: GLADEKIT_API_KEY (MCP cloud intelligence)
  source: https://github.com/Glade-tool/glade-mcp
  type: apiKey
- description: The local Godot bridge (bound to 127.0.0.1) requires a per-session token (~/.gladekit/godot-bridge-<port>.token) on every request except health. The Unity bridge enforces localhost access control.
  in: file
  name: Godot bridge per-session token
  source: https://github.com/Glade-tool/glade-mcp
  type: apiKey
slug: glade-authentication
source_filename: glade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.gladekit.com/docs/security\ndocs: https://www.gladekit.com/docs/security\nname: GladeKit authentication\nnote: GladeKit publishes no public HTTP API and no OpenAPI. These schemes are the ones its docs and its MCP README describe for the desktop app and the local MCP server.\nschemes:\n- name: GladeKit account sign-in (desktop app)\n  type: session\n  description: '\"Sign-in (email/password or OAuth with Google/GitHub) is handled by our backend. The app keeps session tokens locally and sends them with requests to our backend for authorization.\"'\n  identity_providers: [email/password, Google, GitHub]\n  source: https://www.gladekit.com/docs/security\n- name: GLADEKIT_API_KEY (MCP cloud intelligence)\n  type: apiKey\n  in: env\n  env_var: GLADEKIT_API_KEY\n  description: Optional key set in the MCP client config's env field to unlock the paid cloud features (RAG knowledge base, cross-session memory, convention extraction).\
  \ \"All core features are free and local. The cloud intelligence layer is optional and requires a GLADEKIT_API_KEY.\"\n  source: https://github.com/Glade-tool/glade-mcp\n- name: Godot bridge per-session token\n  type: apiKey\n  in: file\n  description: The local Godot bridge (bound to 127.0.0.1) requires a per-session token (~/.gladekit/godot-bridge-<port>.token) on every request except health. The Unity bridge enforces localhost access control.\n  source: https://github.com/Glade-tool/glade-mcp\n"
source_yaml_url: https://artifacts.apis.io/glade/authentication/glade-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Game Development
- Unity
- Godot
- MCP
- AI Agents
- Developer Tools
---
