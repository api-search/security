---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Datadrew Authentication
name_suffix: Authentication
oauth_flows: []
overview: Datadrew declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Datadrew
provider_slug: datadrew-io
scheme_count: 1
schemes:
- applies_to: https://mcp.datadrew.io/mcp
  authorization_endpoint: https://mcp.datadrew.io/oauth/authorize
  bearer_methods:
  - header
  flows:
  - authorization_code
  - refresh_token
  issuer: https://mcp.datadrew.io
  name: mcp-oauth2
  note: 'Read from the authorization-server metadata (endpoints not called). Docs: users sign in on Datadrew''s own page and choose Authorize; ''After 30 days without use, you need to sign in again.'' The AI app never sees the Datadrew password or keys of other connected tools.'
  pkce:
  - S256
  registration_endpoint: https://mcp.datadrew.io/oauth/register
  revocation_endpoint: https://mcp.datadrew.io/oauth/revoke
  scopes:
  - mcp:tools
  token_endpoint: https://mcp.datadrew.io/oauth/token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  type: oauth2
slug: datadrew-io-authentication
source_filename: datadrew-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.datadrew.io/.well-known/oauth-authorization-server\n- https://mcp.datadrew.io/.well-known/oauth-protected-resource/mcp\n- https://help.datadrew.io/en/articles/14701083-about-the-datadrew-mcp-connection-security-data-access-and-revocation\nname: Datadrew authentication\ndocs: https://help.datadrew.io/en/articles/14701083-about-the-datadrew-mcp-connection-security-data-access-and-revocation\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://mcp.datadrew.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  issuer: https://mcp.datadrew.io\n  authorization_endpoint: https://mcp.datadrew.io/oauth/authorize\n  token_endpoint: https://mcp.datadrew.io/oauth/token\n  registration_endpoint: https://mcp.datadrew.io/oauth/register\n  revocation_endpoint: https://mcp.datadrew.io/oauth/revoke\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n\
  \  - header\n  scopes:\n  - mcp:tools\n  note: 'Read from the authorization-server metadata (endpoints not called). Docs: users sign in on Datadrew''s own page and choose Authorize;\n    ''After 30 days without use, you need to sign in again.'' The AI app never sees the Datadrew password or keys of other connected tools.'\nnon_interactive: false\n"
source_yaml_url: https://artifacts.apis.io/datadrew-io/authentication/datadrew-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Commerce
- Shopify
- Advertising
- Analytics
- Marketing
- MCP
- Artificial Intelligence
- AI Agents
---
