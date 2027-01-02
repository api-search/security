---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wondering Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wondering declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wondering
provider_slug: wondering
scheme_count: 2
schemes:
- applies_to: https://wondering.app/mcp
  bearer_methods_supported:
  - header
  evidence:
  - https://wondering.app/.well-known/oauth-protected-resource
  - https://wondering.app/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://wondering.app/oauth/authorize
      refreshUrl: https://wondering.app/oauth/token
      scopes:
        read: Read courses, lessons, due review questions and learner memory
        write: Create courses, add lessons, save learning, record review answers, make lesson videos
      tokenUrl: https://wondering.app/oauth/token
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce:
  - S256
  registration_endpoint: https://wondering.app/oauth/register
  revocation_endpoint: https://wondering.app/oauth/revoke
  token_endpoint_auth_methods_supported:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- description: For terminal agents (Claude Code, Cursor, Codex) the provider documents a session flow - create an auth session, open the auth_url, the user enters a code and clicks Allow, the agent polls for the token. Read from the docs only; not exercised.
  evidence:
  - https://wondering.app/mcp-setup.txt
  name: mcp-auth-session
  type: other
slug: wondering-authentication
source_filename: wondering-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://wondering.app/.well-known/oauth-authorization-server\ndocs: https://wondering.app/docs/ai-assistants\nsummary: The Wondering MCP server is protected by OAuth 2.0 authorization code with PKCE (S256), advertised through RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata, with dynamic client registration. Bearer tokens go in the Authorization header.\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://wondering.app/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://wondering.app/oauth/authorize\n      tokenUrl: https://wondering.app/oauth/token\n      refreshUrl: https://wondering.app/oauth/token\n      scopes:\n        read: Read courses, lessons, due review questions and learner memory\n        write: Create courses, add lessons, save learning, record review answers, make lesson videos\n  pkce: [S256]\n  grant_types_supported: [authorization_code, refresh_token]\n\
  \  registration_endpoint: https://wondering.app/oauth/register\n  revocation_endpoint: https://wondering.app/oauth/revoke\n  token_endpoint_auth_methods_supported: [none, client_secret_post, client_secret_basic]\n  bearer_methods_supported: [header]\n  evidence:\n  - https://wondering.app/.well-known/oauth-protected-resource\n  - https://wondering.app/.well-known/oauth-authorization-server\n- name: mcp-auth-session\n  type: other\n  description: For terminal agents (Claude Code, Cursor, Codex) the provider documents a session flow - create an auth session, open the auth_url, the user enters a code and clicks Allow, the agent polls for the token. Read from the docs only; not exercised.\n  evidence:\n  - https://wondering.app/mcp-setup.txt\n"
source_yaml_url: https://artifacts.apis.io/wondering/authentication/wondering-authentication.yml
summary_line: 2 schemes
tags:
- Personalized Learning
- AI Tutor
- Spaced Repetition
- Education
- Microlearning
- MCP
- Mobile App
---
