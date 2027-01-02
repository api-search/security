---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Showrunner Authentication
name_suffix: Authentication
oauth_flows: []
overview: Showrunner declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Showrunner
provider_slug: showrunnerstudio-com
scheme_count: 1
schemes:
- applies_to: https://www.showrunnerstudio.com/api/mcp
  authorization_response_iss_parameter_supported: true
  bearer_methods_supported:
  - header
  client_id_metadata_document_supported: true
  code_challenge_methods_supported:
  - S256
  flows:
    authorizationCode:
      authorizationUrl: https://www.showrunnerstudio.com/api/mcp/auth
      revocationUrl: https://www.showrunnerstudio.com/api/mcp/revoke
      scopes:
      - shows:read
      - assets:read
      - episodes:write
      - video-clips:write
      - episodes:publish
      tokenUrl: https://www.showrunnerstudio.com/api/mcp/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  issuer: https://www.showrunnerstudio.com
  name: oauth2
  token_endpoint_auth_methods_supported:
  - none
  type: oauth2
slug: showrunnerstudio-com-authentication
source_filename: showrunnerstudio-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://www.showrunnerstudio.com/.well-known/oauth-authorization-server\nsummary: The Showrunner MCP resource is protected by OAuth 2.0 bearer tokens (header only) issued by www.showrunnerstudio.com using the authorization-code grant with PKCE S256 for public clients (token_endpoint_auth_methods_supported none), refresh tokens, token revocation and OAuth Client ID Metadata Documents for client registration.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://www.showrunnerstudio.com/api/mcp\n  issuer: https://www.showrunnerstudio.com\n  flows:\n    authorizationCode:\n      authorizationUrl: https://www.showrunnerstudio.com/api/mcp/auth\n      tokenUrl: https://www.showrunnerstudio.com/api/mcp/token\n      revocationUrl: https://www.showrunnerstudio.com/api/mcp/revoke\n      scopes: [shows:read, assets:read, episodes:write, video-clips:write, episodes:publish]\n  grant_types_supported: [authorization_code, refresh_token]\n\
  \  code_challenge_methods_supported: [S256]\n  token_endpoint_auth_methods_supported: [none]\n  bearer_methods_supported: [header]\n  client_id_metadata_document_supported: true\n  authorization_response_iss_parameter_supported: true\n"
source_yaml_url: https://artifacts.apis.io/showrunnerstudio-com/authentication/showrunnerstudio-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Entertainment
- Video
- Generative AI
- Storytelling
- MCP
---
