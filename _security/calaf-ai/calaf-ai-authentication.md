---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Calaf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Calaf declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Calaf
provider_slug: calaf-ai
scheme_count: 2
schemes:
- applies_to:
  - https://calaf.ai/api/mcp
  - https://calaf.ai/api/seed-validate
  description: The Calaf Seed Tools MCP server (get_seed_format, validate_seed) and the plain-HTTP seed validator need no authentication ("no auth, CORS-open").
  name: none
  type: none
- applies_to:
  - https://calaf.ai/api/mcp-account
  authorization_server_host_note: The authorization server is hosted on Supabase Auth (issuer https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1), as named by Calaf's own protected-resource metadata. Its endpoints were read from the discovery documents only and never called.
  authorization_server_metadata: https://calaf.ai/.well-known/oauth-authorization-server
  description: The account MCP server uses OAuth with the user's Calaf account. Docs state "the OAuth flow is standard (dynamic client registration + PKCE)" and the README states "Connection uses OAuth 2.1 with dynamic client registration; the assistant never sees credentials." Anonymous requests receive HTTP 401 plus an OAuth challenge, per the MCP authorization spec.
  dynamic_client_registration: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/clients/register
  flows:
    authorizationCode:
      authorizationUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/authorize
      refreshUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/token
      tokenUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/token
  name: calaf_oauth
  permissions_model: Every read and write runs under the connecting user's own account permissions (database row-level security).
  pkce:
  - S256
  - plain
  protected_resource_metadata: https://calaf.ai/.well-known/oauth-protected-resource/api/mcp-account
  revocation: Disconnect from Calaf → Settings → Connected assistants, or from the AI client's own settings.
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
slug: calaf-ai-authentication
source_filename: calaf-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://calaf.ai/connect.md\ndocs: https://calaf.ai/connect.md\nname: Calaf authentication\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://calaf.ai/api/mcp\n  - https://calaf.ai/api/seed-validate\n  description: The Calaf Seed Tools MCP server (get_seed_format, validate_seed) and the plain-HTTP seed validator need no\n    authentication (\"no auth, CORS-open\").\n- name: calaf_oauth\n  type: oauth2\n  applies_to:\n  - https://calaf.ai/api/mcp-account\n  description: The account MCP server uses OAuth with the user's Calaf account. Docs state \"the OAuth flow is standard\n    (dynamic client registration + PKCE)\" and the README states \"Connection uses OAuth 2.1 with dynamic client\n    registration; the assistant never sees credentials.\" Anonymous requests receive HTTP 401 plus an OAuth challenge, per\n    the MCP authorization spec.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/authorize\n\
  \      tokenUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/token\n      refreshUrl: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/token\n  pkce: [S256, plain]\n  dynamic_client_registration: https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1/oauth/clients/register\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post, none]\n  protected_resource_metadata: https://calaf.ai/.well-known/oauth-protected-resource/api/mcp-account\n  authorization_server_metadata: https://calaf.ai/.well-known/oauth-authorization-server\n  authorization_server_host_note: The authorization server is hosted on Supabase Auth (issuer\n    https://pznrdypzxcwyrtfcfawf.supabase.co/auth/v1), as named by Calaf's own protected-resource metadata. Its\n    endpoints were read from the discovery documents only and never called.\n  permissions_model: Every read and write runs under the connecting user's own account permissions (database row-level\n    security).\n  revocation: Disconnect\
  \ from Calaf → Settings → Connected assistants, or from the AI client's own settings.\nevidence:\n- url: https://calaf.ai/connect.md\n  status: 200\n- url: https://github.com/gallaghern51-art/calaf-mcp\n  status: 200\n- url: https://calaf.ai/.well-known/oauth-protected-resource/api/mcp-account\n  status: 200\n- url: https://calaf.ai/.well-known/oauth-authorization-server\n  status: 200\n"
source_yaml_url: https://artifacts.apis.io/calaf-ai/authentication/calaf-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MBA Recruiting
- Career Management
- Recruiting
- Education
- Artificial Intelligence
- MCP
- Networking
---
