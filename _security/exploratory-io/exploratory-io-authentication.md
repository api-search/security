---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Exploratory Authentication
name_suffix: Authentication
oauth_flows: []
overview: Exploratory declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Exploratory
provider_slug: exploratory-io
scheme_count: 2
schemes:
- authorization_server_metadata: https://exploratory.io/.well-known/oauth-authorization-server
  flow: authorization_code with PKCE (OAuth 2.1)
  name: oauth2
  note: A call without a valid token returns HTTP 401 with a WWW-Authenticate header pointing at the protected-resource metadata. Consent can be revoked in Account Settings > Connected AI Apps.
  protected_resource_metadata: https://exploratory.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - content:read
  - page:write
  type: oauth2
- env_vars:
  - EXPLORATORY_API_KEY
  - EXPL_SERVER_TOKEN
  header: 'Authorization: Bearer exp_pat_...'
  key_prefix: exp_pat_
  name: apiKey
  note: Created in Account Settings > API Keys; only Authors can create a key. Read-only (cannot create, update or delete Pages). Administrators on on-premises or Hosted servers can disable keys or restrict them by IP address.
  scheme: bearer
  scopes:
  - content:read
  type: http
slug: exploratory-io-authentication
source_filename: exploratory-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.exploratory.io/en/mcp/server/auth.md\n- https://docs.exploratory.io/en/mcp/server/data.md\n- https://docs.exploratory.io/en/cli/server/token.md\ndocs: https://docs.exploratory.io/en/mcp/server/auth.md\nsummary: Exploratory Server MCP (https://exploratory.io/mcp) and the expl server CLI accept an OAuth 2.1 browser sign-in with PKCE, or a personal API key (exp_pat_ prefix) sent as Authorization Bearer. A browser session cookie does not authenticate MCP calls.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code with PKCE (OAuth 2.1)\n  scopes:\n  - content:read\n  - page:write\n  protected_resource_metadata: https://exploratory.io/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://exploratory.io/.well-known/oauth-authorization-server\n  note: A call without a valid token returns HTTP 401 with a WWW-Authenticate header pointing at the protected-resource metadata.\
  \ Consent can be revoked in Account Settings > Connected AI Apps.\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer exp_pat_...'\n  key_prefix: exp_pat_\n  scopes:\n  - content:read\n  env_vars:\n  - EXPLORATORY_API_KEY\n  - EXPL_SERVER_TOKEN\n  note: Created in Account Settings > API Keys; only Authors can create a key. Read-only (cannot create, update or delete Pages). Administrators on on-premises or Hosted servers can disable keys or restrict them by IP address.\n"
source_yaml_url: https://artifacts.apis.io/exploratory-io/authentication/exploratory-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Analytics
- Data Visualization
- Business Intelligence
- R
- MCP
- CLI
- AI Agents
---
