---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: illimité Authentication
name_suffix: Authentication
oauth_flows: []
overview: illimité declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: illimité
provider_slug: illimite-io
scheme_count: 2
schemes:
- authorization_url: https://illimite.io/oauth/authorize
  client_id_metadata_document_supported: true
  evidence: https://illimite.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  pkce: S256
  registration_endpoint: https://illimite.io/oauth/register
  revocation_endpoint: https://illimite.io/oauth/revoke
  scopes:
  - boards:read
  - boards:write
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://illimite.io/oauth/token
  type: oauth2
- description: 'If the app wants an API key or token instead, make an access key in illimité under Settings → Connected apps, Make an access key. Choose whether it may read and change your boards, or only read them. The app sends it as the header Authorization: Bearer followed by the key.'
  evidence: https://illimite.io/connect
  name: Access key
  scheme: bearer
  type: http
slug: illimite-io-authentication
source_filename: illimite-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://illimite.io/connect\ndocs: https://illimite.io/connect\nschemes:\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  authorization_url: https://illimite.io/oauth/authorize\n  token_url: https://illimite.io/oauth/token\n  registration_endpoint: https://illimite.io/oauth/register\n  revocation_endpoint: https://illimite.io/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  client_id_metadata_document_supported: true\n  scopes:\n  - boards:read\n  - boards:write\n  - offline_access\n  evidence: https://illimite.io/.well-known/oauth-authorization-server\n- type: http\n  scheme: bearer\n  name: Access key\n  description: 'If the app wants an API key or token instead, make an access key in illimité under Settings → Connected apps, Make an access key. Choose whether it may read and change your boards, or only read them. The app sends it as the header Authorization: Bearer followed by the key.'\n  evidence: https://illimite.io/connect\n\
  notes:\n- The key is shown once, and works until you remove it or change your password.\n- Changing your password removes every connected app at once.\n"
source_yaml_url: https://artifacts.apis.io/illimite-io/authentication/illimite-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Project Management
- Kanban
- Task Management
- MCP
- AI Agents
- Productivity
- Collaboration
---
