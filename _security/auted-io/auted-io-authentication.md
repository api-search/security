---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Auted Authentication
name_suffix: Authentication
oauth_flows: []
overview: Auted declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Auted
provider_slug: auted-io
scheme_count: 1
schemes:
- applies_to: https://panel.auted.io/mcp
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: OAuth 2.1 with PKCE; the user signs in with their Auted account and chooses which companies the chat may see.
  flows:
    authorizationCode:
      authorizationUrl: https://panel.auted.io/oauth/autorizar
      refreshUrl: https://panel.auted.io/oauth/token
      scopes:
        auted.leer: read access (the only scope advertised)
      tokenUrl: https://panel.auted.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  registration_endpoint: https://panel.auted.io/oauth/registro
  revocation_endpoint: https://panel.auted.io/oauth/revocar
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: auted-io-authentication
source_filename: auted-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://panel.auted.io/.well-known/oauth-authorization-server\n- https://panel.auted.io/.well-known/oauth-protected-resource\n- https://www.auted.io/chatgpt-y-claude/\ndocs: https://www.auted.io/chatgpt-y-claude/\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://panel.auted.io/mcp\n  description: OAuth 2.1 with PKCE; the user signs in with their Auted account and chooses which companies the chat may see.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://panel.auted.io/oauth/autorizar\n      tokenUrl: https://panel.auted.io/oauth/token\n      refreshUrl: https://panel.auted.io/oauth/token\n      scopes:\n        auted.leer: read access (the only scope advertised)\n  registration_endpoint: https://panel.auted.io/oauth/registro\n  revocation_endpoint: https://panel.auted.io/oauth/revocar\n  grant_types: [authorization_code, refresh_token]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods:\
  \ [none]\n  bearer_methods: [header]\nsummary:\n  primary: oauth2\n  public_clients: true\n  dynamic_client_registration: true\n  note: Authorization server metadata (RFC 8414) and protected resource metadata (RFC 9728) are served anonymously; the MCP endpoint answers 401 with a WWW-Authenticate resource_metadata pointer.\n"
source_yaml_url: https://artifacts.apis.io/auted-io/authentication/auted-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Accounting
- Invoicing
- Tax
- Spain
- MCP
- Artificial Intelligence
- Small Business
---
