---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Freedom Track Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freedom Track declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Freedom Track
provider_slug: freedomtrack-io
scheme_count: 1
schemes:
- applies_to: https://api.freedomtrack.io/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://api.freedomtrack.io/authorize
      refreshUrl: https://api.freedomtrack.io/token
      scopes:
        ft:read: read
        ft:write: write
      tokenUrl: https://api.freedomtrack.io/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://api.freedomtrack.io/register
  revocation_endpoint: https://api.freedomtrack.io/revoke
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: freedomtrack-io-authentication
source_filename: freedomtrack-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.freedomtrack.io/.well-known/oauth-authorization-server\n- https://api.freedomtrack.io/.well-known/oauth-protected-resource/mcp\n- https://api.freedomtrack.io/mcp\ndocs: https://freedomtrack.io/ai-agent\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.freedomtrack.io/authorize\n      tokenUrl: https://api.freedomtrack.io/token\n      refreshUrl: https://api.freedomtrack.io/token\n      scopes:\n        ft:read: read\n        ft:write: write\n  pkce:\n  - S256\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  registration_endpoint: https://api.freedomtrack.io/register\n  revocation_endpoint: https://api.freedomtrack.io/revoke\n  bearer_methods:\n  - header\n  applies_to: https://api.freedomtrack.io/mcp\nsummary: 'MCP-spec OAuth 2.1: RFC 9728 protected-resource\
  \ metadata, RFC 8414 authorization-server metadata, dynamic client\n  registration and PKCE S256. No API keys (\"There''s no API key to copy: you sign in and approve access\"). Endpoints recorded\n  from the metadata documents only; none were called.'\n"
source_yaml_url: https://artifacts.apis.io/freedomtrack-io/authentication/freedomtrack-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Personal Finance
- Financial Independence
- Budgeting
- MCP
- Fintech
- AI Agents
---
