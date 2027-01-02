---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EdgeBook Authentication
name_suffix: Authentication
oauth_flows: []
overview: EdgeBook declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EdgeBook
provider_slug: edgebook-io
scheme_count: 1
schemes:
- applies_to: https://edgebook-mcp.alexdubelko.workers.dev/mcp
  authorization_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/authorize
  code_challenge_methods:
  - S256
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://edgebook-mcp.alexdubelko.workers.dev
  name: oauth2
  note: Values read from the published authorization-server metadata; endpoints not called.
  registration_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/register
  scopes:
  - edgebook:read
  - edgebook:write
  - edgebook:images
  - edgebook:archive
  - offline_access
  token_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/token
  type: oauth2
slug: edgebook-io-authentication
source_filename: edgebook-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.edgebook.io/integrations/mcp\n- https://edgebook-mcp.alexdubelko.workers.dev/.well-known/oauth-authorization-server\ndocs: https://docs.edgebook.io/integrations/mcp\nsummary: OAuth 2.1 with dynamic client registration for the remote MCP server; EdgeBook never issues an API key for this integration.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  issuer: https://edgebook-mcp.alexdubelko.workers.dev\n  authorization_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/authorize\n  token_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/token\n  registration_endpoint: https://edgebook-mcp.alexdubelko.workers.dev/register\n  scopes:\n  - edgebook:read\n  - edgebook:write\n  - edgebook:images\n  - edgebook:archive\n  - offline_access\n  code_challenge_methods:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  applies_to: https://edgebook-mcp.alexdubelko.workers.dev/mcp\n\
  \  note: Values read from the published authorization-server metadata; endpoints not called.\n"
source_yaml_url: https://artifacts.apis.io/edgebook-io/authentication/edgebook-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Trading Journal
- Trading
- Fintech
- MCP
- AI Agents
- OAuth
---
