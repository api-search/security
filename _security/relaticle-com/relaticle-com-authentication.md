---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Relaticle, Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Relaticle, Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Relaticle, Inc.
provider_slug: relaticle-com
scheme_count: 2
schemes:
- evidence: 'Relaticle''s MCP server supports two authentication methods: OAuth 2.1 (recommended for end users)'
  header: Authorization
  how_to_obtain: Clients with OAuth support need only the MCP endpoint. Dynamic Client Registration is used and a consent screen is presented to pick a workspace.
  location: header
  name: OAuth 2.1
  type: http-bearer
- evidence: 'For Cursor, VS Code, MCP Inspector, or any client without OAuth support, create a personal access token from your account settings and pass it as Authorization: Bearer YOUR_TOKEN .'
  header: Authorization
  how_to_obtain: Log in to Relaticle, click your avatar, select Access Tokens, click Create, give the token a name, and copy the token.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: relaticle-com-authentication
source_filename: relaticle-com-authentication.yml
source_heading: Authentication Profile
source_url: https://relaticle.com/developers/mcp
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://relaticle.com/developers/mcp\nsources:\n- https://relaticle.com/developers/mcp\n- https://relaticle.com/de/developers/mcp\n- https://relaticle.com/es/developers/mcp\n- https://relaticle.com/fr/developers/mcp\nschemes:\n- type: http-bearer\n  name: OAuth 2.1\n  evidence: 'Relaticle''s MCP server supports two authentication methods: OAuth 2.1 (recommended for end users)'\n  location: header\n  header: Authorization\n  how_to_obtain: Clients with OAuth support need only the MCP endpoint. Dynamic Client Registration is used and a consent screen is presented\n    to pick a workspace.\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'For Cursor, VS Code, MCP Inspector, or any client without OAuth support, create a personal access token from your account settings\n    and pass it as Authorization: Bearer YOUR_TOKEN .'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Log in to Relaticle, click your avatar, select Access Tokens, click Create, give the token a name, and copy the token.\nnote: OAuth metadata is advertised at https://mcp.relaticle.com/.well-known/oauth-authorization-server and https://mcp.relaticle.com/.well-known/oauth-protected-resource,\n  but specific token or authorize URLs are not listed on the pages.\ndocs: https://relaticle.com/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/relaticle-com/authentication/relaticle-com-authentication.yml
summary_line: 2 schemes
tags:
- CRM
- AI CRM
- Open Source
- Sales
- Self-Hosted
- Pricing
- Integration
---
