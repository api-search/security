---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Nova Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nova declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Nova
provider_slug: novadata-io
scheme_count: 3
schemes:
- authorization_url: https://auth.novadata.io/oauth2/authorize
  discovery:
  - https://mcp.novadata.io/.well-known/oauth-protected-resource
  - https://auth.novadata.io/.well-known/oauth-authorization-server
  - https://auth.novadata.io/.well-known/openid-configuration
  flows:
  - authorization_code
  - refresh_token
  - device_code
  - token-exchange
  name: oauth2
  note: Grants, PKCE method and endpoints read from the authorization server metadata (probed 2026-12-25, HTTP 200). Writes require OAuth.
  pkce:
  - S256
  registration_endpoint: https://auth.novadata.io/oauth2/register
  surface: Nova MCP
  token_url: https://auth.novadata.io/oauth2/token
  type: oauth2
- header: 'Authorization: Bearer nova_mcp_...'
  key_prefix: nova_mcp_
  name: workspaceToken
  note: Created on the Nova MCP page with "Generate a token instead"; shown once, Nova keeps only a hash; scoped to the workspace it was created in; cannot write; revocable from the Nova MCP page.
  scheme: bearer
  surface: Nova MCP
  type: http
- name: dataShareLogin
  note: Username and password sent by Nova through an expiring share link; used on MySQL (3306), native ClickHouse (9440) and HTTPS (8443) at share.novadata.io, TLS required; revoked by asking Nova.
  source: https://novadata.io/docs/data-share/connect
  surface: Nova Data Share
  type: basic
slug: novadata-io-authentication
source_filename: novadata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://novadata.io/docs/mcp/overview-and-security\ndocs: https://novadata.io/docs/mcp/overview-and-security\nsummary: The Nova MCP server accepts OAuth sign-in (the assistant opens the Nova sign-in and the user approves),\n  discovered via RFC 9728 protected-resource metadata, or a read-only workspace token sent as a bearer token. Nova\n  Data Share uses a per-customer database username and password over TLS.\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: Nova MCP\n  flows:\n  - authorization_code\n  - refresh_token\n  - device_code\n  - token-exchange\n  authorization_url: https://auth.novadata.io/oauth2/authorize\n  token_url: https://auth.novadata.io/oauth2/token\n  registration_endpoint: https://auth.novadata.io/oauth2/register\n  pkce:\n  - S256\n  discovery:\n  - https://mcp.novadata.io/.well-known/oauth-protected-resource\n  - https://auth.novadata.io/.well-known/oauth-authorization-server\n  - https://auth.novadata.io/.well-known/openid-configuration\n\
  \  note: Grants, PKCE method and endpoints read from the authorization server metadata (probed 2026-12-25, HTTP 200).\n    Writes require OAuth.\n- name: workspaceToken\n  type: http\n  scheme: bearer\n  surface: Nova MCP\n  key_prefix: nova_mcp_\n  header: 'Authorization: Bearer nova_mcp_...'\n  note: Created on the Nova MCP page with \"Generate a token instead\"; shown once, Nova keeps only a hash; scoped\n    to the workspace it was created in; cannot write; revocable from the Nova MCP page.\n- name: dataShareLogin\n  type: basic\n  surface: Nova Data Share\n  source: https://novadata.io/docs/data-share/connect\n  note: Username and password sent by Nova through an expiring share link; used on MySQL (3306), native ClickHouse\n    (9440) and HTTPS (8443) at share.novadata.io, TLS required; revoked by asking Nova.\n"
source_yaml_url: https://artifacts.apis.io/novadata-io/authentication/novadata-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Amazon
- E-Commerce
- Analytics
- MCP
- AI Agents
- Advertising
- Inventory
---
