---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: immut Authentication
name_suffix: Authentication
oauth_flows: []
overview: immut declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: immut
provider_slug: immut-io
scheme_count: 3
schemes:
- applies_to:
  - https://app.immut.io/deck/agent/connect/mcp
  authorization_url: https://app.immut.io/deck/agent/oauth/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: immut OAuth (MCP connector)
  note: Sign-in is OAuth 2.1 with PKCE (S256) and dynamic client registration. A key lasts an hour. A refresh token lasts 30 days and changes each time it is used. Sign-in itself is a 6-digit code immut emails to the user.
  pkce: S256
  registration_url: https://app.immut.io/deck/agent/oauth/register
  scopes:
  - founder
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://app.immut.io/deck/agent/oauth/token
  type: oauth2
- applies_to:
  - https://investors.immut.io/deck/ai/connect/mcp
  authorization_server: https://investors.immut.io/deck/ai
  bearer_methods:
  - header
  name: immut OAuth (investor MCP server)
  pkce: S256
  resource_metadata: https://investors.immut.io/.well-known/oauth-protected-resource/deck/ai/connect/mcp
  scopes:
  - investor
  type: oauth2
- applies_to:
  - https://app.immut.io/deck/agent/mcp
  header: 'Authorization: Bearer <key>'
  name: Connect your agent key
  note: The founder makes a key at https://app.immut.io/deck, under Connect your agent (per https://app.immut.io/skills/). Claude Code gets a one-line install holding the key, shown only once.
  scheme: bearer
  type: http
slug: immut-io-authentication
source_filename: immut-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.immut.io/skills/investor-connector.md\n- https://app.immut.io/skills/\n- https://app.immut.io/.well-known/oauth-authorization-server\n- https://app.immut.io/.well-known/oauth-protected-resource\ndocs: https://www.immut.io/skills/investor-connector.md\nschemes:\n- name: immut OAuth (MCP connector)\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.immut.io/deck/agent/oauth/authorize\n  token_url: https://app.immut.io/deck/agent/oauth/token\n  registration_url: https://app.immut.io/deck/agent/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - founder\n  - offline_access\n  bearer_methods:\n  - header\n  applies_to:\n  - https://app.immut.io/deck/agent/connect/mcp\n  note: Sign-in is OAuth 2.1 with PKCE (S256) and dynamic client registration. A key lasts an hour. A refresh token lasts 30\
  \ days and changes each time it is used. Sign-in itself is a 6-digit code immut\n    emails to the user.\n- name: immut OAuth (investor MCP server)\n  type: oauth2\n  pkce: S256\n  authorization_server: https://investors.immut.io/deck/ai\n  scopes:\n  - investor\n  bearer_methods:\n  - header\n  resource_metadata: https://investors.immut.io/.well-known/oauth-protected-resource/deck/ai/connect/mcp\n  applies_to:\n  - https://investors.immut.io/deck/ai/connect/mcp\n- name: Connect your agent key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key>'\n  applies_to:\n  - https://app.immut.io/deck/agent/mcp\n  note: The founder makes a key at https://app.immut.io/deck, under Connect your agent (per https://app.immut.io/skills/). Claude Code gets a one-line install holding the key, shown only once.\n"
source_yaml_url: https://artifacts.apis.io/immut-io/authentication/immut-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Fundraising
- Pitch Decks
- Investor
- Startups
- MCP
- Artificial Intelligence
- Venture Capital
---
