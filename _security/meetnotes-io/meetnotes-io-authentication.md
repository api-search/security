---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: meetnotes Authentication
name_suffix: Authentication
oauth_flows: []
overview: meetnotes declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: meetnotes
provider_slug: meetnotes-io
scheme_count: 2
schemes:
- applies_to: https://meetnotes.io/mcp
  authorization_servers:
  - https://lshlrrzlxepkupqnmhxi.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  dynamic_client_registration: documented
  evidence: https://meetnotes.io/en/docs/mcp
  flows:
  - authorizationCode
  name: meetnotes MCP OAuth
  pkce: true
  protected_resource_metadata: https://meetnotes.io/.well-known/oauth-protected-resource
  type: oauth2
- applies_to: REST API (undocumented publicly)
  evidence: https://meetnotes.io/llms.txt
  name: REST API key
  note: Stated in https://meetnotes.io/llms.txt ("API keys - a REST API gives access to the user's own meetings, minutes and tasks"); header name and base URL are not published.
  type: apiKey
slug: meetnotes-io-authentication
source_filename: meetnotes-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://meetnotes.io/en/docs/mcp\ndocs: https://meetnotes.io/en/docs/mcp\nsummary: The MCP server uses OAuth (the docs say OAuth 2.1 with PKCE) with the user's own meetnotes account; no API keys for MCP. Anonymous calls get 401 with a WWW-Authenticate header pointing at RFC 9728 protected-resource metadata, which names a Supabase authorization server. The site's llms.txt also states that API keys give access to a REST API over the user's own meetings, minutes and tasks, but no public reference for that REST API was found.\nschemes:\n  - name: meetnotes MCP OAuth\n    type: oauth2\n    flows: [authorizationCode]\n    pkce: true\n    dynamic_client_registration: documented\n    applies_to: https://meetnotes.io/mcp\n    protected_resource_metadata: https://meetnotes.io/.well-known/oauth-protected-resource\n    authorization_servers:\n      - https://lshlrrzlxepkupqnmhxi.supabase.co/auth/v1\n    bearer_methods_supported: [header]\n\
  \    evidence: https://meetnotes.io/en/docs/mcp\n  - name: REST API key\n    type: apiKey\n    applies_to: REST API (undocumented publicly)\n    note: Stated in https://meetnotes.io/llms.txt (\"API keys - a REST API gives access to the user's own meetings, minutes and tasks\"); header name and base URL are not published.\n    evidence: https://meetnotes.io/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/meetnotes-io/authentication/meetnotes-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Meeting Minutes
- Transcription
- Artificial Intelligence
- MCP
- Productivity
- Speech-to-Text
- Denmark
---
