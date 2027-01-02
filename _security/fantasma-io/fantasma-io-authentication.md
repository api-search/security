---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fantasma Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fantasma declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fantasma
provider_slug: fantasma-io
scheme_count: 2
schemes:
- applies_to: https://www.fantasma.io/api/mcp
  authorization_servers:
  - https://aymogbtewfmnxfklnvpk.supabase.co/auth/v1
  bearer: true
  dynamic_client_registration: documented (Claude flow "OAuth client - Register automatically")
  evidence_status: 401 with WWW-Authenticate Bearer resource_metadata (probed 2026-12-25)
  name: mcpOAuth
  permissions:
  - Build
  - Publish
  protected_resource_metadata: https://www.fantasma.io/.well-known/oauth-protected-resource/api/mcp
  type: oauth2
- direction: outbound
  docs: https://www.fantasma.io/docs/connect-ghost-xcw5e
  name: ghostAdminKey
  note: To publish, a user pastes a Ghost Admin API key or Staff access token into Project settings > Ghost; Fantasma uses it against the user's Ghost site. Agents never receive it.
  type: apiKey
slug: fantasma-io-authentication
source_filename: fantasma-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.fantasma.io/docs/connect-ai-agent-9lxea.md\n- https://www.fantasma.io/.well-known/oauth-protected-resource/api/mcp\n- https://www.fantasma.io/docs/sign-in-0mj2n.md\ndocs: https://www.fantasma.io/docs/connect-ai-agent-9lxea\nsummary: The only machine surface is the remote MCP server at https://www.fantasma.io/api/mcp, protected by OAuth 2.0 bearer tokens issued by a Supabase Auth authorization server, discovered through RFC 9728 protected-resource metadata. There is no API key. Users sign in with an emailed link or Google; the consent page grants an app Build and/or Publish.\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://www.fantasma.io/api/mcp\n  bearer: true\n  protected_resource_metadata: https://www.fantasma.io/.well-known/oauth-protected-resource/api/mcp\n  authorization_servers:\n  - https://aymogbtewfmnxfklnvpk.supabase.co/auth/v1\n  dynamic_client_registration: documented (Claude flow\
  \ \"OAuth client - Register automatically\")\n  permissions: [Build, Publish]\n  evidence_status: 401 with WWW-Authenticate Bearer resource_metadata (probed 2026-12-25)\n- name: ghostAdminKey\n  type: apiKey\n  direction: outbound\n  note: To publish, a user pastes a Ghost Admin API key or Staff access token into Project settings > Ghost; Fantasma uses it against the user's Ghost site. Agents never receive it.\n  docs: https://www.fantasma.io/docs/connect-ghost-xcw5e\n"
source_yaml_url: https://artifacts.apis.io/fantasma-io/authentication/fantasma-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Ghost
- Themes
- Website Builder
- MCP
- AI Agents
- No-Code
- Publishing
---
