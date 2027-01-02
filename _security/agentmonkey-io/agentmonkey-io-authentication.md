---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Agentmonkey Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agentmonkey declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agentmonkey
provider_slug: agentmonkey-io
scheme_count: 1
schemes:
- authorization_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/authorize
  bearer_methods:
  - header
  evidence:
  - https://agentmonkey.io/.well-known/oauth-protected-resource
  - https://agentmonkey.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: oauth2
  note: Endpoints read from the provider-served discovery documents (HTTP 200); not called.
  pkce:
  - S256
  - plain
  registration_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/clients/register
  token_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: agentmonkey-io-authentication
source_filename: agentmonkey-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://agentmonkey.io/mcp-server\ndocs: https://agentmonkey.io/mcp-server\nsummary: The remote MCP server uses OAuth 2.1 sign-in with an Agentmonkey account (no API keys). Discovery via RFC 9728 protected-resource metadata pointing at a Supabase Auth authorization server that supports authorization_code + refresh_token, PKCE (S256), and dynamic client registration.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce:\n  - S256\n  - plain\n  authorization_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/token\n  registration_endpoint: https://iifleksbgccfcvzjxkrm.supabase.co/auth/v1/oauth/clients/register\n  bearer_methods:\n  - header\n  evidence:\n  - https://agentmonkey.io/.well-known/oauth-protected-resource\n  - https://agentmonkey.io/.well-known/oauth-authorization-server\n  note: Endpoints\
  \ read from the provider-served discovery documents (HTTP 200); not called.\n"
source_yaml_url: https://artifacts.apis.io/agentmonkey-io/authentication/agentmonkey-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Browser Extension
- Userscripts
- Artificial Intelligence
- Web Customization
---
