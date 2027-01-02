---
anonymous_access: true
api_key_in: []
api_specs:
- filename: kendor-io-openapi-generated.yml
  format: yaml
  label: Kendor API
  slug: kendor-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kendor-io/openapi/_ae-authored/kendor-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Kendor Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kendor declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Kendor
provider_slug: kendor-io
scheme_count: 2
schemes:
- applies_to: https://mcp.kendor.io/mcp
  authorization_endpoint: https://mcp.kendor.io/authorize
  authorization_server: https://mcp.kendor.io
  bearer_methods_supported:
  - header
  dynamic_client_registration: true
  evidence: Docs say "Click Add, then Connect. Kendor opens and asks you to sign in." and "Pick the organization, check what Claude will be able to do, and click Allow." Unauthenticated requests to the endpoint return 401 (pre-flight).
  flows:
  - authorizationCode
  grant_types_supported:
  - authorization_code
  - refresh_token
  name: kendor-mcp-oauth
  notes:
  - Each connection works in the one organization picked at sign-in; the assistant sees only what the user's role allows.
  - Write tools need the user to allow changes when connecting and to be an Owner or Editor; Interviewers get read-only tools.
  - Disconnect under Account settings > Connected AI apps; changing the password disconnects every assistant; an owner can turn AI assistants off for the whole organization under Settings > Security.
  pkce: S256
  registration_endpoint: https://mcp.kendor.io/register
  revocation_endpoint: https://mcp.kendor.io/revoke
  scopes:
  - kendor.read
  - kendor.write
  token_endpoint: https://mcp.kendor.io/token
  token_endpoint_auth_methods_supported:
  - client_secret_post
  - none
  type: oauth2
- applies_to: https://mcp.kendor.io/docs
  evidence: To let an assistant read these docs without connecting your account, use `https://mcp.kendor.io/docs` instead. It has only `search_docs` and `read_doc`.
  name: kendor-docs-mcp-public
  type: none
slug: kendor-io-authentication
source_filename: kendor-io-authentication.yml
source_heading: Authentication Profile
source_url: https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt\nsources:\n- https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt\n- https://mcp.kendor.io/.well-known/oauth-protected-resource\n- https://mcp.kendor.io/.well-known/oauth-authorization-server\ndocs: https://kendor.io/docs/getting-started/use-kendor-from-claude-or-chatgpt\nnote: Kendor publishes no REST API or OpenAPI contract. Its programmatic surface is a remote MCP server. Discovery documents\n  were read with GET only (2026-12-24, both HTTP 200); no authorization, token or registration endpoint was called.\nschemes:\n- name: kendor-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.kendor.io/mcp\n  flows:\n  - authorizationCode\n  grant_types_supported: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods_supported: [client_secret_post, none]\n  dynamic_client_registration: true\n  bearer_methods_supported:\
  \ [header]\n  authorization_server: https://mcp.kendor.io\n  authorization_endpoint: https://mcp.kendor.io/authorize\n  token_endpoint: https://mcp.kendor.io/token\n  revocation_endpoint: https://mcp.kendor.io/revoke\n  registration_endpoint: https://mcp.kendor.io/register\n  scopes: [kendor.read, kendor.write]\n  evidence: Docs say \"Click Add, then Connect. Kendor opens and asks you to sign in.\" and \"Pick the organization, check\n    what Claude will be able to do, and click Allow.\" Unauthenticated requests to the endpoint return 401 (pre-flight).\n  notes:\n  - Each connection works in the one organization picked at sign-in; the assistant sees only what the user's role allows.\n  - Write tools need the user to allow changes when connecting and to be an Owner or Editor; Interviewers get read-only tools.\n  - Disconnect under Account settings > Connected AI apps; changing the password disconnects every assistant; an owner can\n    turn AI assistants off for the whole organization under\
  \ Settings > Security.\n- name: kendor-docs-mcp-public\n  type: none\n  applies_to: https://mcp.kendor.io/docs\n  evidence: \"To let an assistant read these docs without connecting your account, use `https://mcp.kendor.io/docs` instead.\n    It has only `search_docs` and `read_doc`.\"\nrelated:\n  sso: https://kendor.io/docs/sign-in/set-up-single-sign-on\n  sso_note: Product sign-in supports SAML and OIDC single sign-on (Okta, Microsoft Entra ID, Google Workspace, any SAML or\n    OIDC IdP) on the Enterprise plan; this is user sign-in, not API authentication.\n"
source_yaml_url: https://artifacts.apis.io/kendor-io/authentication/kendor-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Technical Hiring
- Coding Interviews
- Developer Assessment
- AI Agents
- Recruiting
- MCP
- Developer Environments
---
