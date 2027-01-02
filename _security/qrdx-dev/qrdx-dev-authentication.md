---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qrdx-dev-ai-art-api-openapi.yml
  format: yaml
  label: QRdx AI art API
  slug: qrdx-dev-ai-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-ai-art-api-openapi.yml
- filename: qrdx-dev-barcodes-api-openapi.yml
  format: yaml
  label: QRdx Barcodes API
  slug: qrdx-dev-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-barcodes-api-openapi.yml
- filename: qrdx-dev-codes-api-openapi.yml
  format: yaml
  label: QRdx Codes API
  slug: qrdx-dev-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-codes-api-openapi.yml
- filename: qrdx-dev-community-api-openapi.yml
  format: yaml
  label: QRdx Community API
  slug: qrdx-dev-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-community-api-openapi.yml
- filename: qrdx-dev-conversions-api-openapi.yml
  format: yaml
  label: QRdx Conversions API
  slug: qrdx-dev-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-conversions-api-openapi.yml
- filename: qrdx-dev-hooks-api-openapi.yml
  format: yaml
  label: QRdx Hooks API
  slug: qrdx-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-hooks-api-openapi.yml
- filename: qrdx-dev-path-aliases-api-openapi.yml
  format: yaml
  label: QRdx Path aliases API
  slug: qrdx-dev-path-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-path-aliases-api-openapi.yml
- filename: qrdx-dev-profile-api-openapi.yml
  format: yaml
  label: QRdx Profile API
  slug: qrdx-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-profile-api-openapi.yml
- filename: qrdx-dev-qr-images-api-openapi.yml
  format: yaml
  label: QRdx QR images API
  slug: qrdx-dev-qr-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-qr-images-api-openapi.yml
- filename: qrdx-dev-scans-api-openapi.yml
  format: yaml
  label: QRdx Scans API
  slug: qrdx-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-scans-api-openapi.yml
- filename: qrdx-dev-themes-api-openapi.yml
  format: yaml
  label: QRdx Themes API
  slug: qrdx-dev-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-themes-api-openapi.yml
auth_types: []
description: Authentication methods for QRdx API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: QRdx Authentication
name_suffix: Authentication
oauth_flows: []
overview: QRdx declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: QRdx
provider_slug: qrdx-dev
scheme_count: 4
schemes:
- evidence: 'Send an API key as `Authorization: Bearer <key>`; create one in Settings → API keys & apps.'
  format: qrdx_...
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys & apps; an API key acts on the workspace it was created in.
  location: header
  name: API key
  scheme: bearer
  scopes:
  - profile:read
  - themes:read
  - codes:read
  - codes:write
  source: https://qrdx.dev/docs/developers/errors
  type: http
- authorize_url: https://qrdx.dev/api/oauth/authorize
  evidence: 'OAuth 2.0 access token Authorization: Bearer <token>'
  header: Authorization
  how_to_obtain: Register an OAuth app in Settings → API keys & apps, then send users to the authorize URL and exchange the code for a token at the token endpoint.
  location: header
  name: OAuth 2.0
  scopes:
  - profile:read
  - themes:read
  - codes:read
  - codes:write
  type: oauth2
- authorize_url: https://qrdx.dev/api/oauth/authorize
  evidence: Token endpoint https://qrdx.dev/api/oauth/token (form‑encoded body)
  header: Authorization
  how_to_obtain: POST to the token endpoint with grant_type=authorization_code or refresh_token, client_id, client_secret, code (or refresh_token), redirect_uri, and code_verifier.
  location: header
  name: OAuth token endpoint
  scopes:
  - profile:read
  - themes:read
  - codes:read
  - codes:write
  token_url: https://qrdx.dev/api/oauth/token
  type: oauth2
- evidence: The sign-in cookie, on `https://qrdx.dev/api/v1` only
  location: cookie
  name: Browser session
  source: https://qrdx.dev/docs/developers/rest-api
  type: cookie
slug: qrdx-dev-authentication
source_filename: qrdx-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://qrdx.dev/docs/developers/api-keys
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://qrdx.dev/docs/developers/api-keys\nsources:\n- https://qrdx.dev/docs/developers/api-keys\n- https://qrdx.dev/docs/developers/rest-api\n- https://qrdx.dev/docs/developers/quickstart\n- https://qrdx.dev/docs/developers/build-an-integration\n- https://qrdx.dev/docs/developers/errors\ndescription: Authentication methods for QRdx API\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  location: header\n  header: Authorization\n  format: qrdx_...\n  evidence: 'Send an API key as `Authorization: Bearer <key>`; create one in Settings → API keys & apps.'\n  how_to_obtain: Create a key in Settings → API keys & apps; an API key acts on the workspace it was created in.\n  scopes:\n  - profile:read\n  - themes:read\n  - codes:read\n  - codes:write\n  source: https://qrdx.dev/docs/developers/errors\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'OAuth 2.0 access token Authorization:\
  \ Bearer <token>'\n  location: header\n  header: Authorization\n  authorize_url: https://qrdx.dev/api/oauth/authorize\n  scopes:\n  - profile:read\n  - themes:read\n  - codes:read\n  - codes:write\n  how_to_obtain: Register an OAuth app in Settings → API keys & apps, then send users to the authorize URL and exchange\n    the code for a token at the token endpoint.\n- type: oauth2\n  name: OAuth token endpoint\n  evidence: Token endpoint https://qrdx.dev/api/oauth/token (form‑encoded body)\n  location: header\n  header: Authorization\n  token_url: https://qrdx.dev/api/oauth/token\n  authorize_url: https://qrdx.dev/api/oauth/authorize\n  scopes:\n  - profile:read\n  - themes:read\n  - codes:read\n  - codes:write\n  how_to_obtain: POST to the token endpoint with grant_type=authorization_code or refresh_token, client_id, client_secret,\n    code (or refresh_token), redirect_uri, and code_verifier.\n- type: cookie\n  name: Browser session\n  location: cookie\n  evidence: The sign-in cookie,\
  \ on `https://qrdx.dev/api/v1` only\n  source: https://qrdx.dev/docs/developers/rest-api\ndocs: https://qrdx.dev/docs/developers/rest-api#authentication\noauth:\n  pkce: S256 only; plain refused\n  access_token_ttl: 1 hour\n  discovery: https://qrdx.dev/.well-known/oauth-authorization-server\n  dynamic_client_registration: https://qrdx.dev/api/oauth/register (MCP clients only; tokens work only on the MCP\n    server)\n"
source_yaml_url: https://artifacts.apis.io/qrdx-dev/authentication/qrdx-dev-authentication.yml
summary_line: 4 schemes
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Barcodes
- Analytics
- Open Source
- MCP
- REST API
---
