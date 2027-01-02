---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schemastack-io-openapi-generated.yml
  format: yaml
  label: SchemaStack API
  slug: schemastack-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemastack-io/openapi/_ae-authored/schemastack-io-openapi-generated.yml
auth_types: []
description: Authentication methods for SchemaStack
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SchemaStack Authentication
name_suffix: Authentication
oauth_flows: []
overview: SchemaStack declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SchemaStack
provider_slug: schemastack-io
scheme_count: 2
schemes:
- evidence: 'Include the key in the `Authorization` header as a Bearer token:'
  header: Authorization
  how_to_obtain: Create a new API key in the workspace Admin app under workspace settings.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://schemastack.io/admin/oauth2/consent
  evidence: 'Authorization Code with PKCE (`S256` only):'
  flows:
  - authorization_code
  how_to_obtain: Register an application in the admin app under Workspace → OAuth2 (or self‑register via POST https://schemastack.io/api/oauth2/register) to receive a client_id, then perform the Authorization Code with PKCE flow to obtain an access token.
  name: OAuth 2.0
  scopes:
  - workspace:read
  - workspace:write
  type: oauth2
slug: schemastack-io-authentication
source_filename: schemastack-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.schemastack.io/api/authentication.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.schemastack.io/api/authentication.md\nsources:\n- https://docs.schemastack.io/api/authentication.md\n- https://docs.schemastack.io/api/authentication\n- https://schemastack.io/.well-known/auth.md\n- https://docs.schemastack.io/guide/getting-started.md\ndescription: Authentication methods for SchemaStack\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Include the key in the `Authorization` header as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a new API key in the workspace Admin app under workspace settings.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'Authorization Code with PKCE (`S256` only):'\n  flows:\n  - authorization_code\n  authorize_url: https://schemastack.io/admin/oauth2/consent\n  scopes:\n  - workspace:read\n  - workspace:write\n  how_to_obtain: Register an application in the admin app under Workspace\
  \ → OAuth2 (or self‑register via POST https://schemastack.io/api/oauth2/register)\n    to receive a client_id, then perform the Authorization Code with PKCE flow to obtain an access token.\ndocs: https://docs.schemastack.io/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/schemastack-io/authentication/schemastack-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Database
- Schema
- No‑code
- API
---
