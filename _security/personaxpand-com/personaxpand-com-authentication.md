---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PersonaXpand Authentication
name_suffix: Authentication
oauth_flows: []
overview: PersonaXpand declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PersonaXpand
provider_slug: personaxpand-com
scheme_count: 1
schemes:
- applies_to: https://personaxpand.com/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  dynamic_client_registration: https://personaxpand.com/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://personaxpand.com/oauth/authorize
      refreshUrl: https://personaxpand.com/oauth/token
      scopes:
        mcp:act: Read and act - also lets it post, schedule and reply
        mcp:read: Read only - lets the assistant look
      tokenUrl: https://personaxpand.com/oauth/token
  name: mcpOAuth
  note: Read from the provider's published OAuth authorization-server and protected-resource metadata; the token and registration endpoints were not called.
  pkce: S256
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: personaxpand-com-authentication
source_filename: personaxpand-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PersonaXpand authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://personaxpand.com/.well-known/oauth-authorization-server\ndocs: https://personaxpand.com/features/ai-assistants\nschemes:\n  - name: mcpOAuth\n    type: oauth2\n    applies_to: https://personaxpand.com/mcp\n    flows:\n      authorizationCode:\n        authorizationUrl: https://personaxpand.com/oauth/authorize\n        tokenUrl: https://personaxpand.com/oauth/token\n        refreshUrl: https://personaxpand.com/oauth/token\n        scopes:\n          mcp:read: Read only - lets the assistant look\n          mcp:act: Read and act - also lets it post, schedule and reply\n    pkce: S256\n    dynamic_client_registration: https://personaxpand.com/oauth/register\n    client_id_metadata_document_supported: true\n    token_endpoint_auth_methods: [none]\n    bearer_methods: [header]\n    note: Read from the provider's published OAuth authorization-server and protected-resource metadata; the token\
  \ and registration endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/personaxpand-com/authentication/personaxpand-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing and Advertising
- Social Media
- Social Media Management
- MCP
- AI Assistant
- Analytics
---
