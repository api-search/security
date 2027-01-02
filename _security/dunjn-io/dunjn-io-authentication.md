---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dunjn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dunjn declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dunjn
provider_slug: dunjn-io
scheme_count: 2
schemes:
- flows:
    authorizationCode:
      authorizationUrl: https://app.dunjn.io/api/oauth/authorize
      refreshUrl: https://app.dunjn.io/api/oauth/token
      scopes:
        dunjn:rag: Semantic search (optional, off by default)
        dunjn:read: Read campaigns, entities, sessions, notes, roll tables, images
        dunjn:write: Create and edit entities, relations, sessions, encounters, notes, tags, roll tables; upload images
      tokenUrl: https://app.dunjn.io/api/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  recommended: true
  registration_endpoint: https://app.dunjn.io/api/oauth/register
  revocation_endpoint: https://app.dunjn.io/api/oauth/revoke
  token_endpoint_auth_methods:
  - none
  type: oauth2
- header: Authorization
  name: personalApiKey
  note: Generated under Profile > API keys; can be read-only and restricted to specific campaigns; up to 20 active keys per account; revocable.
  prefix: dunjn_pak_
  scheme: bearer
  type: http
slug: dunjn-io-authentication
source_filename: dunjn-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://dunjn.io/en/docs/connect-an-ai/\n- https://app.dunjn.io/.well-known/oauth-authorization-server\n- https://app.dunjn.io/.well-known/oauth-protected-resource\ndocs: https://dunjn.io/en/docs/connect-an-ai/\nsummary: MCP endpoint accepts OAuth 2.1 authorization code with PKCE (S256, public clients, dynamic client registration) or a personal API key sent as a Bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.dunjn.io/api/oauth/authorize\n      tokenUrl: https://app.dunjn.io/api/oauth/token\n      refreshUrl: https://app.dunjn.io/api/oauth/token\n      scopes:\n        dunjn:read: Read campaigns, entities, sessions, notes, roll tables, images\n        dunjn:write: Create and edit entities, relations, sessions, encounters, notes, tags, roll tables; upload images\n        dunjn:rag: Semantic search (optional, off by default)\n  pkce: S256\n  registration_endpoint:\
  \ https://app.dunjn.io/api/oauth/register\n  revocation_endpoint: https://app.dunjn.io/api/oauth/revoke\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  recommended: true\n- name: personalApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  prefix: dunjn_pak_\n  note: Generated under Profile > API keys; can be read-only and restricted to specific campaigns; up to 20 active keys per account; revocable.\n"
source_yaml_url: https://artifacts.apis.io/dunjn-io/authentication/dunjn-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Tabletop RPG
- Games
- Wiki
- MCP
- AI Agents
- OAuth
- Game Master Tools
---
