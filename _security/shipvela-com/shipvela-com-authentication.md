---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shipvela-com-openapi-generated.yml
  format: yaml
  label: Shipvela API
  slug: shipvela-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipvela-com/openapi/_ae-authored/shipvela-com-openapi-generated.yml
auth_types: []
description: Shipvela MCP uses OAuth2 authorization code flow with PKCE and bearer tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Shipvela Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shipvela declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Shipvela
provider_slug: shipvela-com
scheme_count: 2
schemes:
- authorize_url: https://shipvela.com/oauth/authorize
  evidence: Shipvela supports dynamic client registration and the authorization-code flow with S256 PKCE.
  flows:
  - authorization_code
  how_to_obtain: Register a client at POST https://shipvela.com/oauth/register, then use the authorization endpoint to obtain an authorization code and exchange it at the token endpoint.
  name: Shipvela OAuth
  scopes:
  - projects:read
  - projects:write
  - deployments:write
  - logs:read
  - usage:read
  type: oauth2
- evidence: 'Send the returned access token in the HTTP `Authorization: Bearer <access_token>` header when calling the MCP endpoint.'
  header: Authorization
  how_to_obtain: Obtain the token via the OAuth authorization code flow described above.
  location: header
  name: Bearer token
  token_url: https://shipvela.com/oauth/token
  type: http-bearer
slug: shipvela-com-authentication
source_filename: shipvela-com-authentication.yml
source_heading: Authentication Profile
source_url: https://shipvela.com/AUTH.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shipvela.com/AUTH.md\nsources:\n- https://shipvela.com/AUTH.md\n- https://shipvela.com/integrations/copilot\n- https://shipvela.com/integrations/gemini\n- https://shipvela.com/integrations/cline\ndescription: Shipvela MCP uses OAuth2 authorization code flow with PKCE and bearer tokens.\nschemes:\n- type: oauth2\n  name: Shipvela OAuth\n  evidence: Shipvela supports dynamic client registration and the authorization-code flow with S256 PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://shipvela.com/oauth/authorize\n  scopes:\n  - projects:read\n  - projects:write\n  - deployments:write\n  - logs:read\n  - usage:read\n  how_to_obtain: Register a client at POST https://shipvela.com/oauth/register, then use the authorization endpoint to obtain an authorization\n    code and exchange it at the token endpoint.\n- type: http-bearer\n  name: Bearer token\n  evidence:\
  \ 'Send the returned access token in the HTTP `Authorization: Bearer <access_token>` header when calling the MCP endpoint.'\n  location: header\n  header: Authorization\n  token_url: https://shipvela.com/oauth/token\n  how_to_obtain: Obtain the token via the OAuth authorization code flow described above.\ndocs: https://shipvela.com/AUTH.md\n"
source_yaml_url: https://artifacts.apis.io/shipvela-com/authentication/shipvela-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Website Builder
- Static Hosting
- Developer Tools
- Cloud Services
---
