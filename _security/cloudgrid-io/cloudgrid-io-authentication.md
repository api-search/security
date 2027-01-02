---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Cloudgrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cloudgrid declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Cloudgrid
provider_slug: cloudgrid-io
scheme_count: 2
schemes:
- applies_to: https://mcp.cloudgrid.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.cloudgrid.io/oauth/authorize
      pkce: S256
      registrationUrl: https://mcp.cloudgrid.io/oauth/register
      scopes:
      - cloudgrid
      tokenUrl: https://mcp.cloudgrid.io/oauth/token
  name: mcp-oauth2
  session_lifetime: up to 30 days
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: grid CLI
  description: Sign in via Google OAuth. Opens a browser-based device flow. The token is stored at ~/.cloudgrid/credentials.
  name: cli-google-oauth
  type: oauth2
slug: cloudgrid-io-authentication
source_filename: cloudgrid-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.cloudgrid.io/mcp/; https://mcp.cloudgrid.io/.well-known/oauth-authorization-server; https://docs.cloudgrid.io/cli/auth/\ndocs: https://docs.cloudgrid.io/cli/auth/\nsummary: The hosted MCP server uses OAuth 2.0 (authorization code with PKCE S256, dynamic client registration, public clients) advertised via RFC 9728 protected-resource and RFC 8414 authorization-server metadata. The CLI signs in through a Google OAuth browser device flow and stores a token at ~/.cloudgrid/credentials.\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: https://mcp.cloudgrid.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.cloudgrid.io/oauth/authorize\n      tokenUrl: https://mcp.cloudgrid.io/oauth/token\n      registrationUrl: https://mcp.cloudgrid.io/oauth/register\n      pkce: S256\n      scopes:\n      - cloudgrid\n  token_endpoint_auth_methods:\n  - none\n  session_lifetime: up to 30 days\n\
  - name: cli-google-oauth\n  type: oauth2\n  applies_to: grid CLI\n  description: Sign in via Google OAuth. Opens a browser-based device flow. The token is stored at ~/.cloudgrid/credentials.\n"
source_yaml_url: https://artifacts.apis.io/cloudgrid-io/authentication/cloudgrid-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hosting
- Deployment
- Runtime
- MCP
- AI Agents
- CLI
- Developer Tools
- Platform-as-a-Service
---
