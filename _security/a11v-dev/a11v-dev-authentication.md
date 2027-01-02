---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Audio Plugin Soko-kun Authentication
name_suffix: Authentication
oauth_flows: []
overview: Audio Plugin Soko-kun declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Audio Plugin Soko-kun
provider_slug: a11v-dev
scheme_count: 2
schemes:
- applies_to:
  - search_plugins
  - get_plugin
  name: anonymous
  quote: Searching and viewing details work without signing in to GitHub.
  type: none
- applies_to:
  - submit_plugin
  - list_my_plugins
  authorization_endpoint: https://audio-soko-kun.a11v.dev/authorize
  bearer_methods:
  - header
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  identity_provider: GitHub
  name: github-oauth
  pkce: S256
  quote: To submit a repository, sign in with GitHub from the MCP client (in Claude Code, run /mcp; in Codex, run codex mcp login audio-plugin-soko-kun). This platform itself never gets write access to your GitHub repositories.
  registration_endpoint: https://audio-soko-kun.a11v.dev/oauth/register
  token_endpoint: https://audio-soko-kun.a11v.dev/oauth/token
  type: oauth2
slug: a11v-dev-authentication
source_filename: a11v-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://audio-soko-kun.a11v.dev/about?lang=en\n- https://audio-soko-kun.a11v.dev/.well-known/oauth-authorization-server\n- https://audio-soko-kun.a11v.dev/.well-known/oauth-protected-resource/mcp\ndocs: https://audio-soko-kun.a11v.dev/about?lang=en\nschemes:\n- name: anonymous\n  type: none\n  applies_to: [search_plugins, get_plugin]\n  quote: Searching and viewing details work without signing in to GitHub.\n- name: github-oauth\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  identity_provider: GitHub\n  authorization_endpoint: https://audio-soko-kun.a11v.dev/authorize\n  token_endpoint: https://audio-soko-kun.a11v.dev/oauth/token\n  registration_endpoint: https://audio-soko-kun.a11v.dev/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  bearer_methods: [header]\n  applies_to: [submit_plugin, list_my_plugins]\n  quote: To submit a repository, sign in with GitHub from the MCP client (in Claude\
  \ Code, run /mcp; in Codex, run codex mcp login audio-plugin-soko-kun). This platform itself never gets write access to your GitHub repositories.\n"
source_yaml_url: https://artifacts.apis.io/a11v-dev/authentication/a11v-dev-authentication.yml
summary_line: 2 schemes
tags:
- Audio Plugins
- MCP
- Plugin Registry
- Music Production
- Open Source
- Software Supply Chain
---
