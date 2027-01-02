---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openqr-io-files-api-openapi.yml
  format: yaml
  label: OpenQR.io Files API
  slug: openqr-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-files-api-openapi.yml
- filename: openqr-io-folders-api-openapi.yml
  format: yaml
  label: OpenQR.io Folders API
  slug: openqr-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-folders-api-openapi.yml
- filename: openqr-io-qr-codes-api-openapi.yml
  format: yaml
  label: OpenQR.io QR Codes API
  slug: openqr-io-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-qr-codes-api-openapi.yml
- filename: openqr-io-users-api-openapi.yml
  format: yaml
  label: OpenQR.io Users API
  slug: openqr-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openqr-io/openapi/openqr-io-users-api-openapi.yml
auth_types:
- http
- oauth2
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: OpenQR.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenQR.io secures its APIs with http, oauth2, and apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: OpenQR.io
provider_slug: openqr-io
scheme_count: 3
schemes:
- description: 'Your API key, sent as `Authorization: Bearer YOUR_API_KEY`. See [Authentication](#tag/Authentication).'
  name: api_key
  scheme: bearer
  sources:
  - openapi/openqr-io-openapi.yml
  type: http
- applies_to: https://mcp.openqr.io/mcp
  dynamic_client_registration: true
  flows:
  - authorization_code
  - refresh_token
  name: mcp_oauth
  pkce: S256
  scopes:
  - mcp:use
  sources:
  - https://docs.openqr.io/guides/mcp-other-clients.md
  token_lifetime: access tokens last 1 hour. Refresh tokens last 60 days.
  type: oauth2
- applies_to: https://mcp.openqr.io/mcp
  description: 'MCP clients that cannot use OAuth may send the API key as Authorization: Bearer or X-API-Key.'
  header: X-API-Key
  in: header
  name: mcp_api_key
  sources:
  - https://docs.openqr.io/guides/mcp-other-clients.md
  type: apiKey
slug: openqr-io-authentication
source_filename: openqr-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.openqr.io/guides/authentication.md\n- https://docs.openqr.io/guides/mcp-other-clients.md\n- openapi/openqr-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  - apiKey\nschemes:\n- name: api_key\n  type: http\n  scheme: bearer\n  description: 'Your API key, sent as `Authorization: Bearer YOUR_API_KEY`. See [Authentication](#tag/Authentication).'\n  sources:\n  - openapi/openqr-io-openapi.yml\n- name: mcp_oauth\n  type: oauth2\n  applies_to: https://mcp.openqr.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  dynamic_client_registration: true\n  scopes:\n  - mcp:use\n  token_lifetime: access tokens last 1 hour. Refresh tokens last 60 days.\n  sources:\n  - https://docs.openqr.io/guides/mcp-other-clients.md\n- name: mcp_api_key\n  type: apiKey\n  in: header\n  header: X-API-Key\n  applies_to: https://mcp.openqr.io/mcp\n  description: 'MCP clients that cannot use OAuth may send\
  \ the API key as Authorization: Bearer or X-API-Key.'\n  sources:\n  - https://docs.openqr.io/guides/mcp-other-clients.md\ndocs: https://docs.openqr.io/guides/authentication.md\nkey_management: Create keys in the dashboard under API Keys; several keys can be created and revoked separately; keys are shown once.\n"
source_yaml_url: https://artifacts.apis.io/openqr-io/authentication/openqr-io-authentication.yml
summary_line: http/oauth2/apiKey · 3 schemes
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Marketing
- Analytics
- MCP
- Link Management
---
