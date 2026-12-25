---
anonymous_access: false
api_key_in: []
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pujie Watch Faces Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pujie Watch Faces secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pujie Watch Faces
provider_slug: pujie-io
scheme_count: 1
schemes:
- api_key_supported: false
  applies_to: https://mcp.pujie.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  description: 'Remote MCP server with sign-in via OAuth. The docs say "support sign-in with OAuth, because that''s what opens Pujie''s connect page. A field for a fixed API key or token won''t work." For ChatGPT, "Pujie needs no client ID or secret: ChatGPT registers itself." The user approves each assistant in the Pujie phone app with an eight-character code that expires after 10 minutes.'
  dynamic_client_registration: https://mcp.pujie.io/register
  evidence:
  - status: 200
    url: https://mcp.pujie.io/.well-known/oauth-authorization-server
  - status: 200
    url: https://mcp.pujie.io/.well-known/oauth-protected-resource/mcp
  - observed: 'www-authenticate: Bearer realm="OAuth", resource_metadata="https://mcp.pujie.io/.well-known/oauth-protected-resource/mcp", scope="mcp"'
    status: 401
    url: https://mcp.pujie.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.pujie.io/authorize
      refreshUrl: https://mcp.pujie.io/token
      scopes:
        mcp: Access to the Pujie MCP server (the only scope advertised)
      tokenUrl: https://mcp.pujie.io/token
  name: pujieMcpOAuth
  pkce: S256
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  - private_key_jwt
  type: oauth2
slug: pujie-io-authentication
source_filename: pujie-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pujie.io/documentation/ai-assistants/other\ndocs: https://pujie.io/documentation/ai-assistants/connect\nsummary:\n  types:\n  - oauth2\n  note: No OpenAPI is published. The only API surface is the remote MCP server at https://mcp.pujie.io/mcp. The profile below is read from the docs plus the server's published OAuth discovery documents and its 401 challenge (GET only).\nschemes:\n- name: pujieMcpOAuth\n  type: oauth2\n  applies_to: https://mcp.pujie.io/mcp\n  description: >-\n    Remote MCP server with sign-in via OAuth. The docs say \"support sign-in with OAuth, because that's what opens Pujie's connect page. A field for a fixed API key or token won't work.\" For ChatGPT, \"Pujie needs no client ID or secret: ChatGPT registers itself.\" The user approves each assistant in the Pujie phone app with an eight-character code that expires after 10 minutes.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.pujie.io/authorize\n\
  \      tokenUrl: https://mcp.pujie.io/token\n      refreshUrl: https://mcp.pujie.io/token\n      scopes:\n        mcp: Access to the Pujie MCP server (the only scope advertised)\n  pkce: S256\n  dynamic_client_registration: https://mcp.pujie.io/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none, private_key_jwt]\n  bearer_methods: [header]\n  api_key_supported: false\n  evidence:\n  - url: https://mcp.pujie.io/.well-known/oauth-authorization-server\n    status: 200\n  - url: https://mcp.pujie.io/.well-known/oauth-protected-resource/mcp\n    status: 200\n  - url: https://mcp.pujie.io/mcp\n    status: 401\n    observed: 'www-authenticate: Bearer realm=\"OAuth\", resource_metadata=\"https://mcp.pujie.io/.well-known/oauth-protected-resource/mcp\", scope=\"mcp\"'\n"
source_yaml_url: https://artifacts.apis.io/pujie-io/authentication/pujie-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Wear OS
- Watch Faces
- Android
- Smartwatches
- Design Tools
- AI Assistants
- MCP
---
