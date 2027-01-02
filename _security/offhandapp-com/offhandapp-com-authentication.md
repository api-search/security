---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Offhand Authentication
name_suffix: Authentication
oauth_flows: []
overview: Offhand declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Offhand
provider_slug: offhandapp-com
scheme_count: 2
schemes:
- applies_to: https://offhandapp.com/mcp
  authorization_endpoint: https://offhandapp.com/authorize
  flows:
  - authorization_code
  - refresh_token
  - device_code
  identity_providers:
  - Apple
  - Google
  metadata: https://offhandapp.com/.well-known/oauth-authorization-server
  pkce: S256
  protected_resource_metadata: https://offhandapp.com/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://offhandapp.com/oauth/register
  token_endpoint: https://offhandapp.com/oauth/token
  type: oauth2
  version: OAuth 2.1
- applies_to: Muse only
  note: Muse connects with an API key from Connect Muse.
  type: apiKey
slug: offhandapp-com-authentication
source_filename: offhandapp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Offhand authentication\ngenerated: '2026-12-19'\nmethod: searched\nsource: https://offhandapp.com/docs/mcp\ndocs: https://offhandapp.com/docs/mcp\nschemes:\n- type: oauth2\n  version: OAuth 2.1\n  flows: [authorization_code, refresh_token, device_code]\n  pkce: S256\n  authorization_endpoint: https://offhandapp.com/authorize\n  token_endpoint: https://offhandapp.com/oauth/token\n  registration_endpoint: https://offhandapp.com/oauth/register\n  metadata: https://offhandapp.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://offhandapp.com/.well-known/oauth-protected-resource/mcp\n  identity_providers: [Apple, Google]\n  applies_to: https://offhandapp.com/mcp\n- type: apiKey\n  note: Muse connects with an API key from Connect Muse.\n  applies_to: Muse only\n"
source_yaml_url: https://artifacts.apis.io/offhandapp-com/authentication/offhandapp-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Collaboration
- Task Management
- MCP
- AI Agents
---
