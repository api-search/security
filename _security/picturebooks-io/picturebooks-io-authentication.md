---
anonymous_access: false
api_key_in: []
api_specs:
- filename: picturebooks-io-openapi-generated.yml
  format: yaml
  label: PictureBooks Agent API
  slug: picturebooks-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picturebooks-io/openapi/_ae-authored/picturebooks-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PictureBooks Authentication
name_suffix: Authentication
oauth_flows: []
overview: PictureBooks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PictureBooks
provider_slug: picturebooks-io
scheme_count: 2
schemes:
- applies_to: PictureBooks Agent API (https://picturebooks.io/agent/v1)
  description: API key issued once by POST /verify after email verification of a registered agent. Keys support read, generate and keys:manage scopes; generation implies read; billing and key management require keys:manage. Never put keys in browser code or URLs.
  env_vars:
  - PICTUREBOOKS_API_KEY
  - PICTUREBOOKS_API_URL
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  in: header
  name: agentApiKey
  obtain: node picturebooks/scripts/cli/bin/picturebooks.js register --email ...; then verify --agent-uid ... --token ...
  scheme: bearer
  type: http
- applies_to: PictureBooks MCP endpoint (https://picturebooks.io/mcp)
  description: OAuth 2.0 authorization code with PKCE (S256), advertised by RFC 9728 protected-resource metadata at https://picturebooks.io/.well-known/oauth-protected-resource; authorization server https://auth.picturebooks.io (RFC 8414 metadata, dynamic client registration endpoint published).
  evidence:
  - https://picturebooks.io/.well-known/oauth-protected-resource
  - https://auth.picturebooks.io/.well-known/oauth-authorization-server
  - https://auth.picturebooks.io/.well-known/openid-configuration
  flows:
    authorizationCode:
      authorizationUrl: https://picturebooks.io/agent/oauth/authorize
      refreshUrl: https://auth.picturebooks.io/v1/oauth2/token
      scopes:
        offline_access: refresh tokens
        openid: OpenID Connect
        picturebooks:generate: generate stories
        picturebooks:read: read books
      tokenUrl: https://auth.picturebooks.io/v1/oauth2/token
  name: mcpOAuth
  type: oauth2
slug: picturebooks-io-authentication
source_filename: picturebooks-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PictureBooks authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://picturebooks.io/developers\ndocs: https://picturebooks.io/developers#api\nschemes:\n- name: agentApiKey\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  applies_to: PictureBooks Agent API (https://picturebooks.io/agent/v1)\n  description: API key issued once by POST /verify after email verification of a registered agent. Keys support read, generate and keys:manage scopes; generation implies read; billing and key management require keys:manage. Never put keys in browser code or URLs.\n  obtain: node picturebooks/scripts/cli/bin/picturebooks.js register --email ...; then verify --agent-uid ... --token ...\n  env_vars:\n  - PICTUREBOOKS_API_KEY\n  - PICTUREBOOKS_API_URL\n- name: mcpOAuth\n  type: oauth2\n  applies_to: PictureBooks MCP endpoint (https://picturebooks.io/mcp)\n  description: OAuth 2.0 authorization\
  \ code with PKCE (S256), advertised by RFC 9728 protected-resource metadata at https://picturebooks.io/.well-known/oauth-protected-resource; authorization server https://auth.picturebooks.io (RFC 8414 metadata, dynamic client registration endpoint published).\n  flows:\n    authorizationCode:\n      authorizationUrl: https://picturebooks.io/agent/oauth/authorize\n      tokenUrl: https://auth.picturebooks.io/v1/oauth2/token\n      refreshUrl: https://auth.picturebooks.io/v1/oauth2/token\n      scopes:\n        openid: OpenID Connect\n        offline_access: refresh tokens\n        picturebooks:read: read books\n        picturebooks:generate: generate stories\n  evidence:\n  - https://picturebooks.io/.well-known/oauth-protected-resource\n  - https://auth.picturebooks.io/.well-known/oauth-authorization-server\n  - https://auth.picturebooks.io/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/picturebooks-io/authentication/picturebooks-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Children
- Books
- Storytelling
- Image Generation
- MCP
- Agents
---
