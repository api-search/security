---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skala Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skala declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skala
provider_slug: skala-io
scheme_count: 2
schemes:
- applies_to: https://ai.skala.io/mcp (private tools)
  authorization_url: https://ai.skala.io/oauth/authorize
  bearer_methods:
  - header
  code_challenge_methods:
  - S256
  description: OAuth 2.1 authorization code flow with PKCE for the Skala MCP server; a free Skala account is required for private tools.
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://ai.skala.io
  name: oauth2
  registration_url: https://ai.skala.io/oauth/register
  revocation_url: https://ai.skala.io/oauth/revoke
  scopes:
  - openid
  token_endpoint_auth_methods:
  - client_secret_post
  token_url: https://ai.skala.io/oauth/token
  type: oauth2
- applies_to: https://ai.skala.io/mcp (public tools)
  description: Public MCP tools (catalogs, resources, support requests) work without signing in.
  name: none
  type: none
slug: skala-io-authentication
source_filename: skala-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource:\n- https://www.skala.io/blog/skala-mcp\n- https://ai.skala.io/.well-known/oauth-protected-resource\n- https://ai.skala.io/.well-known/oauth-authorization-server\ndocs: https://www.skala.io/blog/skala-mcp\nname: Skala authentication\nnote: Skala publishes no REST/OpenAPI surface; the only programmatic interface is the remote MCP server at https://ai.skala.io/mcp. The docs say \"This connector uses OAuth 2.1 for access to your data on Skala (your companies, tasks, deadlines)\" and \"Public tools (catalogs, resources, support requests) work even without signing in.\" Metadata below was read from the two published well-known discovery documents (GET only); no OAuth endpoint was called.\nschemes:\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.1 authorization code flow with PKCE for the Skala MCP server; a free Skala account is required for private tools.\n  applies_to: https://ai.skala.io/mcp (private tools)\n  issuer:\
  \ https://ai.skala.io\n  authorization_url: https://ai.skala.io/oauth/authorize\n  token_url: https://ai.skala.io/oauth/token\n  registration_url: https://ai.skala.io/oauth/register\n  revocation_url: https://ai.skala.io/oauth/revoke\n  grant_types: [authorization_code, refresh_token]\n  code_challenge_methods: [S256]\n  token_endpoint_auth_methods: [client_secret_post]\n  bearer_methods: [header]\n  scopes: [openid]\n  dynamic_client_registration: true\n- name: none\n  type: none\n  description: Public MCP tools (catalogs, resources, support requests) work without signing in.\n  applies_to: https://ai.skala.io/mcp (public tools)\n"
source_yaml_url: https://artifacts.apis.io/skala-io/authentication/skala-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Legal
- Incorporation
- Startups
- Legal Documents
- Trademarks
- Fundraising
- MCP
- AI Agents
---
