---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: GBrain Authentication
name_suffix: Authentication
oauth_flows: []
overview: GBrain declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: GBrain
provider_slug: gbrain
scheme_count: 3
schemes:
- applies_to: https://gbrain.io/mcp
  authorization_endpoint: https://gbrain.io/oauth/authorize
  bearer_methods:
  - header
  evidence: read from https://gbrain.io/.well-known/oauth-protected-resource (200) and https://gbrain.io/.well-known/oauth-authorization-server (200); endpoints were not called.
  flows:
  - authorization_code
  - refresh_token
  name: GBrain OAuth (MCP)
  pkce: S256
  registration_endpoint: https://gbrain.io/oauth/register
  revocation_endpoint: https://gbrain.io/oauth/revoke
  scopes_ref: scopes/gbrain-scopes.yml
  token_endpoint: https://gbrain.io/oauth/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  type: oauth2
- applies_to: https://gbrain.io/mcp
  description: Cursor takes a key instead of signing in; so does any AI that only takes a header. A key is for one door - one made for an AI works only where AIs connect, and a terminal's only in a terminal.
  in: header
  name: Per-connection key
  type: apiKey
- applies_to: gbrainio CLI
  description: '`gbrainio terminal connect gbp_…` - run within ten minutes, works once.'
  name: Terminal pairing code
  type: other
slug: gbrain-authentication
source_filename: gbrain-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: GBrain authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://gbrain.io/.well-known/oauth-protected-resource\ndocs: https://gbrain.io/docs/tools/assistants\nschemes:\n- type: oauth2\n  name: GBrain OAuth (MCP)\n  applies_to: https://gbrain.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://gbrain.io/oauth/authorize\n  token_endpoint: https://gbrain.io/oauth/token\n  registration_endpoint: https://gbrain.io/oauth/register\n  revocation_endpoint: https://gbrain.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  bearer_methods:\n  - header\n  scopes_ref: scopes/gbrain-scopes.yml\n  evidence: read from https://gbrain.io/.well-known/oauth-protected-resource (200)\n    and https://gbrain.io/.well-known/oauth-authorization-server (200); endpoints\n    were not called.\n- type: apiKey\n  name: Per-connection key\n  in: header\n  applies_to: https://gbrain.io/mcp\n \
  \ description: Cursor takes a key instead of signing in; so does any AI that only\n    takes a header. A key is for one door - one made for an AI works only where AIs\n    connect, and a terminal's only in a terminal.\n- type: other\n  name: Terminal pairing code\n  applies_to: gbrainio CLI\n  description: '`gbrainio terminal connect gbp_…` - run within ten minutes, works\n    once.'\ntoken_lifetime: A connection lasts a year unless you pick less (30 days at most in\n  a HIPAA organization).\nrelated_docs:\n- https://gbrain.io/docs/tools/terminal\n- https://gbrain.io/docs/tools/permissions\n"
source_yaml_url: https://artifacts.apis.io/gbrain/authentication/gbrain-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Knowledge Management
- Memory
- Model Context Protocol
- Collaboration
- Command Line
---
