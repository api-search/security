---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: bowwowbattle.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: bowwowbattle.com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: bowwowbattle.com
provider_slug: bowwowbattle-com
scheme_count: 2
schemes:
- audience: https://bowwowbattle.com/mcp
  evidence: https://bowwowbattle.com/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://bowwowbattle.com/api/auth/mcp/authorize
      refreshUrl: https://bowwowbattle.com/api/auth/mcp/token
      scopes:
      - openid
      - profile
      - email
      - offline_access
      tokenUrl: https://bowwowbattle.com/api/auth/mcp/token
  name: oauth2
  openid_connect: true
  pkce: S256
  registration: dynamic client registration (registration_endpoint) or client_id metadata document (client_id_metadata_document_supported true)
  revocation: https://bowwowbattle.com/api/auth/mcp/revoke
  type: oauth2
- description: API keys from Settings -> API keys, sent as a bearer token in place of OAuth. API keys come with Top Dog and Champion Ring; a key whose plan has no API access gets 403.
  evidence: https://bowwowbattle.com/mcp-server
  name: apiKey
  scheme: bearer
  type: http
slug: bowwowbattle-com-authentication
source_filename: bowwowbattle-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bowwowbattle.com/mcp-server\n- https://bowwowbattle.com/.well-known/oauth-authorization-server\n- https://bowwowbattle.com/.well-known/oauth-protected-resource\ndocs: https://bowwowbattle.com/mcp-server\nsummary: The MCP server at https://bowwowbattle.com/mcp accepts an OAuth 2.1 bearer token (authorization code + PKCE, per-assistant consent) or, on Top Dog and Champion Ring plans, an API key sent as a bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://bowwowbattle.com/api/auth/mcp/authorize\n      tokenUrl: https://bowwowbattle.com/api/auth/mcp/token\n      refreshUrl: https://bowwowbattle.com/api/auth/mcp/token\n      scopes: [openid, profile, email, offline_access]\n  pkce: S256\n  registration: dynamic client registration (registration_endpoint) or client_id metadata document (client_id_metadata_document_supported true)\n  revocation: https://bowwowbattle.com/api/auth/mcp/revoke\n\
  \  openid_connect: true\n  audience: https://bowwowbattle.com/mcp\n  evidence: https://bowwowbattle.com/.well-known/oauth-authorization-server\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: \"API keys from Settings -> API keys, sent as a bearer token in place of OAuth. API keys come with Top Dog and Champion Ring; a key whose plan has no API access gets 403.\"\n  evidence: https://bowwowbattle.com/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/bowwowbattle-com/authentication/bowwowbattle-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Image Generation
- Pets
- MCP
- Consumer
- Generative AI
---
