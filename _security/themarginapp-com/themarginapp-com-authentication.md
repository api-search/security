---
anonymous_access: false
api_key_in: []
api_specs:
- filename: themarginapp-com-openapi-generated.yml
  format: yaml
  label: The Margin API
  slug: themarginapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themarginapp-com/openapi/_ae-authored/themarginapp-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Margin Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Margin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Margin
provider_slug: themarginapp-com
scheme_count: 2
schemes:
- authorize_url: https://themarginapp.com/api/oauth/authorize
  evidence: The Margin is an OAuth 2.1 authorization server with PKCE (S256) and RFC 7591 dynamic client registration.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Register dynamically via POST https://themarginapp.com/api/oauth/register, then have the user authorize via the authorization endpoint with PKCE to obtain an access token.
  name: OAuth 2.1
  scopes:
  - read
  - write
  - mcp
  type: oauth2
- evidence: 'A user can mint a personal access token in-app (Settings → Integrations, where the UI calls it an MCP access token) and hand it to a trusted agent as `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: User creates a personal access token in the app UI under Settings → Integrations.
  location: header
  name: personal_access_token
  type: http-bearer
slug: themarginapp-com-authentication
source_filename: themarginapp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://themarginapp.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://themarginapp.com/.well-known/oauth-authorization-server\nsources:\n- https://themarginapp.com/.well-known/oauth-authorization-server\n- https://themarginapp.com/auth.md\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: The Margin is an OAuth 2.1 authorization server with PKCE (S256) and RFC 7591 dynamic client registration.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://themarginapp.com/api/oauth/authorize\n  scopes:\n  - read\n  - write\n  - mcp\n  how_to_obtain: Register dynamically via POST https://themarginapp.com/api/oauth/register, then have the user authorize via the authorization\n    endpoint with PKCE to obtain an access token.\n- type: http-bearer\n  name: personal_access_token\n  evidence: 'A user can mint a personal access token in-app (Settings → Integrations, where the UI calls it an MCP access token) and hand it to\n\
  \    a trusted agent as `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: User creates a personal access token in the app UI under Settings → Integrations.\ndocs: https://themarginapp.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/themarginapp-com/authentication/themarginapp-com-authentication.yml
summary_line: 2 schemes
tags:
- Family Organizer
- Planner
- AI Assistant
- Chores
- Family Chat
---
