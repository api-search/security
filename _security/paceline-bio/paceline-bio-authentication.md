---
anonymous_access: false
api_key_in: []
api_specs:
- filename: paceline-bio-openapi-generated.yml
  format: yaml
  label: Paceline API
  slug: paceline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paceline-bio/openapi/_ae-authored/paceline-bio-openapi-generated.yml
auth_types: []
description: The Paceline REST API uses user-created API keys sent in the Authorization header as a Bearer token; the remote MCP server at https://api.paceline.bio/mcp uses OAuth 2.1 (authorization code + PKCE S256, dynamic client registration) against a WorkOS AuthKit authorization server. Both act as the signed-in user within their organization. Accounts are by invitation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Paceline Bio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Paceline Bio declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Paceline Bio
provider_slug: paceline-bio
scheme_count: 2
schemes:
- applies_to: Paceline API (https://api.paceline.bio)
  evidence: 'Send the key in the Authorization header of every request:'
  format: Bearer
  header: Authorization
  how_to_obtain: Create an API key in the Paceline app under User settings → API keys, then copy the generated key.
  location: header
  name: API key
  note: The full key is shown only at creation; revoke under User settings → API keys. Keys stop working if the user leaves the organization. The docs reference page placeholder shows keys prefixed "sk_".
  type: apiKey
- applies_to: Paceline MCP Server (https://api.paceline.bio/mcp)
  authorization_endpoint: https://navigable-gate-29.authkit.app/oauth2/authorize
  authorization_server: https://navigable-gate-29.authkit.app
  challenge: 'WWW-Authenticate: Bearer resource_metadata="https://api.paceline.bio/.well-known/oauth-protected-resource/mcp" (HTTP 401 on anonymous POST, probed 2026-12-23)'
  device_authorization_endpoint: https://navigable-gate-29.authkit.app/oauth2/device_authorization
  evidence: You’ll sign in with your Paceline account the first time you connect.
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: MCP OAuth (WorkOS AuthKit)
  pkce:
  - S256
  protected_resource_metadata: https://api.paceline.bio/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://navigable-gate-29.authkit.app/oauth2/register
  scopes:
  - email
  - offline_access
  - openid
  - profile
  token_endpoint: https://navigable-gate-29.authkit.app/oauth2/token
  type: oauth2
slug: paceline-bio-authentication
source_filename: paceline-bio-authentication.yml
source_heading: Authentication Profile
source_url: https://help.paceline.bio/guide/api-keys/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local) + enrichment pass\nsource: https://help.paceline.bio/guide/api-keys/\nsources:\n- https://help.paceline.bio/guide/api-keys/\n- https://help.paceline.bio/guide/ai-assistants/\n- https://api.paceline.bio/.well-known/oauth-protected-resource/mcp\n- https://api.paceline.bio/.well-known/oauth-authorization-server\ndescription: The Paceline REST API uses user-created API keys sent in the Authorization header as a Bearer token; the remote MCP server at https://api.paceline.bio/mcp uses OAuth 2.1 (authorization code + PKCE S256, dynamic client registration) against a WorkOS AuthKit authorization server. Both act as the signed-in user within their organization. Accounts are by invitation.\nschemes:\n- type: apiKey\n  name: API key\n  applies_to: Paceline API (https://api.paceline.bio)\n  evidence: 'Send the key in the Authorization header of every request:'\n  location: header\n  header: Authorization\n\
  \  format: Bearer\n  how_to_obtain: Create an API key in the Paceline app under User settings → API keys, then copy the generated key.\n  note: The full key is shown only at creation; revoke under User settings → API keys. Keys stop working if the user leaves the organization. The docs reference page placeholder shows keys prefixed \"sk_\".\n- type: oauth2\n  name: MCP OAuth (WorkOS AuthKit)\n  applies_to: Paceline MCP Server (https://api.paceline.bio/mcp)\n  evidence: \"You’ll sign in with your Paceline account the first time you connect.\"\n  protected_resource_metadata: https://api.paceline.bio/.well-known/oauth-protected-resource/mcp\n  authorization_server: https://navigable-gate-29.authkit.app\n  authorization_endpoint: https://navigable-gate-29.authkit.app/oauth2/authorize\n  token_endpoint: https://navigable-gate-29.authkit.app/oauth2/token\n  registration_endpoint: https://navigable-gate-29.authkit.app/oauth2/register\n  device_authorization_endpoint: https://navigable-gate-29.authkit.app/oauth2/device_authorization\n\
  \  grant_types: [authorization_code, refresh_token, urn:ietf:params:oauth:grant-type:device_code, urn:ietf:params:oauth:grant-type:token-exchange]\n  pkce: [S256]\n  scopes: [email, offline_access, openid, profile]\n  challenge: 'WWW-Authenticate: Bearer resource_metadata=\"https://api.paceline.bio/.well-known/oauth-protected-resource/mcp\" (HTTP 401 on anonymous POST, probed 2026-12-23)'\ndocs: https://help.paceline.bio/guide/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/paceline-bio/authentication/paceline-bio-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Biotechnology
- Biospecimens
- Life Sciences
- Laboratory Logistics
- Sample Management
- MCP
- Healthcare
---
