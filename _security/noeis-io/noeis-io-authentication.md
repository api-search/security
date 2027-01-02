---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Noeis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noeis declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Noeis
provider_slug: noeis-io
scheme_count: 3
schemes:
- authorization_endpoint: https://www.noeis.io/oauth/chatgpt/authorize
  dynamic_client_registration: https://www.noeis.io/oauth/register
  evidence: https://www.noeis.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  note: A signed-in person approves each connection in the browser; the MCP endpoint answers 401 with a WWW-Authenticate pointing at the RFC 9728 protected-resource metadata.
  pkce: S256
  revocation_endpoint: https://www.noeis.io/oauth/chatgpt/revoke
  scopes:
  - read
  - agent-write
  token_endpoint: https://www.noeis.io/oauth/chatgpt/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- description: A connected-agent token from Settings also works as a Bearer credential; the CLI stores it at ~/.config/noeis/config.json and the stdio package reads NOEIS_TOKEN.
  evidence: https://www.noeis.io/skill.md
  name: agent-token
  scheme: bearer
  type: http
- description: noeis connect opens a browser approval page; the CLI keeps a polling secret and the browser URL carries only an opaque session reference. --no-browser prints the verification URL for a remote host.
  evidence: https://www.noeis.io/skill.md
  name: cli-device-approval
  type: other
slug: noeis-io-authentication
source_filename: noeis-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.noeis.io/skill.md\ndocs: https://www.noeis.io/skill.md\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: https://www.noeis.io/oauth/register\n  authorization_endpoint: https://www.noeis.io/oauth/chatgpt/authorize\n  token_endpoint: https://www.noeis.io/oauth/chatgpt/token\n  revocation_endpoint: https://www.noeis.io/oauth/chatgpt/revoke\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - agent-write\n  evidence: https://www.noeis.io/.well-known/oauth-authorization-server\n  note: A signed-in person approves each connection in the browser; the MCP endpoint answers 401 with a WWW-Authenticate pointing at the RFC 9728 protected-resource metadata.\n- name: agent-token\n  type: http\n  scheme: bearer\n  description: A connected-agent token from Settings also works as a Bearer\
  \ credential; the CLI stores it at ~/.config/noeis/config.json and the stdio package reads NOEIS_TOKEN.\n  evidence: https://www.noeis.io/skill.md\n- name: cli-device-approval\n  type: other\n  description: noeis connect opens a browser approval page; the CLI keeps a polling secret and the browser URL carries only an opaque session reference. --no-browser prints the verification URL for a remote host.\n  evidence: https://www.noeis.io/skill.md\n"
source_yaml_url: https://artifacts.apis.io/noeis-io/authentication/noeis-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Knowledge Management
- Note Taking
- Reading
- Personal Wiki
- MCP
- AI Agents
- Second Brain
---
