---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Sero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sero declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sero
provider_slug: sero
scheme_count: 1
schemes:
- applies_to: https://app.sero.so/api/mcp
  bearer_methods:
  - header
  dynamic_client_registration: https://philanthropic-frost-89.authkit.app/oauth2/register
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  issuer: https://philanthropic-frost-89.authkit.app
  name: oauth2
  pkce: S256
  provider: WorkOS AuthKit (philanthropic-frost-89.authkit.app, named in authorization_servers)
  type: oauth2
slug: sero-authentication
source_filename: sero-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://app.sero.so/.well-known/oauth-protected-resource\n- https://philanthropic-frost-89.authkit.app/.well-known/oauth-authorization-server\nschemes:\n- name: oauth2\n  type: oauth2\n  applies_to: https://app.sero.so/api/mcp\n  provider: WorkOS AuthKit (philanthropic-frost-89.authkit.app, named in authorization_servers)\n  issuer: https://philanthropic-frost-89.authkit.app\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  pkce: S256\n  dynamic_client_registration: https://philanthropic-frost-89.authkit.app/oauth2/register\n  bearer_methods:\n  - header\nsummary: The only machine surface Sero advertises, its MCP server, accepts OAuth 2.0 bearer tokens issued by a WorkOS AuthKit authorization server that supports dynamic client registration and PKCE (S256). No API key scheme or public REST API is documented.\n"
source_yaml_url: https://artifacts.apis.io/sero/authentication/sero-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Customer Onboarding
- Implementation
- Professional Services
- Project Management
- Artificial Intelligence
- Customer Success
---
