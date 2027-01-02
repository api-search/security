---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SlideGeneratorAI.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: SlideGeneratorAI.com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SlideGeneratorAI.com
provider_slug: slidegeneratorai-com
scheme_count: 1
schemes:
- description: OAuth 2.1 authorization-code flow with PKCE (S256). Clients register via a Client ID Metadata Document or RFC 7591 dynamic client registration against the registration endpoint; the issued token is scoped to the MCP resource and renews via refresh_token.
  flows:
    authorization_code:
      authorization_url: https://slidegeneratorai.com/api/auth/mcp/authorize
      refresh_url: https://slidegeneratorai.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      token_url: https://slidegeneratorai.com/api/auth/mcp/token
  name: mcp_oauth
  type: oauth2
slug: slidegeneratorai-com-authentication
source_filename: slidegeneratorai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://slidegeneratorai.com/mcp-server\nname: SlideGeneratorAI.com authentication\nsummary: >-\n  The MCP server at https://slidegeneratorai.com/mcp is protected by OAuth 2.1\n  with PKCE. API keys are not offered. The provider's OAuth protected-resource\n  metadata and authorization-server metadata are served from\n  /.well-known/oauth-protected-resource and\n  /.well-known/oauth-authorization-server, and every supported client (Claude,\n  ChatGPT, Codex, Cursor, VS Code, Windsurf) authorises through that flow.\nschemes:\n  - type: oauth2\n    name: mcp_oauth\n    description: >-\n      OAuth 2.1 authorization-code flow with PKCE (S256). Clients register via\n      a Client ID Metadata Document or RFC 7591 dynamic client registration\n      against the registration endpoint; the issued token is scoped to the MCP\n      resource and renews via refresh_token.\n    flows:\n      authorization_code:\n        authorization_url:\
  \ https://slidegeneratorai.com/api/auth/mcp/authorize\n        token_url: https://slidegeneratorai.com/api/auth/mcp/token\n        refresh_url: https://slidegeneratorai.com/api/auth/mcp/token\n        scopes:\n          - openid\n          - profile\n          - email\n          - offline_access\noauth_protected_resource:\n  url: https://slidegeneratorai.com/.well-known/oauth-protected-resource\n  resource: https://slidegeneratorai.com/mcp\n  authorization_servers:\n    - https://slidegeneratorai.com\n  bearer_methods_supported:\n    - header\n  resource_documentation: https://slidegeneratorai.com/mcp-server\noauth_authorization_server:\n  url: https://slidegeneratorai.com/.well-known/oauth-authorization-server\n  issuer: https://slidegeneratorai.com\n  authorization_endpoint: https://slidegeneratorai.com/api/auth/mcp/authorize\n  token_endpoint: https://slidegeneratorai.com/api/auth/mcp/token\n  userinfo_endpoint: https://slidegeneratorai.com/api/auth/mcp/userinfo\n  jwks_uri: https://slidegeneratorai.com/api/auth/mcp/jwks\n\
  \  registration_endpoint: https://slidegeneratorai.com/api/auth/mcp/register\n  revocation_endpoint: https://slidegeneratorai.com/api/auth/mcp/revoke\n  response_types_supported:\n    - code\n  grant_types_supported:\n    - authorization_code\n    - refresh_token\n  code_challenge_methods_supported:\n    - S256\n  token_endpoint_auth_methods_supported:\n    - client_secret_basic\n    - client_secret_post\n    - none\n  id_token_signing_alg_values_supported:\n    - RS256\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\napi_keys:\n  offered: false\n  note: >-\n    The MCP connector docs state verbatim: \"API keys are not offered. Every\n    client authorises through OAuth.\"\ndocs: https://slidegeneratorai.com/mcp-server\ndocs_additional:\n  - https://slidegeneratorai.com/.well-known/oauth-protected-resource\n  - https://slidegeneratorai.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/slidegeneratorai-com/authentication/slidegeneratorai-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Presentations
- PowerPoint
- Slides
- PPTX
- Document Generation
- MCP
---
