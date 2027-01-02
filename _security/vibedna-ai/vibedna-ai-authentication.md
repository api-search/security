---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vibedna Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vibedna declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vibedna
provider_slug: vibedna-ai
scheme_count: 2
schemes:
- applies_to: https://vibedna.ai/api/mcp
  authorization_servers:
  - https://pkedtqaituzfmmwhmjxe.supabase.co/auth/v1
  client_registration: dynamic ("Register automatically")
  evidence: https://vibedna.ai/.well-known/oauth-protected-resource
  name: vibedna-oauth
  type: oauth2
- applies_to: gumroad-dna-mcp (local stdio) calling api.gumroad.com
  env_var: GUMROAD_ACCESS_TOKEN
  evidence: https://github.com/marstudio360/gumroad-dna-mcp
  in: environment
  name: gumroad-access-token
  type: apiKey
slug: vibedna-ai-authentication
source_filename: vibedna-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://vibedna.ai/.well-known/oauth-protected-resource\n- https://vibedna.ai/installs/connector.md\n- https://github.com/marstudio360/gumroad-dna-mcp\ndocs: https://vibedna.ai/installs/connector.md\nsummary: The hosted connector uses OAuth 2.0 with the authorization server advertised in its RFC 9728 protected-resource document; MCP clients register automatically (dynamic client registration) and the user signs in with a Vibedna account. The local GumroadDNA server authenticates to Gumroad with the user's own access token.\nschemes:\n- name: vibedna-oauth\n  type: oauth2\n  applies_to: https://vibedna.ai/api/mcp\n  authorization_servers:\n  - https://pkedtqaituzfmmwhmjxe.supabase.co/auth/v1\n  client_registration: dynamic (\"Register automatically\")\n  evidence: https://vibedna.ai/.well-known/oauth-protected-resource\n- name: gumroad-access-token\n  type: apiKey\n  in: environment\n  env_var: GUMROAD_ACCESS_TOKEN\n  applies_to:\
  \ gumroad-dna-mcp (local stdio) calling api.gumroad.com\n  evidence: https://github.com/marstudio360/gumroad-dna-mcp\n"
source_yaml_url: https://artifacts.apis.io/vibedna-ai/authentication/vibedna-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- AI Agents
- Gumroad
- Creator Tools
- Developer Tools
- Open Source
---
