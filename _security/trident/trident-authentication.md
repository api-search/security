---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trident-openapi-generated.yml
  format: yaml
  label: Trident Public API
  slug: trident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trident/openapi/_ae-authored/trident-openapi-generated.yml
auth_types: []
description: Trident's REST API uses HTTP Basic authentication with a Base64‑encoded combination of the project Public Key and Secret Key passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Trident Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trident Security declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Trident Security
provider_slug: trident
scheme_count: 2
schemes:
- evidence: Trident's REST API uses HTTP Basic authentication. Encode your keys as `publicKey:secretKey` in Base64 and pass the result in the `Authorization` header.
  header: Authorization
  how_to_obtain: 'Combine your project''s Public Key and Secret Key with a colon, Base64‑encode the string, and set the result as the value of the `Authorization: Basic <encoded>` header.'
  location: header
  name: Basic
  type: http-basic
- applies_to: Trident MCP server (https://mcp.trident.security/mcp/o/{organization-id})
  authorization_endpoint: https://app.tridentsecurity.io/api/oauth/authorize
  authorization_server: https://app.tridentsecurity.io
  docs: https://app.tridentsecurity.io/docs/mcp
  evidence: Authentication is OAuth 2.1 against Trident's own authorization server, discovered from a 401 challenge. There is no key to paste.
  name: Trident MCP OAuth 2.1
  registration_endpoint: https://app.tridentsecurity.io/api/oauth/register
  scopes_ref: scopes/trident-scopes.yml
  token_endpoint: https://app.tridentsecurity.io/api/oauth/token
  type: oauth2
slug: trident-authentication
source_filename: trident-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.usetrident.dev/configuration/projects.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.usetrident.dev/configuration/projects.md\nsources:\n- https://docs.usetrident.dev/configuration/projects.md\n- https://docs.usetrident.dev/api/authentication.md\n- https://docs.usetrident.dev/quickstart.md\n- https://app.tridentsecurity.io/docs/mcp\n- https://app.tridentsecurity.io/.well-known/oauth-authorization-server\ndescription: Trident's REST API uses HTTP Basic authentication with a Base64‑encoded combination of the project Public Key and Secret Key passed in the Authorization header.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: Trident's REST API uses HTTP Basic authentication. Encode your keys as `publicKey:secretKey` in Base64 and pass the result in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: 'Combine your project''s Public Key and Secret Key with a colon, Base64‑encode the string, and set the result\
  \ as the value of the `Authorization: Basic <encoded>` header.'\n- type: oauth2\n  name: Trident MCP OAuth 2.1\n  applies_to: Trident MCP server (https://mcp.trident.security/mcp/o/{organization-id})\n  evidence: Authentication is OAuth 2.1 against Trident's own authorization server, discovered from a 401 challenge. There is no key to paste.\n  authorization_server: https://app.tridentsecurity.io\n  authorization_endpoint: https://app.tridentsecurity.io/api/oauth/authorize\n  token_endpoint: https://app.tridentsecurity.io/api/oauth/token\n  registration_endpoint: https://app.tridentsecurity.io/api/oauth/register\n  scopes_ref: scopes/trident-scopes.yml\n  docs: https://app.tridentsecurity.io/docs/mcp\nnote: HTTP Basic project keys (pk_live_/sk_live_) for the REST API; OAuth 2.1 (dynamic client registration, discovered from a 401) for the MCP server.\ndocs: https://docs.usetrident.dev/configuration/projects.md\n"
source_yaml_url: https://artifacts.apis.io/trident/authentication/trident-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Penetration Testing
- Cloud Security
- AI Security
- Application Security
- MCP
---
