---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deskbird-openapi-generated.yml
  format: yaml
  label: Deskbird API
  slug: deskbird-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deskbird/openapi/_ae-authored/deskbird-openapi-generated.yml
auth_types: []
description: Deskbird MCP uses OAuth 2.1 with the authorization code flow and PKCE. Tokens are sent as a Bearer header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Deskbird Authentication
name_suffix: Authentication
oauth_flows: []
overview: Deskbird declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Deskbird
provider_slug: deskbird
scheme_count: 1
schemes:
- evidence: The deskbird MCP server uses OAuth 2.1 with the authorization code flow and PKCE.
  flows:
  - authorization_code
  how_to_obtain: Clients must register a Client ID Metadata Document (CIMD) containing a client_id URL that points to a JSON document describing the client. The client then performs the standard OAuth 2.1 authorization code flow with PKCE to obtain an access token.
  name: OAuth 2.1 Authorization Code with PKCE
  scopes:
  - mcp
  type: oauth2
slug: deskbird-authentication
source_filename: deskbird-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.deskbird.com/mcp/authentication.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.deskbird.com/mcp/authentication.md\nsources:\n- https://developer.deskbird.com/mcp/authentication.md\ndescription: Deskbird MCP uses OAuth 2.1 with the authorization code flow and PKCE. Tokens are sent as a Bearer header.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 Authorization Code with PKCE\n  evidence: The deskbird MCP server uses OAuth 2.1 with the authorization code flow and PKCE.\n  flows:\n  - authorization_code\n  scopes:\n  - mcp\n  how_to_obtain: Clients must register a Client ID Metadata Document (CIMD) containing a client_id URL that points to a JSON document describing\n    the client. The client then performs the standard OAuth 2.1 authorization code flow with PKCE to obtain an access token.\nnote: The access token is sent in the HTTP Authorization header as a Bearer token.\ndocs: https://developer.deskbird.com/mcp/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/deskbird/authentication/deskbird-authentication.yml
summary_line: 1 scheme
tags:
- Workplace
- Booking
- Space Planning
- Hybrid Work
- Automation
---
