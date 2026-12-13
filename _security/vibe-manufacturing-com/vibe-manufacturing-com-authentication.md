---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vibe-manufacturing-com-openapi-generated.yml
  format: yaml
  label: Vibe Manufacturing API
  slug: vibe-manufacturing-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibe-manufacturing-com/openapi/_ae-authored/vibe-manufacturing-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Vibe Manufacturing API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Vibe Manufacturing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vibe Manufacturing declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Vibe Manufacturing
provider_slug: vibe-manufacturing-com
scheme_count: 4
schemes:
- evidence: 'How to send it: REST: `Authorization: Bearer rt_…` (never in the URL).'
  header: Authorization
  how_to_obtain: Create a request with the MCP tool `create_rfq` or `POST /api/v1/rfq`; the response contains a token prefixed with `rt_`.
  location: header
  name: Quote-request token
  type: http-bearer
- evidence: 'How to send it: REST and MCP: `Authorization: Bearer st_…` header (preferred; for MCP set it once in the client config).'
  header: Authorization
  how_to_obtain: Claim the listing at /suppliers/manage or register at /suppliers/register; a signed management link is emailed and a token can be created on the management page.
  location: header
  name: Supplier token
  type: http-bearer
- authorize_url: https://vibe-manufacturing.com/oauth/authorize
  evidence: 'Authorization: authorization code with PKCE (`S256` only) at `https://vibe-manufacturing.com/oauth/authorize`.'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register a public client via `POST /api/oauth/register` with redirect URIs, then perform the authorization code flow with PKCE using the supplier token on the authorization page.
  location: header
  name: OAuth 2.1 for manufacturer connectors
  type: oauth2
- evidence: 'How to send it: `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Request a token through the contact page; each token has a daily limit.
  location: header
  name: Ingest partner token
  type: http-bearer
slug: vibe-manufacturing-com-authentication
source_filename: vibe-manufacturing-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vibe-manufacturing.com/auth.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vibe-manufacturing.com/auth.md\nsources:\n- https://vibe-manufacturing.com/auth.md\ndescription: Authentication schemes for Vibe Manufacturing API\nschemes:\n- type: http-bearer\n  name: Quote-request token\n  evidence: 'How to send it: REST: `Authorization: Bearer rt_…` (never in the URL).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a request with the MCP tool `create_rfq` or `POST /api/v1/rfq`; the response contains a token prefixed with `rt_`.\n- type: http-bearer\n  name: Supplier token\n  evidence: 'How to send it: REST and MCP: `Authorization: Bearer st_…` header (preferred; for MCP set it once in the client config).'\n  location: header\n  header: Authorization\n  how_to_obtain: Claim the listing at /suppliers/manage or register at /suppliers/register; a signed management link is emailed and a token can\n    be created on the management\
  \ page.\n- type: oauth2\n  name: OAuth 2.1 for manufacturer connectors\n  evidence: 'Authorization: authorization code with PKCE (`S256` only) at `https://vibe-manufacturing.com/oauth/authorize`.'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://vibe-manufacturing.com/oauth/authorize\n  how_to_obtain: Register a public client via `POST /api/oauth/register` with redirect URIs, then perform the authorization code flow with PKCE\n    using the supplier token on the authorization page.\n- type: http-bearer\n  name: Ingest partner token\n  evidence: 'How to send it: `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Request a token through the contact page; each token has a daily limit.\ndocs: https://vibe-manufacturing.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/vibe-manufacturing-com/authentication/vibe-manufacturing-com-authentication.yml
summary_line: 4 schemes
tags:
- Prototype Sourcing
- Contract Manufacturers
- Hardware Manufacturing
- Factory Directory
---
